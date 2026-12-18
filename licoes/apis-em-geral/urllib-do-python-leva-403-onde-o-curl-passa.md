# O `urllib` do Python leva 403 onde o `curl` passa

> **Em uma frase:** em chamada para API atrás de CDN ou WAF, mande um `User-Agent` próprio; o padrão do Python costuma ser bloqueado na borda.

**Plataforma:** APIs atrás de Cloudflare ou outro WAF · **Impacto:** scripts de integração falhando com 403 enquanto o mesmo pedido pelo terminal passava · **Visto em:** dez/2026

## O sintoma

Duas APIs diferentes, o mesmo comportamento: o pedido feito com `urllib.request` do Python voltava `403`. O mesmo corpo, com os mesmos cabeçalhos de autenticação, enviado com `curl`, passava (`200`/`201`).

- envio de mídia para uma API de WhatsApp atrás de proxy;
- consulta GraphQL à API da Expo (`api.expo.dev`).

## A causa provável

O que muda entre os dois pedidos é o cliente. O `urllib` manda `User-Agent: Python-urllib/3.x`, que muita regra de WAF e de proteção contra bots bloqueia de cara. O 403 vem da borda, antes de chegar à API, e por isso não tem o formato de erro da API.

## O que fazer

O que funcionou foi trocar para `curl`, com o corpo num arquivo (base64 grande não cabe na linha de comando):

```bash
curl -X POST "$URL" -H "Content-Type: application/json" -H "Authorization: Bearer $TOKEN" \
  --data-binary @corpo.json
```

O ajuste equivalente dentro do Python é mandar um `User-Agent` seu:

```python
req = urllib.request.Request(url, data=corpo, method="POST", headers={
    "User-Agent": "meu-saas-integracao/1.0",
    "Content-Type": "application/json",
    "Authorization": f"Bearer {token}",
})
```

## Como evitar desde o início

- Todo cliente HTTP do seu sistema manda um `User-Agent` com o nome do produto. Isso também ajuda quem está do outro lado a te achar no log.
- 403 sem o formato de erro da API (HTML da Cloudflare, corpo vazio) é bloqueio de borda, não de permissão. Leia o corpo da resposta antes de mexer em token.
