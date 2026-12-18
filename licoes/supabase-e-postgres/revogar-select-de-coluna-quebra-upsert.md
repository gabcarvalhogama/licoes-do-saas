# Esconder uma coluna com REVOKE SELECT quebra o upsert que grava nela

> **Em uma frase:** se você revogar o SELECT de uma coluna (um token, por exemplo), troque o upsert que escreve nela por update seguido de insert, ou leve essa escrita para o servidor.

**Plataforma:** Postgres e Supabase · **Impacto:** o botão de conectar uma conta de integração parou de funcionar · **Visto em:** dez/2026

## O sintoma

Para o front não conseguir mais ler tokens de integração, foi revogado o `SELECT` da coluna `access_token` para o papel `authenticated`. Logo depois, o fluxo de conectar uma conta de anúncio passou a falhar com:

```
permission denied for table contas_conectadas
```

Insert simples e update simples continuavam funcionando. Só o upsert quebrava, mesmo sem `RETURNING`.

## A causa

O `upsert` do supabase-js vira `INSERT ... ON CONFLICT DO UPDATE SET access_token = EXCLUDED.access_token`. O Postgres exige privilégio de `SELECT` em toda coluna cujo valor é lido na parte `DO UPDATE`, e ler `EXCLUDED.access_token` conta como leitura. Sem SELECT na coluna, o comando inteiro é recusado.

E o fluxo de conectar conta é justamente o que grava o token. Ou seja: a proteção quebrou exatamente a função que ela protegia.

## Como resolver

Troque o upsert por update e, se nada foi atualizado, insert:

```ts
const { data, error } = await supabase
  .from('contas_conectadas')
  .update({ access_token, expira_em })
  .eq('usuario_id', usuarioId)
  .eq('plataforma', 'google_ads')
  .select('id');

if (!error && !data?.length) {
  await supabase
    .from('contas_conectadas')
    .insert({ usuario_id: usuarioId, plataforma: 'google_ads', access_token, expira_em });
}
```

Antes de dizer que ficou pronto, teste a gravação logado como `authenticated` (não como service role), dentro de uma transação com rollback.

## Como evitar desde o início

- Token de integração não mora em tabela que o front lê. Guarde numa tabela ou schema separado, sem acesso do `authenticated`, e grave por uma função no servidor (Edge Function ou RPC `security definer`). No Supabase, o Vault também serve para isso.
- Se for revogar coluna de uma tabela que já está em uso, procure antes todos os `.upsert(` nela.

## Para saber mais

- [Documentação do INSERT no Postgres](https://www.postgresql.org/docs/current/sql-insert.html), parágrafo sobre privilégios do `ON CONFLICT DO UPDATE`.
