# Checklist LGPD e CDC para SaaS brasileiro, e o que faltou em quatro SaaS auditados

> **Em uma frase:** reembolso em 7 dias, CNPJ e endereço visíveis e banner de cookies faltaram em todos; corrija uma vez no esqueleto e leve para todos os produtos.

**Plataforma:** legislação brasileira (LGPD, CDC e decretos de comércio eletrônico e SAC) · **Impacto:** risco jurídico e de reclamação em todos os produtos auditados · **Visto em:** nov/2026

Os 14 pontos abaixo vieram de um vídeo do Yago Rocha ([@o.yagorocha](https://www.instagram.com/o.yagorocha/)) sobre apps feitos com IA. A lista foi usada para auditar quatro SaaS em produção.

Isto não é parecer jurídico. É a lista que pega o básico antes de um advogado olhar.

## Os 14 pontos

1. O usuário exporta todos os dados dele (LGPD, art. 18).
2. O usuário exclui a própria conta pelo painel, e a exclusão apaga os arquivos também.
3. A política de privacidade diz a finalidade e a base legal de cada dado.
4. Os terceiros que recebem dados aparecem com nome na política (Meta, Google, Clarity, OpenAI, Anthropic, gateway de pagamento, provedor de WhatsApp), e o banner de cookies aparece antes de qualquer pixel carregar.
5. Idade mínima definida, e tratamento de dado de criança, se houver.
6. Aviso antes da primeira cobrança depois do teste grátis.
7. O usuário cancela sozinho, sem precisar falar com ninguém (Decreto 11.034/2022).
8. Direito de arrependimento em 7 dias (CDC, art. 49) nos Termos e no fluxo de cancelamento.
9. A página de vendas promete o que o código entrega, preço incluído.
10. Depoimentos e números da página são verificáveis.
11. Razão social, CNPJ e endereço no rodapé e nos Termos (Decreto 7.962/2013).
12. Descadastro de e-mail em um clique, e opt-out no WhatsApp: "pare" funciona sem depender de a IA entender.
13. A IA se apresenta como IA, não dá parecer e não promete resultado.
14. Banco fechado: RLS em toda tabela, RPC que o usuário anônimo não chama, bucket privado e backup fora do servidor.

## O que se repetiu nos quatro

- Nenhum tinha reembolso em 7 dias, CNPJ e endereço visíveis, nem banner de cookies.
- Três dos quatro tinham, no prompt do agente de IA, a instrução "não diga que é uma IA". Ela veio de um código de base copiado de um produto para o outro.

## A lição de verdade

Erro de base se replica junto com o código. Quando vários produtos nascem do mesmo esqueleto, a correção certa é feita uma vez, no esqueleto, e levada para todos: rodapé com os dados da empresa, Termos com acordo de tratamento de dados (DPA), banner de cookies e a regra de IA no agente.
