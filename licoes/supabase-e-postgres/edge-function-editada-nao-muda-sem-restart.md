# No self-host, a Edge Function editada continua rodando o código antigo até você reiniciar o container

> **Em uma frase:** depois de copiar o código novo das functions, reinicie o container do edge runtime e confirme pelo log que a versão nova subiu.

**Plataforma:** Supabase self-hosted (edge-runtime) · **Impacto:** correções "publicadas" que não estavam valendo, em dois produtos diferentes · **Visto em:** dez/2026

## O sintoma

O código corrigido foi copiado para a pasta das functions no servidor, e o comportamento continuou igual. Em outra ocasião, `docker compose up -d` depois do sync também não mudou nada.

## A causa

Duas coisas somadas:

1. O roteador do edge runtime guarda em cache o worker de cada função depois do primeiro uso. Trocar o `index.ts` no disco não invalida esse cache.
2. `docker compose up -d` só recria o container quando a configuração dele mudou. Código novo num volume montado não conta como mudança.

Para confundir mais: função nova, numa pasta nova, é carregada sem restart. Então às vezes "funciona sem reiniciar" e às vezes não.

## Como resolver

```bash
docker restart <container-das-edge-functions>
docker logs --since 2m <container-das-edge-functions> | grep <algo-que-só-a-versão-nova-escreve>
```

O restart derruba por alguns segundos tudo que roda nesse container, inclusive workers de fila. Faça fora do horário de pico.

## Como evitar desde o início

- O script de deploy das functions termina com `docker restart`, nunca só com `up -d`.
- Confira com `docker inspect` qual pasta o container monta de fato e copie para ela. Ter duas cópias do código no servidor (a do repositório e a do volume) é receita para editar a errada.
- Escreva no log, quando a função sobe, a versão do código (hash do commit). Assim "subiu ou não subiu" vira uma busca no log.
