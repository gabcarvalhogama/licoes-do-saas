# Um ancestral com `backdrop-filter` faz o `position: fixed` do filho se posicionar por ele, e não pela janela

> **Em uma frase:** menu mobile em tela cheia não pode morar dentro de um header com `backdrop-filter`, `filter` ou `transform`.

**Plataforma:** CSS (todos os navegadores) · **Impacto:** menu mobile abrindo cortado, só no celular · **Visto em:** set/2026

## O sintoma

O header fixo tinha `backdrop-filter: blur(10px)`, o efeito de vidro ao rolar. O painel do menu mobile, filho do header, usava `position: fixed; inset: 0`. Em vez de cobrir a tela, ficava preso nos 92 px de altura do header: menu cortado, fundo pela metade, um item visível.

No desktop nada aparecia, porque lá o menu é uma lista na mesma linha. Só quebra abaixo do breakpoint, que é onde ninguém testa primeiro.

## A causa

`filter`, `backdrop-filter`, `transform` e `perspective` (e `will-change` ou `contain` com esses efeitos) criam um novo *containing block*. Todo descendente com `position: fixed` passa a se posicionar por esse ancestral, não pela janela.

## Como resolver

Uma das três:

1. Tirar o `backdrop-filter` do header. Um fundo quase opaco (`rgba(..., 0.97)`) dá praticamente o mesmo visual.
2. Tirar o painel do menu de dentro do header no HTML, deixando os dois como irmãos.
3. Colocar o blur num pseudo-elemento do header (`::before`), e não no header.

Efeito colateral visto no mesmo dia: o painel, irmão da logo dentro do header, cobria a logo e o botão de fechar. Os dois precisaram de `position: relative` e `z-index` acima do painel.

## Como evitar desde o início

Abra o menu no celular antes de entregar. São dez segundos que pegam um bug invisível no desktop.
