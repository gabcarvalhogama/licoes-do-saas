# Trocar a pasta montada no container, em vez do conteúdo dela, deixa o site fora do ar

> **Em uma frase:** no deploy, copie os arquivos para dentro da pasta montada; não apague nem substitua a pasta.

**Plataforma:** Docker (bind mount) · **Impacto:** site inteiro respondendo 403 por alguns minutos · **Visto em:** dez/2026

## O sintoma

O deploy do front gerava o build numa pasta nova e trocava pela antiga (algo como `rm -rf dist && mv dist-novo dist`). Logo depois, o site inteiro passou a responder `403`.

## A causa

O container do servidor web montava `dist/` por bind mount. Bind mount de diretório se prende ao diretório em si (o inode), não ao caminho. Quando a pasta foi apagada e outra foi colocada no mesmo caminho, o container continuou preso à pasta antiga, que estava apagada e vazia. Sem `index.html`, o servidor respondeu 403.

## Como resolver

Na hora: reinicie o container, que monta de novo o caminho atual.

```bash
docker restart <container-do-front>
```

De vez: copie o conteúdo para dentro da pasta existente.

```bash
rsync -a --delete dist-novo/ /caminho/montado/dist/
```

## Como evitar desde o início

- Se quiser deploy atômico com troca de pasta, monte no container a pasta **pai** e troque um symlink dentro dela.
- Depois do deploy, teste pelo navegador ou por um health check que confira o conteúdo da página. Se houver Cloudflare na frente bloqueando bots, um `curl` simples pode levar 403 de qualquer jeito e não serve de teste.
