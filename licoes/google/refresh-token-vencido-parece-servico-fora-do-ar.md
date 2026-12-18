# Refresh token vencido do Google parece "o sistema caiu"

> **Em uma frase:** monitore cada integração separadamente do serviço, e saiba quando cada processo lê a variável de ambiente nova.

**Plataforma:** Google OAuth (Google Ads API) · **Impacto:** relatórios automáticos parados e um falso alarme de "serviço fora do ar" · **Visto em:** dez/2026

## O sintoma

O aviso que chegou foi "o serviço está fora do ar". O processo estava de pé, e o health check respondia. O que tinha parado era só a parte que lia o Google Ads:

```
invalid_grant
```

## A causa

O refresh token do OAuth do Google tinha deixado de valer. Isso pode acontecer por vários motivos, segundo a documentação do Google: o usuário revogou o acesso, o token ficou seis meses sem uso, o app OAuth está em modo de teste (aí o token vence em 7 dias) ou a conta passou do limite de tokens ativos.

E o health check só verificava se o processo respondia, não se as integrações funcionavam.

## Como resolver

1. Teste o refresh token isolado:

```bash
curl -s https://oauth2.googleapis.com/token \
  -d client_id="$CLIENT_ID" -d client_secret="$CLIENT_SECRET" \
  -d refresh_token="$REFRESH_TOKEN" -d grant_type=refresh_token
```

2. Coloque o token válido no `.env` sem escrever o valor na linha de comando (ele vai para o histórico do shell). Faça backup do `.env` antes.
3. Reinicie quem lê o `.env` só na subida.

## A parte que pega: quem lê o `.env`, e quando

No mesmo servidor havia três leitores do mesmo `.env`:

- o serviço principal (Node, pelo systemd), que lê só quando sobe e passa o ambiente para os processos filhos;
- scripts no cron, que leem a cada execução;
- uma sessão de terminal de longa duração, que só pegava o valor novo quando era renovada.

Trocar o token e testar por um script do cron dá a impressão de que resolveu, enquanto o serviço principal segue com o valor velho.

## Como evitar desde o início

- Health check por integração: um endpoint que tenta renovar o token de cada provedor e diz qual falhou.
- Alerta específico para `invalid_grant`, já com o caminho para reconectar a conta.
- Publique o app OAuth em produção na tela de consentimento do Google. Em modo de teste, o refresh token vence em 7 dias.
- Documente quem lê cada variável de ambiente e em que momento.

## Para saber mais

- [Google: Using OAuth 2.0](https://developers.google.com/identity/protocols/oauth2), seção "Refresh token expiration".
