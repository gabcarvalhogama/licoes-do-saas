# `docker logs` não é log de auditoria: quando o incidente aparece, o que importava já foi apagado

> **Em uma frase:** copie os logs dos containers críticos para arquivo, um por dia, com retenção definida, antes de precisar deles.

**Plataforma:** Docker · **Impacto:** investigação de um acesso indevido com só três horas de histórico no gateway · **Visto em:** dez/2026

## O sintoma

Na investigação de um incidente, o `docker logs` do gateway (Kong) ia só até umas três horas antes. O que aconteceu antes disso não existia mais em lugar nenhum.

## A causa

O driver de log do Docker rotaciona por tamanho (`max-size` e `max-file`). Com a configuração daquele servidor, cada container guardava uns 30 MB. Num gateway que registra toda requisição, 30 MB são poucas horas.

## Como resolver

A solução usada foi um serviço do systemd por container (`docker-logtail@<container>.service`) que segue o `docker logs -f` e grava em `/var/log/<pasta>/<container>/AAAA-MM-DD.log`, com limpeza dos arquivos com mais de 90 dias. Tudo em UTC.

Outros caminhos que resolvem o mesmo problema:

- driver de log `journald`, com a retenção configurada no journal;
- um coletor (Vector, Fluent Bit, Promtail) mandando os logs para fora do servidor.

## Como evitar desde o início

- Defina a retenção pelo que você vai precisar investigar (30 a 90 dias), não pelo padrão do Docker.
- Guarde auth, gateway, banco e funções. Um ataque aparece cruzando os quatro.
- Escreva em algum lugar que os logs estão em UTC. Na hora do incidente, ninguém lembra.
- Log que mora só no próprio servidor some junto com ele, e quem invadiu com root pode apagar. Para segurança de verdade, mande uma cópia para fora.
