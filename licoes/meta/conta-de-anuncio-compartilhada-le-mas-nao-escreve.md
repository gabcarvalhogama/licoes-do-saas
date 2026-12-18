# Conta de anúncio compartilhada com o seu Business Manager: o token lê, mas não escreve

> **Em uma frase:** compartilhar a conta com o BM não basta; atribua a conta ao usuário de sistema dono do token, com as tarefas de gerenciar e anunciar.

**Plataforma:** Meta Marketing API · **Impacto:** criação de anúncio e upload de vídeo falhando numa conta recém-conectada · **Visto em:** dez/2026

## O sintoma

O cliente compartilhou a conta de anúncio com o Business Manager da empresa. O token da integração, que é de um usuário de sistema desse BM, passou a ler a conta normalmente. Mas criar anúncio ou subir vídeo dava:

```
code: 200
error_subcode: 2490585
Não há permissão de gravação
```

O detalhe que confunde: o dono do BM tinha acesso total à mesma conta pelo Gerenciador de Anúncios.

## A causa

Compartilhar a conta dá acesso ao **Business Manager**. Cada pessoa ou usuário de sistema dentro dele ainda precisa ser atribuído à conta, com as tarefas certas. O usuário de sistema conseguia ler, mas não estava atribuído à conta para gerenciar e anunciar.

## Como resolver

Primeiro, confira o que já existe:

- `GET act_<ID_DA_CONTA>/agencies`: o seu BM aparece com `ADVERTISE` e `MANAGE`?
- `GET act_<ID_DA_CONTA>/assigned_users?business=<ID_DO_BM>`: o usuário de sistema está na lista?

Se o BM tem acesso e o usuário de sistema não aparece, atribua pela própria API:

```bash
curl -X POST "https://graph.facebook.com/v21.0/act_<ID_DA_CONTA>/assigned_users" \
  --form-string "user=<ID_DO_USUARIO_DE_SISTEMA>" \
  --form-string 'tasks=["MANAGE","ADVERTISE","ANALYZE","DRAFT"]' \
  --form-string "business=<ID_DO_BM>" \
  --form-string "access_token=<TOKEN>"
```

## Como evitar desde o início

- No fluxo de conexão de conta do seu SaaS, depois que o cliente compartilhar, faça a atribuição automaticamente e teste uma escrita que não cria nada (um conjunto com `execution_options=["validate_only"]`) antes de mostrar "conectado".
- Mostre ao usuário a diferença entre "conectado para leitura" e "conectado para criar anúncios". São estados diferentes na Meta.
