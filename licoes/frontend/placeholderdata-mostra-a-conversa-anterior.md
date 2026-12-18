# `placeholderData: (anterior) => anterior` mostra as mensagens do contato anterior quando o usuário troca de conversa

> **Em uma frase:** só reaproveite o dado anterior se ele for do mesmo registro; trocou o id, mostre um skeleton.

**Plataforma:** TanStack Query (React Query) v5 · **Impacto:** numa caixa de atendimento, o nome do contato novo aparecia em cima das mensagens do contato anterior · **Visto em:** dez/2026

## O sintoma

A pessoa clica em outra conversa e nada parece acontecer: as mensagens antigas continuam na tela e, de repente, mudam. Não aparece aviso de carregamento nenhum, mesmo existindo um `{isLoading && ...}` no componente.

O pior não é a sensação de lentidão. O cabeçalho já é o do contato novo, então por um instante dá para ler a conversa de uma pessoa achando que é de outra.

## A causa

A consulta de mensagens usava a receita comum para não piscar a tela ao carregar mais itens:

```ts
useQuery({
  queryKey: ["mensagens", conversaId, limite],
  queryFn: () => listarMensagens(conversaId, limite),
  placeholderData: (anterior) => anterior,
});
```

Ela serve para quando muda o `limite`. Só que `anterior` é o último dado da consulta, seja qual for a chave: quando muda o `conversaId`, vem a conversa anterior. E, com dado provisório na tela, o `isLoading` fica `false`, por isso o aviso de carregamento nunca aparecia.

`keepPreviousData` tem o mesmo efeito.

## Como resolver

O segundo argumento é a consulta anterior. Compare o id da chave:

```ts
placeholderData: (anterior, consulta) =>
  consulta?.queryKey[1] === conversaId ? anterior : undefined,
```

Carregar mensagens antigas continua sem piscar, e trocar de conversa passa a ter `isLoading` de verdade, que é onde entra o skeleton.

Dois detalhes do skeleton:

- Confira a cor contra o fundo real. Um `bg-muted` quase igual ao fundo da tela parece tela vazia. `bg-foreground/10` funciona no claro e no escuro.
- Sem React Query, com um `carregando = false` no `finally`, confira se a resposta ainda é da conversa aberta. Senão a resposta atrasada da anterior apaga o skeleton da atual.

## Como evitar desde o início

Teste a troca de registro com a rede lenta (throttling do navegador). Em rede rápida o defeito dura milissegundos e ninguém percebe.

## Para saber mais

- [Placeholder Query Data, na documentação do TanStack Query](https://tanstack.com/query/latest/docs/framework/react/guides/placeholder-query-data)
