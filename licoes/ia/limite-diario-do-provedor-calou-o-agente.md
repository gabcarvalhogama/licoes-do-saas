# Um limite diário do provedor de transcrição deixou o agente de IA mudo para áudio

> **Em uma frase:** toda chamada a um provedor de IA precisa de um provedor reserva, e a falha de uma etapa não pode encerrar o fluxo em silêncio.

**Plataforma:** Groq (Whisper) e OpenAI · **Impacto:** o agente de atendimento parou de responder mensagens de áudio de todos os clientes · **Visto em:** dez/2026

## O sintoma

De um dia para o outro, os áudios recebidos no WhatsApp ficaram sem transcrição, e o agente de IA não respondia nenhum deles. Mensagens de texto continuavam funcionando.

## A causa

A conta do Groq estava no plano on demand, que em dezembro de 2026 limitava o `whisper-large-v3-turbo` a **100 pedidos por dia**. O limite é da conta, somando todos os clientes do SaaS. Passou de 100, o Groq recusava.

E o webhook que recebe as mensagens retornava cedo quando a transcrição falhava, antes de chamar a IA. O limite de um provedor virou silêncio total para o cliente final.

## Como resolver

Tentar o Groq e, se falhar por qualquer motivo, transcrever pela OpenAI. Registrar no log de uso qual provedor atendeu, para saber quanto do tráfego está caindo no reserva.

```ts
async function transcrever(audio: Blob, nomeDoArquivo: string) {
  try {
    return await transcreverNoGroq(audio, nomeDoArquivo);
  } catch (erro) {
    console.warn('groq falhou, usando openai', erro);
    return await transcreverNaOpenAI(audio, nomeDoArquivo);
  }
}
```

Ao trocar de provedor, veja também [a lição sobre a extensão do arquivo](transcricao-recusa-extensao-que-nao-bate.md).

## Como evitar desde o início

- Leia a página de limites do plano antes de ir para produção e faça a conta: pedidos por dia vezes número de clientes.
- O limite é da conta, não do cliente. Um cliente que manda muito áudio consome a cota de todos.
- Etapa auxiliar que falha (transcrição, resumo, classificação) não pode derrubar a etapa principal. Se a transcrição falhar de vez, o agente ainda pode responder "não consegui ouvir seu áudio, pode escrever?".
- Alerta quando a taxa de falha de um provedor sobe. Aqui, quem avisou foi o cliente.

## Para saber mais

- [Groq: Rate Limits](https://console.groq.com/docs/rate-limits)
