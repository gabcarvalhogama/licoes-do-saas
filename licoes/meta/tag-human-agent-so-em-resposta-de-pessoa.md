# A tag HUMAN_AGENT do Messenger e do Instagram só vale para resposta digitada por uma pessoa

> **Em uma frase:** de 24 h a 7 dias depois da última mensagem do cliente, só uma pessoa pode responder com `HUMAN_AGENT`. IA, régua de follow-up e gatilho automático param nas 24 h.

**Plataforma:** Meta (Messenger Platform e Instagram Messaging) · **Impacto:** risco de reprovar o App Review ou de bloqueio da página por uso indevido da tag · **Visto em:** 12/2026

## O sintoma

Nenhum erro aparece. A API aceita a mensagem com a tag e entrega normalmente, inclusive quando quem escreveu foi um robô. O problema só fica visível quando você lê o código com o App Review na frente: a permissão **Human Agent** pede para explicar quem envia com a tag, e a resposta honesta era "qualquer envio, automático também".

## A causa

Fica fácil errar quando a regra de janela é escrita num lugar só, compartilhado por todos os envios:

```php
// todo envio para Instagram/Messenger passava por aqui
return $ultimaDoCliente->gte(now()->subHours(24))
    ? ['messaging_type' => 'RESPONSE']
    : ['messaging_type' => 'MESSAGE_TAG', 'tag' => 'HUMAN_AGENT'];
```

Centralizar a janela é uma boa ideia: o WhatsApp oficial (24 h), o Instagram e o Messenger (24 h, ou 7 dias com a tag) ficam todos no mesmo arquivo. O defeito é que essa função não sabia **quem** estava enviando. A IA, a régua de follow-up e os gatilhos herdaram os 7 dias da tag humana.

## Como resolver

Passe a origem da mensagem para a regra de janela e só libere a tag para quem é pessoa:

```php
public static function motivoFechada(Conversa $c, bool $humano = false): ?string
{
    // Instagram/Messenger
    if (!$humano) {
        return $c->ultima_entrada_em?->gte(now()->subHours(24)) ? null
            : 'Passaram 24 h: só uma pessoa da equipe pode responder agora (até 7 dias).';
    }
    return $c->ultima_entrada_em?->gte(now()->subDays(7)) ? null : 'Passaram 7 dias.';
}

public static function tipoDeEnvio(Conversa $c, bool $humano = false): array
{
    return !$humano || $c->ultima_entrada_em?->gte(now()->subHours(24))
        ? ['messaging_type' => 'RESPONSE']
        : ['messaging_type' => 'MESSAGE_TAG', 'tag' => 'HUMAN_AGENT'];
}
```

No cliente da API, `$humano` vem da origem gravada na mensagem (por exemplo, `origem === 'equipe'`). Deixe o padrão como `false`: quem esquecer de informar a origem cai na regra mais restrita, não na mais permissiva.

## Como evitar desde o início

- Grave em toda mensagem de saída quem a gerou (pessoa, IA, automação). Essa coluna decide a janela e também responde ao revisor da Meta.
- Escreva um teste que tente um envio automático entre 24 h e 7 dias e confira que ele **não** sai.
- No App Review, o texto da permissão Human Agent precisa dizer que a tag só é usada quando uma pessoa digita a resposta, e o vídeo deve mostrar isso.

## Para saber mais

- [Messenger Platform: Message Tags (HUMAN_AGENT)](https://developers.facebook.com/docs/messenger-platform/send-messages/message-tags/)
- [Instagram Messaging: Human Agent](https://developers.facebook.com/docs/messenger-platform/instagram/features/send-message/)
