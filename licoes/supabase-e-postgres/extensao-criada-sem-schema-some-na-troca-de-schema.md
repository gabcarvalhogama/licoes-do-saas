# Extensão criada sem SCHEMA some quando a carga troca o schema de lugar

> **Em uma frase:** em `CREATE EXTENSION`, diga sempre o schema (`SCHEMA public`), principalmente se a sua carga apaga e recria schemas.

**Plataforma:** PostgreSQL · **Impacto:** busca lenta e consultas estourando o tempo limite por semanas, sem alerta · **Visto em:** 12/2026

## O sintoma

Uma função que aquece o cache depois da carga semanal passou a falhar em toda carga e em todo agendamento:

```
ERROR:  function pg_prewarm(regclass, unknown) does not exist
LINE 1: v_blocos := v_blocos + pg_prewarm(r.rel, 'read')
HINT:  No function matches the given name and argument types. You might need to add explicit type casts.
```

O script de criação tem `CREATE EXTENSION IF NOT EXISTS pg_prewarm`, roda no começo de toda carga e não dá erro. Mesmo assim, depois da carga a extensão não existe mais em `pg_extension`.

Efeitos em cadeia:

- sem o aquecimento, a primeira busca de cada termo lia tudo do disco e a API devolvia 503 por tempo esgotado;
- a carga marcava a si mesma como "erro" no fim, mesmo com os dados já trocados. A checagem de "este arquivo já foi carregado" só olhava cargas com sucesso, então a carga completa rodava de novo no dia seguinte com o mesmo arquivo;
- o agendamento que aquecia o cache a cada 6 horas mandava a saída para `/dev/null`, e ninguém viu a falha por 18 dias.

## A causa

Sem `SCHEMA`, a extensão é instalada no primeiro schema do `search_path`. O padrão é `"$user", public`, e o usuário do banco tinha o mesmo nome do schema de dados. Então a extensão nascia **dentro do schema de dados**.

A carga monta tudo num schema novo e troca no fim:

```sql
ALTER SCHEMA dados RENAME TO dados_antigo;
ALTER SCHEMA dados_novo RENAME TO dados;
DROP SCHEMA dados_antigo CASCADE;
```

O `CASCADE` apagou a extensão junto com o schema antigo. A carga seguinte recriava a extensão, de novo dentro do schema que ia ser apagado.

## Como resolver

```sql
CREATE EXTENSION IF NOT EXISTS pg_prewarm SCHEMA public;
```

E chame a função pelo nome completo, para não depender do `search_path`:

```sql
v_blocos := v_blocos + public.pg_prewarm(r.rel, 'read');
```

Depois, rode a função uma vez na mão e confira em `pg_extension` que a extensão ficou em `public`:

```sql
SELECT extname, extnamespace::regnamespace FROM pg_extension;
```

## Como evitar desde o início

- Toda `CREATE EXTENSION` com `SCHEMA` explícito.
- Não dê ao usuário do banco o mesmo nome de um schema que a aplicação apaga ou recria. O `"$user"` do `search_path` transforma isso numa armadilha silenciosa.
- Um passo opcional do fim da carga, como aquecer cache, não pode marcar a carga inteira como falha. Ponha num `try` e registre o erro à parte.
- Tarefa agendada nunca manda a saída para `/dev/null`. Grave num log, ou o erro some.

## Para saber mais

- [CREATE EXTENSION](https://www.postgresql.org/docs/current/sql-createextension.html)
- [search_path e o schema `$user`](https://www.postgresql.org/docs/current/ddl-schemas.html#DDL-SCHEMAS-PATH)
