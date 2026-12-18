# No Supabase self-hosted, a API admin do Auth pode recusar a chave nova

> **Em uma frase:** se `auth.admin` responder "signing method ES256 is invalid", assine um JWT HS256 de `service_role` com o `JWT_SECRET` e chame o Auth direto pela rede interna.

**Plataforma:** Supabase self-hosted (GoTrue) · **Impacto:** criar e editar usuário pelo painel administrativo do SaaS parou de funcionar · **Visto em:** dez/2026

## O sintoma

Numa Edge Function, qualquer chamada `supabase.auth.admin.*` feita com um cliente criado pela chave secreta nova (`sb_secret_...`, passando pelo Kong) respondia:

```
signing method ES256 is invalid
```

O resto da API (banco, storage) funcionava com a mesma chave.

## A causa

O token que chegava ao Auth estava assinado em ES256, e o GoTrue daquele self-host só aceitava HS256 assinado com o `JWT_SECRET`. A API admin valida o papel `service_role` dentro do token e recusa a assinatura que não conhece.

## Como resolver

Um helper que assina um JWT curto de `service_role` em HS256 com o mesmo `JWT_SECRET` do Auth e chama o endpoint admin direto, sem passar pelo Kong. Na Edge Function (Deno):

```ts
import { create, getNumericDate } from 'https://deno.land/x/djwt@v3.0.2/mod.ts';

const chave = await crypto.subtle.importKey(
  'raw',
  new TextEncoder().encode(Deno.env.get('JWT_SECRET')!),
  { name: 'HMAC', hash: 'SHA-256' },
  false,
  ['sign'],
);

export async function authAdmin(metodo: string, caminho: string, corpo?: unknown) {
  const jwt = await create(
    { alg: 'HS256', typ: 'JWT' },
    { role: 'service_role', exp: getNumericDate(60) },
    chave,
  );
  const r = await fetch(`http://auth:9999/admin${caminho}`, {
    method: metodo,
    headers: { Authorization: `Bearer ${jwt}`, 'Content-Type': 'application/json' },
    body: corpo ? JSON.stringify(corpo) : undefined,
  });
  if (!r.ok) throw new Error(`auth admin ${r.status}: ${await r.text()}`);
  return r.json();
}

// await authAdmin('POST', '/users', { email, password, email_confirm: true });
```

`auth` é o nome do serviço no compose padrão do Supabase self-hosted. Ajuste se o seu for outro.

## Uma armadilha vizinha

`auth.admin.signOut()` recebe o **JWT da sessão**, não o id do usuário. Para derrubar todas as sessões de alguém, apague as sessões dele (`auth.sessions`) por uma RPC `security definer`. O access token que ele já tem continua valendo até expirar; o que acaba é a renovação.

## Como evitar desde o início

- Em self-host, teste as rotas admin (criar, editar, apagar usuário) logo depois de subir ou atualizar a stack, não só o login.
- Deixe o helper admin pronto na pasta compartilhada das functions e use ele em toda função que mexe em usuário.
