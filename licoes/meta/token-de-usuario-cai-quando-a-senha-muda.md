# Token de usuário da Meta cai quando a pessoa troca a senha: rotina em servidor usa usuário de sistema

> **Em uma frase:** em tarefa agendada, use token de usuário de sistema do Business Manager, nunca o token do login de uma pessoa.

**Plataforma:** Meta Marketing API e Graph API · **Impacto:** relatório diário enviado dois dias seguidos sem os números de anúncio · **Visto em:** dez/2026

## O sintoma

Um relatório automático rodou por um mês e, de um dia para o outro, passou a sair sem investimento, impressões e conversas. Ninguém tinha mexido no código. O script só registrava:

```
HTTP Error 400: Bad Request
```

O motivo estava no corpo da resposta, que o script não lia:

```
code: 190
error_subcode: 460
Error validating access token: The session has been invalidated because the user changed their password or Facebook has changed the session for security reasons.
```

Um detalhe atrasou a descoberta: na falha, o script assumia gasto zero, e o log dizia "enviado, R$ 0,00 em anúncio". Parecia um dia sem campanha. Naqueles dois dias a conta tinha gastado normalmente.

## A causa

O token no servidor era de uma pessoa. Ele depende da sessão dela no Facebook: se a senha muda, ou se a Meta encerra a sessão por segurança, o token morre na hora, mesmo que fosse de longa duração.

## Como resolver

1. Troque pelo token de um **usuário de sistema** do Business Manager que tenha acesso à conta de anúncio. Ele não depende da senha de ninguém e pode ser gerado sem data de expiração.
2. Antes de trocar, confira em `GET /debug_token`: `type` igual a `SYSTEM_USER`, `expires_at` igual a `0` e o escopo `ads_read`.
3. Teste a leitura da conta certa com o token novo: `GET act_<ID_DA_CONTA>?fields=name,account_status`.
4. Recupere os dias perdidos. O `insights` aceita data passada, então nenhum número se perde.

## Como evitar desde o início

- Rotina sem gente na frente usa usuário de sistema. Token de pessoa só serve para teste ou para a conexão que o próprio cliente faz no seu produto.
- Leia o corpo do erro 400 da Graph API e guarde `code` e `error_subcode`. O status HTTP sozinho não diz nada.
- Falha de consulta não é zero. Trate "não consegui ler" e "gastou R$ 0,00" como resultados diferentes no log e na tela.
- Código 190 pede alerta para quem pode trocar o token, porque tentar de novo não resolve.
