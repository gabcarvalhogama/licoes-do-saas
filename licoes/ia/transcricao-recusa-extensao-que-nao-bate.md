# A transcrição da OpenAI recusa o áudio quando a extensão do nome não bate com o formato

> **Em uma frase:** escolha a extensão do arquivo pelo mimetype real; nunca use um nome fixo como `audio.ogg`.

**Plataforma:** OpenAI (whisper-1, gpt-4o-mini-transcribe) · **Impacto:** áudios gravados no navegador ficaram sem transcrição · **Visto em:** dez/2026

## O sintoma

Depois da troca de provedor de transcrição, os áudios gravados no painel web passaram a falhar com:

```
Audio file might be corrupted or unsupported
```

Os áudios que chegavam do WhatsApp continuavam passando.

## A causa

O código enviava todo arquivo com o nome fixo `audio.ogg`. O áudio do WhatsApp é ogg de verdade. O áudio gravado no navegador (MediaRecorder) é `webm`. O provedor anterior ignorava a extensão. A OpenAI leva a extensão em conta e, com `.ogg` num conteúdo webm, recusa.

## Como resolver

Escolha a extensão nesta ordem: o mimetype que veio com a mensagem, depois o `blob.type`, depois a extensão da URL de origem.

```ts
const EXTENSOES: Record<string, string> = {
  'audio/webm': 'webm',
  'audio/ogg': 'ogg',
  'audio/mpeg': 'mp3',
  'audio/mp4': 'm4a',
  'audio/wav': 'wav',
  'audio/x-wav': 'wav',
};

function nomeDoArquivo(mimetype: string | undefined, blob: Blob, url?: string) {
  const tipo = (mimetype || blob.type || '').split(';')[0].trim();
  const ext = EXTENSOES[tipo] ?? url?.split('?')[0].split('.').pop() ?? 'ogg';
  return `audio.${ext}`;
}
```

O `split(';')` existe porque o navegador costuma mandar `audio/webm;codecs=opus`.

## Como evitar desde o início

- Guarde o mimetype junto com o arquivo, no storage e na mensagem. Sem ele, você vai ter que adivinhar depois.
- Ao trocar de provedor de IA, rode o mesmo lote de arquivos reais nos dois antes de virar a chave. A tolerância a entrada malformada muda de um para outro.
- Gravação de poucos bytes (5 bytes, por exemplo) é falha do gravador do navegador, não da transcrição. Barre no upload.
