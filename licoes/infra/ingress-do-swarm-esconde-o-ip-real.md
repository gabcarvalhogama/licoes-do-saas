# Atrás do ingress do Docker Swarm, todo acesso chega com o mesmo IP interno

> **Em uma frase:** publique a porta do proxy em modo `host` e diga a cada camada em quem ela pode confiar para ler o IP real.

**Plataforma:** Docker Swarm, Traefik, Kong, Cloudflare · **Impacto:** durante um incidente de segurança, não dava para separar o atacante dos usuários legítimos · **Visto em:** dez/2026

## O sintoma

Nos logs do gateway, do auth e do banco, todo acesso aparecia com o mesmo IP:

```
10.0.0.2
```

## A causa

O Traefik rodava como serviço do Swarm com a porta 443 publicada em modo `ingress`, que é o padrão. No ingress, o Swarm faz NAT pela routing mesh, e o IP de origem que chega ao container é o do próprio ingress. O Traefik não confiava em quem mandava `X-Forwarded-For`, e o Kong atrás dele também não. O IP real se perdia em duas camadas.

## Como resolver

Três camadas, três ajustes.

**1. Swarm:** porta do proxy publicada em modo host.

```yaml
ports:
  - target: 443
    published: 443
    protocol: tcp
    mode: host
```

**2. Traefik:** confiar nos cabeçalhos de encaminhamento só quando vêm da Cloudflare ([lista oficial de IPs](https://www.cloudflare.com/ips/)).

```
--entrypoints.websecure.forwardedHeaders.trustedIPs=<faixas da Cloudflare>
```

**3. Kong (ou qualquer gateway atrás do proxy):** confiar na rede do proxy e ler o IP do cabeçalho.

```
KONG_TRUSTED_IPS=<rede interna onde o proxy está>
KONG_REAL_IP_HEADER=X-Forwarded-For
KONG_REAL_IP_RECURSIVE=on
```

## A segunda armadilha: o próximo deploy desfaz tudo

Esses ajustes foram aplicados com `docker service update`, direto no servidor. Um redeploy da stack (pelo Portainer, por exemplo) recria o serviço a partir do arquivo da stack e desfaz tudo em silêncio. A configuração tem que estar no arquivo da stack, que é a fonte da verdade.

## Como evitar desde o início

- Antes de ir para produção, acesse o sistema de um IP conhecido (o celular no 4G) e procure esse IP no log do gateway e no log do auth.
- Mudança de infraestrutura vai no arquivo versionado, nunca só no comando.
