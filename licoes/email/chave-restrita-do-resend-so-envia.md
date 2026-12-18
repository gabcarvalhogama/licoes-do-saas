# A chave restrita do Resend só envia: verificar domínio com ela dá 401

> **Em uma frase:** use a chave de envio no servidor e gerencie domínios no painel, na conta certa.

**Plataforma:** Resend · **Impacto:** tentativa de ativar o e-mail de um produto novo usando a chave de outro produto · **Visto em:** dez/2026

## O sintoma

Ao lançar um produto novo, a ideia era verificar o domínio de envio dele com a chave que já estava no servidor de outro produto. A consulta de domínios voltava:

```
GET /domains
401 restricted_api_key
```

E enviar com essa chave, a partir do domínio novo, dava:

```
seudominio.com.br domain is not verified
```

## A causa

Duas coisas:

- A chave das funções era de permissão **sending access** (só envio). Ela não lê nem cria domínios. Chave de envio ainda pode estar presa a um domínio só.
- Domínio de envio pertence a uma conta do Resend. A chave de uma conta só envia dos domínios verificados nela.

## Como resolver

Verifique o domínio novo no painel do Resend (registros DNS de SPF e DKIM), na conta que vai enviar por ele.

## Como evitar desde o início

- No servidor, só chave de envio, restrita ao domínio do produto. Se vazar, o estrago é menor.
- Decida cedo se cada produto tem conta própria no Resend ou se todos dividem uma. Separar deixa limites, faturamento e reputação de cada domínio independentes.
