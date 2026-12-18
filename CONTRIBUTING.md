# Como contribuir

Viveu um bug ou uma armadilha construindo um SaaS? Ela cabe aqui.

## O que vira lição

- Bug ou armadilha real, que aconteceu com você, com sintoma que dá para reconhecer.
- Integração com plataforma externa (Meta, Google, WhatsApp, gateway de pagamento, provedor de IA, e-mail), infraestrutura, autenticação, banco, mobile, LGPD.
- Coisa que a documentação não conta, ou conta num lugar que ninguém lê.

## O que não vira

- Opinião sem caso por trás.
- Tutorial genérico que já existe em todo lugar.
- Propaganda de produto ou serviço.

## Como escrever

1. Copie o [`modelo.md`](modelo.md) para a pasta da plataforma em [`licoes/`](licoes/). Se nenhuma pasta servir, crie uma.
2. Nome do arquivo em kebab-case, sem acento, dizendo a lição: `trocar-pasta-montada-no-container-da-403.md`.
3. O título é a lição numa afirmação, não o assunto. "Trocar a pasta montada no container deixa o site fora do ar" é melhor que "Docker e bind mount".
4. Traga a mensagem de erro exata, num bloco de código.
5. Só fato que você viu. Hipótese aparece como hipótese.
6. Limite de API, preço e versão mudam: registre o mês em "Visto em".
7. Adicione a lição na tabela da categoria no [`README.md`](README.md).

## Antes de enviar, limpe

Este repositório é público. Tire da lição:

- nome de cliente, de pessoa e do seu produto;
- domínio, IP, nome de servidor ou de container que identifique o sistema;
- ID de conta (Meta, Google Ads, Business Manager, app, organização), hash de commit;
- token, chave, senha, e-mail, telefone, mesmo que parcial;
- print com dado pessoal.

Nome da plataforma externa, código de erro, mensagem de erro e versão de biblioteca podem ficar.

## Sem tempo para escrever?

Abra uma [issue com o modelo "Nova lição"](../../issues/new?template=nova-licao.md) contando o que aconteceu. A gente transforma em lição.
