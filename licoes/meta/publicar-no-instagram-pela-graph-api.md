# Publicar no Instagram pela Graph API: imagem com URL pública, só JPEG, e esperar o container ficar pronto

> **Em uma frase:** hospede a imagem em JPEG numa URL pública, crie o container, espere `FINISHED` e só então publique.

**Plataforma:** Instagram Graph API (publicação de conteúdo) · **Impacto:** publicações falhando no agendador · **Visto em:** dez/2026

## Como funciona

São três passos, e o erro mais comum é pular o do meio.

**1. Criar o container**

```bash
curl -X POST "https://graph.facebook.com/v21.0/<IG_USER_ID>/media" \
  --form-string "image_url=https://seu-storage.com/arte.jpg" \
  --form-string "caption=$LEGENDA" \
  --form-string "access_token=$TOKEN"
```

Para story: `media_type=STORIES`, sem legenda.

**2. Esperar o container ficar pronto**

`GET /<CONTAINER_ID>?fields=status_code` até voltar `FINISHED`.

**3. Publicar**

`POST /<IG_USER_ID>/media_publish` com `creation_id=<CONTAINER_ID>`. O link do post sai em `GET /<MEDIA_ID>?fields=permalink`.

## As armadilhas

- **A imagem precisa de URL pública.** A API baixa a imagem do seu servidor; não aceita upload do arquivo. Um bucket público (Supabase Storage, S3) resolve. Se você não tiver um, há um atalho: suba a foto na Página do Facebook como não publicada (`POST /<PAGE_ID>/photos` com `published=false` e `temporary=true`) e use a URL que vem em `GET /<PHOTO_ID>?fields=images`.
- **Só JPEG.** PNG falha. Converta antes.
- **Legenda com acento e quebra de linha** se estraga fácil em `curl -F` ou em query string. Use `--form-string` ou JSON no corpo, nunca a legenda na URL.
- **Publicar antes do `FINISHED`** falha. Em vídeo e reel a espera é maior.

## Como evitar desde o início

- Converta toda imagem para JPEG no momento do upload, não na hora de publicar.
- Guarde o `container_id` e o `status_code` na fila de publicação. Se o processo cair no meio, você retoma do passo certo em vez de criar container duplicado.

## Para saber mais

- [Instagram Platform: Content Publishing](https://developers.facebook.com/docs/instagram-platform/content-publishing)
