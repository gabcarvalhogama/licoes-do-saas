# Busca por similaridade lenta numa VPS pequena: o gargalo costuma ser o disco, e a ordem da tabela resolve

> **Em uma frase:** antes de culpar a CPU, meça a leitura de disco com `EXPLAIN (ANALYZE, BUFFERS)`. Se a consulta busca centenas de linhas espalhadas, grave a tabela na ordem em que elas são procuradas e junte numa tabela só o que a resposta mostra.

**Plataforma:** PostgreSQL (pg_trgm) numa VPS compartilhada · **Impacto:** endpoint de busca levando de 5 a 52 s e caindo no tempo limite · **Visto em:** 12/2026

## O sintoma

Um endpoint procura nomes parecidos com o que o usuário digitou numa base de alguns milhões de registros. Ele junta uns 500 candidatos (índice trigram, `LIKE`, fonético) e devolve, para cada um, nome, situação, donos e categorias, que ficam em três tabelas diferentes. Com um nome que ninguém tinha procurado antes, a resposta levava de 17 a 22 s pela API e às vezes estourava o limite de 25 s:

```
canceling statement due to statement timeout
```

O mesmo nome, repetido logo depois, saía em 0,4 s.

Foram duas pistas falsas antes da certa:

- O `top` de 10 segundos mostrava a VPS com carga alta e um serviço vizinho no topo, e a culpa foi para a CPU. Medindo o cgroup do container do banco (`cpu.stat`) durante a consulta, ele gastou só 2 a 3 s de CPU, sem nenhum segundo travado pelo limite de núcleo.
- O cache estava sendo aquecido com `pg_prewarm`, mas a máquina, com dezenas de containers, despejava esse cache em poucas horas.

## A causa

O tempo ia quase todo em esperar o disco. `EXPLAIN (ANALYZE, BUFFERS)` com `track_io_timing = on` mostrou de 7 a 27 mil páginas lidas do disco numa consulta só, com o `I/O Timings` perto do tempo total. As leituras vinham de duas partes:

1. **Buscar os 500 candidatos nas tabelas grandes.** Cada candidato custava uma página da tabela principal, uma da tabela de donos e outra da de categorias. Eram tabelas de quase 1 GB cada, gravadas na ordem do número do registro. Nomes parecidos têm números sem relação entre si, então cada candidato caía numa página diferente: 500 candidatos davam uns 1.500 acessos aleatórios.
2. **A própria tabela de busca, também gravada na ordem do número.** O índice trigram acha milhares de linhas que batem e o Postgres precisa ir à tabela conferir cada uma (`Bitmap Heap Scan`), de novo uma página por linha.

Disco de VPS barata faz poucas centenas de leituras aleatórias por segundo. Quinze mil leituras são 20 segundos.

## Como resolver

Duas mudanças, sem gastar com máquina:

1. **Grave a tabela de busca na ordem do campo procurado.** Os candidatos de um termo são parecidos entre si e passam a ficar juntos nas mesmas páginas:

   ```sql
   CREATE TABLE busca_nova AS
   SELECT * FROM busca ORDER BY nome_compacto, id;
   -- recrie a chave e os índices (trigram, btree) na tabela nova
   ```

   Em vez de `CREATE TABLE ... ORDER BY` dá para usar `CLUSTER busca USING indice_btree_do_nome`, mas o `CLUSTER` trava a tabela enquanto roda. A tabela nova pode ser montada ao lado e trocada com dois `ALTER TABLE ... RENAME` numa transação curta.

2. **Junte numa tabela só, na mesma ordem, o que a resposta mostra.** No lugar de três buscas por candidato em tabelas grandes, faça uma leitura numa tabela estreita:

   ```sql
   CREATE TABLE ficha AS
   SELECT b.id, r.nome, r.situacao, r.atualizado_em,
          d.donos, c.categorias
     FROM busca_nova b
     JOIN registros r USING (id)
     LEFT JOIN (SELECT id, string_agg(nome, ' ; ' ORDER BY ordem) AS donos
                  FROM donos GROUP BY id) d USING (id)
     LEFT JOIN (SELECT id, string_agg(DISTINCT categoria, ' ; ') AS categorias
                  FROM categorias GROUP BY id) c USING (id)
    ORDER BY b.nome_compacto, b.id;
   ALTER TABLE ficha ADD PRIMARY KEY (id);
   ```

   A consulta do endpoint passa a juntar os candidatos só com `busca` e `ficha`.

Resultado medido com 8 nomes novos, cada um rodado nos dois caminhos com o cache frio:

| | Tempo | Páginas lidas do disco |
|---|---|---|
| Antes | 5 a 52 s | 6 a 27 mil |
| Depois | 1,2 a 3,2 s | 3,5 a 8,9 mil |

Pela API, o mesmo tipo de pesquisa caiu de 17 a 22 s para 1 a 4 s. O custo foi 1 GB a mais de disco.

## Como evitar desde o início

- **Meça antes de mexer.** Rode `SET track_io_timing = on;` e `EXPLAIN (ANALYZE, BUFFERS)` com um termo que ninguém procurou ainda, porque o repetido vem do cache e engana. Se `read=` é alto e `I/O Timings` explica o tempo, o problema é disco, e mais CPU não adianta.
- **Meça CPU do container pelo cgroup, num intervalo longo** (`cpu.stat`, `cpu.max` e o `nr_throttled`), não por um `top` de poucos segundos.
- **Uma tabela que só serve para busca pode ser desnormalizada à vontade**, desde que todo caminho que altera os dados de origem atualize ela também. Anote isso no código. Uma importação noturna ou um job que atualiza a tabela principal e esquece a ficha deixa a busca mostrando dado velho, sem erro nenhum.
- **Linha nova entra no fim da tabela, fora da ordem.** Com poucas inserções por dia não faz diferença. Se a tabela recebe muito dado entre as remontagens, refaça a ordem de tempos em tempos (de novo `CREATE TABLE ... ORDER BY` e troca, ou `CLUSTER` numa janela sem uso).
- **Aquecer o cache não substitui isso numa máquina compartilhada.** Os outros processos despejam o que foi aquecido. A ordem física continua valendo com o cache frio.

## Para saber mais

- [Using EXPLAIN (BUFFERS)](https://www.postgresql.org/docs/current/using-explain.html)
- [CLUSTER](https://www.postgresql.org/docs/current/sql-cluster.html)
- [pg_trgm](https://www.postgresql.org/docs/current/pgtrgm.html)
