# Lições do SaaS

Repositório **público**. Tudo que entra aqui pode ser lido por qualquer pessoa na internet e fica no histórico do Git para sempre.

## Regra número um: anonimizar

Lição nunca diz de qual SaaS ela veio. Antes de escrever, e de novo antes de commitar, tire:

- nome de produto, empresa, cliente e pessoa (inclusive de quem relatou o bug);
- domínio, URL, IP, porta, nome de VPS, servidor ou container que identifique o produto;
- ID de conta (Meta, Google Ads, Business Manager, app, organização), ID de instância, hash de commit, caminho de pasta do projeto;
- token, chave, senha, e-mail, telefone, mesmo parcial;
- nome de tabela ou coluna que só existe num produto (troque por um genérico: `contas_conectadas`, `conversas`, `publicacoes`).

Pode ficar: nome da plataforma externa (Supabase, Meta, Groq, Expo), código e mensagem de erro, versão de biblioteca, mês e ano.

## Como escrever uma lição

- Uma lição por arquivo, a partir do `modelo.md`, na pasta da plataforma em `licoes/`.
- Nome do arquivo em kebab-case, sem acento, dizendo a lição.
- Título é a lição numa afirmação, não o assunto.
- Mensagem de erro copiada exata, em bloco de código.
- Só fato visto. Hipótese aparece escrita como hipótese ("causa provável").
- Limite de API, preço e versão levam o mês em "Visto em".
- Português do Brasil, frases curtas, sem travessão.
- Ao criar, renomear ou apagar lição, atualize a tabela da categoria no `README.md`.

## Antes de commitar

1. Procure vazamento: `git diff --cached | grep -inE "https?://|@|[0-9]{8,}|sk-|sb_|eyJ"` e leia cada resultado.
2. Confira se todo link do `README.md` aponta para um arquivo que existe.
3. Commit e push só com o ok do mantenedor.
