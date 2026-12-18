# Google Ads API com PERMISSION_DENIED pela MCC: teste o acesso direto à conta

> **Em uma frase:** se a conta não estiver embaixo da sua MCC, mande o `login-customer-id` igual ao ID da própria conta.

**Plataforma:** Google Ads API · **Impacto:** uma conta quase marcada como "sem acesso" quando o acesso existia · **Visto em:** dez/2026

## O sintoma

Consultando uma conta pela API com o `login-customer-id` igual ao ID da MCC (a conta de administrador), a resposta era:

```
PERMISSION_DENIED
```

## A causa

A conta não estava vinculada à MCC. O usuário dono do token tinha acesso **direto** a ela. O cabeçalho `login-customer-id` diz à API por qual conta você está entrando. Apontando para a MCC, a API procura a conta embaixo da MCC, não encontra e nega.

## Como resolver

Repita a chamada com `login-customer-id` igual ao ID da própria conta (só números, sem traços). Se funcionar, guarde no cadastro da conta qual caminho de acesso ela usa.

## Caso vizinho: conta cancelada

Conta cancelada responde pela API algo como:

```
not yet enabled or has been deactivated
```

Mas a interface web do Google Ads ainda abre essa conta e mostra palavras-chave, negativas, recursos e locais. Se você precisa migrar a configuração de uma conta cancelada, a leitura é pela interface.

## Como evitar desde o início

- No cadastro de conta de anúncio do seu SaaS, guarde dois campos: `customer_id` e `login_customer_id`. Podem ser iguais (acesso direto) ou diferentes (acesso pela MCC).
- Antes de mostrar "sem acesso" ao usuário, tente os dois caminhos.

## Para saber mais

- [Google Ads API: estrutura da chamada e login-customer-id](https://developers.google.com/google-ads/api/docs/concepts/call-structure)
