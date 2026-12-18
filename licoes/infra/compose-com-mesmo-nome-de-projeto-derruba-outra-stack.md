# Duas stacks do Docker Compose com o mesmo nome de projeto derrubam uma à outra

> **Em uma frase:** dê um nome único a cada stack com `name:` no topo do `compose.yml`, e confira esse campo em todo compose copiado de modelo.

**Plataforma:** Docker Compose (Supabase self-hosted) · **Impacto:** o login de outro SaaS, no mesmo servidor, passou a dar 502 · **Visto em:** dez/2026

## O sintoma

Três Supabase self-hosted rodavam lado a lado na mesma VPS, cada um na sua pasta. Alguém rodou `docker compose up` em um deles, e o login de **outro** SaaS caiu:

```
502 Bad Gateway
```

## A causa

O Compose identifica um container pelo par **nome do projeto + nome do serviço**, não pelo `container_name`. As três stacks tinham o mesmo nome de projeto, `supabase`. Quando o `up` rodou numa delas, o Compose viu o serviço `auth` do projeto `supabase`, achou que era dele e o substituiu pelo da outra pasta.

De onde vem o nome repetido: sem nome explícito, o Compose usa o nome da pasta. E o compose oficial do Supabase self-hosted já começa com `name: supabase` fixo. Quem copia o modelo para mais de uma stack fica com projetos de mesmo nome sem perceber.

## Como resolver

Na hora: suba de novo o serviço derrubado a partir da pasta certa e reinicie o gateway dela.

```bash
cd /caminho/da/stack-que-caiu
docker compose up -d --no-deps auth
docker restart <kong-dessa-stack>
```

De vez: nome único por stack.

```yaml
# compose.yml
name: produto-a-supabase

services:
  # ...
```

Ou `docker compose -p produto-a-supabase ...` em todo comando, ou `COMPOSE_PROJECT_NAME=produto-a-supabase` no `.env` da pasta. O nome escrito no arquivo é o mais seguro, porque ninguém precisa lembrar dele.

Mudar o nome de uma stack que já está rodando faz o Compose tratá-la como nova. Faça numa janela de manutenção: `down` com o nome antigo, depois `up` com o novo.

## Como evitar desde o início

- Toda stack nasce com `name:` próprio, mesmo que seja a única no servidor hoje.
- Desconfie de compose copiado de modelo: leia o topo do arquivo.
- `docker compose ls` mostra os projetos que o Compose conhece. Duas pastas diferentes aparecendo como um projeto só é este problema.

## Para saber mais

- [Docker: Specify a project name](https://docs.docker.com/compose/how-tos/project-name/)
