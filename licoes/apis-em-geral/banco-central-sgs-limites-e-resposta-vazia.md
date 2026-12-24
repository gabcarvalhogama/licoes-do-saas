# A API de índices do Banco Central recusa série diária longa e às vezes responde vazio

> **Em uma frase:** busque as séries do SGS no seu servidor, em janelas de até 10 anos, com nova tentativa e a última resposta boa guardada.

**Plataforma:** Banco Central do Brasil, API SGS · **Impacto:** cálculo de correção e juros que falha ou sai menor · **Visto em:** dezembro/2026

## O sintoma

Série mensal (IPCA, INPC) vem inteira numa chamada. Série diária (TR diária, poupança, Selic diária) devolve erro quando o período é longo:

```
O sistema aceita uma janela de consulta de, no máximo, 10 anos em séries de periodicidade diária
```

E, em chamadas seguidas, uma série que existe pode voltar com o corpo vazio. Minutos depois a mesma URL responde.

## A causa

O limite de 10 anos vale só para série diária. A resposta vazia é instabilidade do serviço (causa provável: excesso de chamadas em sequência).

## Como resolver

- Divida a série diária em janelas de até 10 anos e junte.
- Trate corpo vazio e lista vazia como falha, com até três tentativas.
- Guarde a resposta por algumas horas. Se a renovação falhar, use a última boa.

## Como evitar desde o início

- Não chame o Banco Central do navegador. Além da instabilidade, a sua política de segurança (CSP) pode bloquear o domínio em silêncio.
- Exponha uma rota própria com lista fechada de séries, para ela não virar um proxy aberto.
- Mês sem índice no fim do período é normal: avise na tela. Mês sem índice no meio é erro: pare o cálculo, porque contar como zero dá um valor menor sem ninguém notar.

## Para saber mais

- [Dados abertos do Banco Central](https://dadosabertos.bcb.gov.br/)
