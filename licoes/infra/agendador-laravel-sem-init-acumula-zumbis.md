# Agendador do Laravel em container sem init acumula processos zumbis

> **Em uma frase:** o container que roda `schedule:work` precisa de um init como PID 1 (`init: true` no Compose).

**Plataforma:** Docker, Laravel · **Impacto:** milhares de processos zumbis na VPS, risco de esgotar o limite de processos do servidor inteiro · **Visto em:** 12/2026

## O sintoma

`top` na VPS mostrando muitos zumbis, todos filhos do agendador:

```
Tasks: 1015 total,   1 running, 441 sleeping,   0 stopped, 573 zombie
```

```
$ ps --ppid <pid do schedule:work> -o stat= | grep -c Z
1370
```

```
   3713 Z       06:08:53 [php] <defunct>
   3731 Z       06:08:52 [php] <defunct>
```

O contador de PIDs do container no `docker stats` cresce sem parar (1371 num container que deveria ter 1 ou 2). Eram uns 200 novos por hora.

## A causa

O serviço do Compose rodava `php artisan schedule:work` direto, e ele virava o PID 1 do container.

Três tarefas eram agendadas a cada minuto com `->runInBackground()`. O Laravel dispara cada uma assim:

```
sh -c ('php' 'artisan' tarefa > '/dev/null' 2>&1 ; 'php' 'artisan' schedule:finish "..." "$?") > '/dev/null' 2>&1 &
```

O `&` deixa o processo órfão. No Linux, o órfão passa a ser filho do PID 1 do container. Quem herda precisa chamar `wait()` para recolher o filho que terminou. Um init de verdade faz isso. O `schedule:work` não faz, porque só cuida dos processos que ele mesmo abriu. Cada tarefa que terminava virava zumbi.

Zumbi não gasta CPU, mas ocupa uma entrada na tabela de processos. O limite do servidor (`/proc/sys/kernel/threads-max`, 63 mil nessa VPS de 8 GB) vale para o servidor inteiro. Sem deploy por uns 12 dias, nenhum serviço da máquina conseguiria abrir processo novo.

## Como resolver

No serviço do agendador:

```yaml
scheduler:
  command: ["php", "/var/www/html/artisan", "schedule:work"]
  init: true
```

Recrie só esse container (`docker compose -p <projeto> up -d --no-deps scheduler`). O PID 1 passa a ser o `docker-init` (tini), que recolhe os órfãos. Os zumbis antigos somem junto com o container velho.

Para conferir:

```
$ docker top <container> -o pid,ppid,args
... /sbin/docker-init -- ... schedule:work
$ docker top <container> -o stat | grep -c Z
0
```

## Como evitar desde o início

- Todo container que dispara subprocessos em segundo plano (agendador, worker que roda shell, cron dentro do container) sobe com `init: true` ou com uma imagem que já traga um init (tini, dumb-init, s6).
- Depois do deploy, olhe o número de PIDs do container no `docker stats`. Se só cresce, tem órfão sem dono.
- Desconfie de `runInBackground()` em tarefa de minuto em minuto. Além dos órfãos, cada execução inicia o framework inteiro de novo.

## Para saber mais

- [Docker: opção `--init`](https://docs.docker.com/reference/cli/docker/container/run/#init)
- [Laravel: tarefas em segundo plano](https://laravel.com/docs/scheduling#background-tasks)
