# Anúncio de clique para WhatsApp com erro 2490257 ou 2446886: o conjunto está na página errada

> **Em uma frase:** quando o cliente tem mais de uma página, descubra qual tem o WhatsApp com `validate_only` antes de montar o conjunto.

**Plataforma:** Meta Marketing API (anúncios de clique para WhatsApp) · **Impacto:** campanha que não subia · **Visto em:** dez/2026

## O sintoma

Criar o anúncio num conjunto de mensagens dava:

```
code: 100
error_subcode: 2490257
(a página não tem caixa de entrada)
```

Trocando o destino do conjunto para `destination_type=WHATSAPP`, o erro mudava para:

```
error_subcode: 2446886
(a página não está vinculada ao WhatsApp)
```

O criativo, criado sozinho, passava sem erro. Então testar o criativo não ajudava.

## A causa

O cliente tinha duas páginas com o mesmo nome. O WhatsApp estava ligado a uma delas, e o conjunto tinha sido montado com a outra.

## Como resolver

1. Liste as páginas candidatas: as do cliente no seu BM (`GET <ID_DO_BM>/client_pages`) e a que está no `promoted_object` do conjunto atual.
2. Para cada uma, tente criar um conjunto só em modo de validação:

```bash
curl -X POST "https://graph.facebook.com/v21.0/act_<ID_DA_CONTA>/adsets" \
  --form-string 'execution_options=["validate_only"]' \
  --form-string "destination_type=WHATSAPP" \
  --form-string "bid_strategy=LOWEST_COST_WITHOUT_CAP" \
  --form-string 'promoted_object={"page_id":"<ID_DA_PAGINA>"}' \
  --form-string "access_token=<TOKEN>"
  # mais os campos obrigatórios do conjunto: nome, campanha, orçamento, público, otimização
```

   A página que responder `success` é a que tem o WhatsApp.

3. A página de um conjunto já publicado não muda pela API (erro `#200`). Crie um conjunto novo copiando o público, com `destination_type=WHATSAPP`, e pause o antigo.

Duas pegadinhas ao recriar:

- Para WhatsApp, a janela de atribuição aceita é de 1 dia. Não copie o `attribution_spec` do conjunto antigo.
- Se usar o posicionamento `explore`, mande `explore_home` junto.

## Como evitar desde o início

- Ao conectar a conta do cliente no seu SaaS, descubra e guarde qual página tem o WhatsApp, e use sempre ela.
- Página com nome repetido é mais comum do que parece (página antiga, página criada por outra agência). Mostre o ID na interface, não só o nome.
