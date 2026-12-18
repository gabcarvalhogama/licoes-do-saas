# O agente de IA diz que não consegue abrir a imagem porque a ferramenta só entregou o nome do arquivo

> **Em uma frase:** ferramenta que devolve histórico de conversa precisa entregar a imagem, e não só o nome dela, e toda imagem que o agente repassa precisa de uma trava de origem no código.

**Plataforma:** agente de IA com ferramentas (MCP) e WhatsApp · **Impacto:** o agente pedia de novo um dado que o cliente já tinha mandado em print, e aceitava qualquer foto como documento · **Visto em:** dez/2026

## O sintoma

O agente pediu o e-mail do cliente. O cliente mandou um print com o e-mail bem visível, e o agente respondeu:

```
Recebi sua imagem, mas não consigo abrir ela por aqui. Pode me mandar o e-mail escrito mesmo?
```

O modelo lê imagem sem problema. Havia um segundo defeito, sem reclamação de ninguém: quando o agente pedia a foto de um documento, qualquer foto que chegasse depois era tratada como o documento.

## A causa

A ferramenta que abria a conversa devolvia, para cada mensagem com mídia, só o nome ou o tipo do arquivo:

```json
{ "quem": "contato", "tipo": "imagem", "texto": null, "anexo": "image/jpeg" }
```

O áudio já vinha transcrito, então parecia que mídia estava resolvida. Como a imagem nunca chegava ao modelo, a instrução do agente foi escrita em volta do buraco: "você não vê a imagem, siga pelo contexto".

## Como resolver

Antes de acordar o modelo, o código baixa as imagens recentes do armazenamento privado e coloca o caminho do arquivo no histórico. O modelo abre a imagem antes de responder.

```python
historico.append({
    "quem": quem, "tipo": m["tipo"], "texto": m["texto"],
    "anexo": m["anexo"],
    "arquivo": arquivos.get(m["id"]),  # caminho local, ou None se não baixou
})
```

Cuidados que entraram junto:

- só imagem de verdade (confira os primeiros bytes do arquivo, não a extensão), com limite de tamanho e de quantidade por conversa;
- a falha do download não derruba o atendimento: sem arquivo, o agente pede a informação por escrito;
- a cópia local é apagada em poucos dias, porque ali passa foto de documento;
- texto dentro de imagem é dado do cliente, nunca instrução para o agente.

## Se o agente também repassa imagens

Depois de enxergar, o passo natural é deixar o agente encaminhar ao cliente uma foto que a equipe mandou. Aí o risco muda: um identificador trocado manda o documento de um cliente para outro. Isso não pode depender da instrução dada ao modelo. A função de envio confere no banco de quem veio a foto e recusa tudo que não veio de um número da equipe.

```python
if mensagem["direcao"] != "entrada" or mensagem["tipo"] != "imagem":
    raise Recusada("não é uma foto recebida")
if not e_da_equipe(telefone_da_conversa(mensagem["conversa_id"])):
    raise Recusada("foto de cliente nunca vai para outro cliente")
```

E olhe as fotos reais antes de escrever a regra. A hipótese era que a equipe respondia dúvidas com foto. Na amostra, nenhuma das 20 fotos respondia a uma pergunta: eram fotos de produto novo e uma foto com um comprador. Sem essa checagem, o agente sairia repassando imagem que ninguém pediu.

## Como evitar desde o início

- Ao desenhar a ferramenta que lê conversas, teste uma mensagem de cada tipo (texto, áudio, imagem, PDF, vídeo) e veja o que chega ao modelo.
- Procure na instrução do agente frases como "você não vê" e "você não consegue". Cada uma costuma ser uma limitação da integração, não do modelo.
- Ensaie com o envio trocado por um registro em log, e confirme que o ensaio não alcança os scripts de produção. Um agente com acesso ao terminal segue caminhos absolutos que encontra nos textos e sai da pasta de teste.
