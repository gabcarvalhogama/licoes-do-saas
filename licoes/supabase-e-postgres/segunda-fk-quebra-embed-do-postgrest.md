# Uma segunda FK para a mesma tabela quebra o embed do PostgREST

> **Em uma frase:** ao criar uma coluna com FK para uma tabela que já aparece embutida em algum `select`, diga no embed qual FK usar, com `!nome_da_fkey`.

**Plataforma:** Supabase (PostgREST) · **Impacto:** a lista principal do app ficou carregando para sempre em produção · **Visto em:** dez/2026

## O sintoma

A tela de conversas ficou presa no skeleton de carregamento. Nenhum erro na tela. O motivo só aparecia abrindo a resposta da requisição na aba Network do navegador:

```
PGRST201
Could not embed because more than one relationship was found for 'conversas' and 'agentes'
```

## A causa

A tabela `conversas` já tinha `agente_id` apontando para `agentes`. Uma migration criou `agente_anterior_id`, também apontando para `agentes`. A partir daí, o `select` que fazia `agentes ( nome, funcao )` ficou ambíguo: o PostgREST não sabe por qual das duas FKs fazer o join e recusa a consulta inteira.

A migration não tocou em nenhuma linha do front. O front quebrou mesmo assim.

## Como resolver

Diga qual FK usar, pelo nome da constraint:

```ts
supabase
  .from('conversas')
  .select('id, status, agentes!conversas_agente_id_fkey ( nome, funcao )')
```

Para trazer os dois relacionamentos, dê um apelido a cada um:

```ts
supabase.from('conversas').select(`
  id,
  agente:agentes!conversas_agente_id_fkey ( nome ),
  agente_anterior:agentes!conversas_agente_anterior_id_fkey ( nome )
`)
```

## Como evitar desde o início

- Antes de subir uma migration com FK nova, procure no código os embeds da tabela de destino (`grep -rn "agentes *(" src/`) e fixe a FK em todos.
- Em tabela que tem chance de ganhar mais de uma FK para a mesma tabela (autor e revisor, origem e destino, atual e anterior), já escreva o embed com a FK explícita desde o primeiro dia.
- Faça o front mostrar erro de consulta. Skeleton infinito esconde o problema; uma mensagem de erro teria dado o diagnóstico na hora.

## Para saber mais

- [PostgREST: Resource Embedding](https://docs.postgrest.org/en/stable/references/api/resource_embedding.html)
