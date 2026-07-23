# fature

## Objetivo

Liga e desliga os serviços da aplicação Fature (motor de regras/autorização) nos servidores que a compõem, e liga/desliga o conjunto de VMs pelo vCenter.

## Como funciona

O playbook (`fature.yml`) roda em três etapas, controladas por `acao` (`started`/`stopped`) e `validaservico`:

1. No grupo `vcenter`, se `acao == "started"`, liga todas as VMs do ambiente (`vcenteron`).
2. Nos servidores Linux (`{{ fature }}:!windows`), administra os serviços de `server16`, `server12` (2 hosts) e `server1` (4 hosts).
3. Nos servidores Windows (`{{ fature }}:!linux`), administra os serviços de `server2` a `server14` e `server17` (só o terceiro host do grupo está de fato conectado ao playbook) e `server8`/`server9`. A role `server15` (4 hosts) existe mas está comentada, não é chamada atualmente.
4. No grupo `vcenter`, se `acao == "stopped"`, desliga todas as VMs.

Os nomes dos serviços administrados em cada role incluem os nomes reais dos módulos internos da aplicação e, em alguns casos, de parceiros (seguradoras), porque é exatamente isso que a role precisa saber para funcionar.

## Requisitos

- Ansible com acesso SSH/WinRM aos servidores de aplicação.
- Acesso ao vCenter, se as roles `vcenteron`/`vcenteroff` forem usadas.
- Um arquivo `group_vars/all` local, criptografado com `ansible-vault`, com as variáveis reais.

## Uso

```bash
ansible-playbook fature.yml \
  --vault-password-file .vault_pass \
  -e fature=server16 \
  -e acao=started \
  -e validaservico=SIM
```

## Variáveis

- `fature`: grupo/host de inventário alvo da segunda e terceira etapas. Obrigatório.
- `acao`: `started` ou `stopped`.
- `validaservico`: `SIM` para de fato executar a ação (funciona como uma trava de segurança).
- `vcenter_user` e `vcenter_pass`: credencial de acesso ao vCenter, usada pelas roles `vcenteron`/`vcenteroff` (vault, `group_vars/all`).
- `pass`: senha do usuário `root` usada por algumas roles Linux (`server1`, `server12`, `server16`) para reiniciar processos via `become` (vault, `group_vars/all`).

## Segurança

Nenhuma credencial fica em texto puro neste repositório. O `group_vars/all` real é local e ignorado pelo Git, só o exemplo com valores fictícios (`group_vars/all.example.yml`) é versionado. Hostnames internos e domínio foram substituídos por valores genéricos.
