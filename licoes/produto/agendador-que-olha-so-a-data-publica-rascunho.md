# O agendador que olha só a data publica rascunho

> **Em uma frase:** a fila de publicação tem que conferir o status de aprovação na hora de publicar, não só o horário.

**Plataforma:** fila de publicação própria em Postgres (agendador de posts para redes sociais) · **Impacto:** posts em rascunho e aguardando aprovação do cliente quase publicados; posts aprovados que não saíam · **Visto em:** dez/2026

## O sintoma

Dois bugs opostos no mesmo agendador:

1. Post com status `agendado`, mas sem horário (`publish_at` nulo), nunca saía.
2. Post em `rascunho`, com horário preenchido, entrava na fila e ia ser publicado no horário, sem ninguém ter aprovado.

## A causa

O status era só um rótulo para a tela. Quem decidia publicar era um gatilho: quando `publish_at` era preenchido, ele criava uma linha `pending` na tabela de publicações. O despachante pegava as linhas `pending` com horário vencido e publicava, sem olhar o status do post.

E tinha um terceiro caso, pior: ao desagendar zerando o `publish_at`, a linha `pending` continuava lá, e a consulta do despachante usava `COALESCE(publish_at, now())`. Horário nulo virava "agora", e o post saía na hora.

## Como resolver

- Para desagendar: apague as linhas pendentes de publicação do post **antes** de zerar o horário.
- Na consulta do despachante, exija o status aprovado e o horário preenchido:

```sql
select pub.*
from publicacoes pub
join posts p on p.id = pub.post_id
where pub.status = 'pending'
  and p.status in ('aprovado', 'agendado')
  and p.publish_at is not null
  and p.publish_at <= now()
for update of pub skip locked;
```

## Como evitar desde o início

- Uma fonte da verdade para "pode publicar". Se existem status e horário, a regra que junta os dois mora num lugar só (o despachante), e não espalhada entre gatilho e tela.
- `COALESCE` com `now()` em coluna de agendamento é uma bomba: nulo tem que significar "não publicar", nunca "publicar já".
- Teste os caminhos de volta: desagendar, voltar para rascunho, reprovar. É onde esse tipo de bug mora.
