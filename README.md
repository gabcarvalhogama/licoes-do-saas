# Lições do SaaS

Bugs, armadilhas e pegadinhas que apareceram em SaaS de verdade, em produção, transformados em lições curtas. A ideia é simples: quem está construindo um SaaS agora não precisa perder a mesma madrugada.

Cada lição conta **o sintoma** (o que você vê), **a causa** (o que estava acontecendo de fato), **como resolver** e, principalmente, **como evitar desde o primeiro dia**.

## Como usar

- Procure pela plataforma nas tabelas abaixo, ou cole a mensagem de erro na busca do GitHub. As lições trazem o texto exato do erro sempre que ele existe.
- Cada lição se lê sozinha. Leia só o que interessa.
- As lições não dizem de qual produto vieram. O que importa é o problema.
- Limite de API, preço e versão mudam. Toda lição diz quando foi vista; confira a documentação atual antes de confiar num número.

## Lições

### Supabase e Postgres

| Lição | O que quebrou |
|---|---|
| [Uma segunda FK para a mesma tabela quebra o embed do PostgREST](licoes/supabase-e-postgres/segunda-fk-quebra-embed-do-postgrest.md) | tela carregando para sempre |
| [Esconder uma coluna com REVOKE SELECT quebra o upsert que grava nela](licoes/supabase-e-postgres/revogar-select-de-coluna-quebra-upsert.md) | conectar conta de integração |
| [Relógio atrasado faz o token vencido continuar indo, e o 401 vira a tela errada](licoes/supabase-e-postgres/token-vencido-por-relogio-atrasado.md) | usuário "sem acesso" de vez em quando |
| [No self-host, a API admin do Auth pode recusar a chave nova](licoes/supabase-e-postgres/gotrue-self-hosted-recusa-chave-nova-no-admin.md) | criar e editar usuário |
| [No self-host, a Edge Function editada roda o código antigo até reiniciar](licoes/supabase-e-postgres/edge-function-editada-nao-muda-sem-restart.md) | correção que não entrava no ar |
| [Extensão criada sem SCHEMA some quando a carga troca o schema de lugar](licoes/supabase-e-postgres/extensao-criada-sem-schema-some-na-troca-de-schema.md) | busca com tempo esgotado por semanas |
| [Busca por similaridade lenta numa VPS pequena: o gargalo costuma ser o disco, e a ordem da tabela resolve](licoes/supabase-e-postgres/busca-lenta-em-vps-e-disco-e-nao-cpu.md) | busca de 20 s caindo no tempo limite |

### Infraestrutura

| Lição | O que quebrou |
|---|---|
| [Trocar a pasta montada no container deixa o site fora do ar](licoes/infra/trocar-pasta-montada-no-container-da-403.md) | site inteiro com 403 |
| [Duas stacks do Compose com o mesmo nome de projeto derrubam uma à outra](licoes/infra/compose-com-mesmo-nome-de-projeto-derruba-outra-stack.md) | login de outro SaaS com 502 |
| [Atrás do ingress do Swarm, todo acesso chega com o mesmo IP interno](licoes/infra/ingress-do-swarm-esconde-o-ip-real.md) | investigação de incidente |
| [`docker logs` não é log de auditoria](licoes/infra/docker-logs-nao-guarda-o-incidente.md) | investigação de incidente |
| [Agendador do Laravel em container sem init acumula processos zumbis](licoes/infra/agendador-laravel-sem-init-acumula-zumbis.md) | tabela de processos do servidor enchendo |

### Meta (Facebook, Instagram, WhatsApp)

| Lição | O que quebrou |
|---|---|
| [Conta de anúncio compartilhada: o token lê, mas não escreve](licoes/meta/conta-de-anuncio-compartilhada-le-mas-nao-escreve.md) | criar anúncio pela API |
| [Token de usuário da Meta cai quando a pessoa troca a senha](licoes/meta/token-de-usuario-cai-quando-a-senha-muda.md) | relatório diário sem os números |
| [A tag HUMAN_AGENT só vale para resposta digitada por uma pessoa](licoes/meta/tag-human-agent-so-em-resposta-de-pessoa.md) | IA e follow-up respondendo fora da janela de 24 h |
| [Clique para WhatsApp com erro 2490257 ou 2446886: o conjunto está na página errada](licoes/meta/clique-para-whatsapp-erro-2490257-pagina-errada.md) | campanha que não subia |
| [App Review da Meta: as travas do formulário](licoes/meta/app-review-da-meta-travas-do-formulario.md) | envio do app para revisão |
| [Publicar no Instagram pela Graph API](licoes/meta/publicar-no-instagram-pela-graph-api.md) | publicação agendada |
| [O Instagram recusa nome de perfil com "WhatsApp"](licoes/meta/nome-de-perfil-com-marca-da-meta-e-recusado.md) | nome do perfil do produto |

### Google

| Lição | O que quebrou |
|---|---|
| [Refresh token vencido do Google parece "o sistema caiu"](licoes/google/refresh-token-vencido-parece-servico-fora-do-ar.md) | relatórios automáticos |
| [Google Ads API com PERMISSION_DENIED pela MCC: teste o acesso direto](licoes/google/google-ads-permission-denied-teste-o-acesso-direto.md) | leitura de conta de anúncio |

### IA

| Lição | O que quebrou |
|---|---|
| [Um limite diário do provedor de transcrição deixou o agente mudo para áudio](licoes/ia/limite-diario-do-provedor-calou-o-agente.md) | agente de atendimento |
| [A transcrição da OpenAI recusa o áudio quando a extensão não bate](licoes/ia/transcricao-recusa-extensao-que-nao-bate.md) | áudio gravado no navegador |
| [O agente diz que não consegue abrir a imagem porque a ferramenta só entregou o nome do arquivo](licoes/ia/agente-diz-que-nao-abre-a-imagem.md) | cliente tendo que repetir o dado do print |

### E-mail

| Lição | O que quebrou |
|---|---|
| [A chave restrita do Resend só envia](licoes/email/chave-restrita-do-resend-so-envia.md) | e-mail de produto novo |

### Mobile

| Lição | O que quebrou |
|---|---|
| [`pusher-js` no React Native: o import default quebra só no APK](licoes/mobile/pusher-js-quebra-so-no-apk.md) | app Android em tela branca |
| [Acabou a cota de builds do EAS: gere o AAB na sua máquina](licoes/mobile/build-android-sem-eas.md) | atualização do app |

### APIs em geral

| Lição | O que quebrou |
|---|---|
| [A API de índices do Banco Central recusa série diária longa e às vezes responde vazio](licoes/apis-em-geral/banco-central-sgs-limites-e-resposta-vazia.md) | cálculo de correção e juros |
| [O `urllib` do Python leva 403 onde o `curl` passa](licoes/apis-em-geral/urllib-do-python-leva-403-onde-o-curl-passa.md) | scripts de integração |

### Produto

| Lição | O que quebrou |
|---|---|
| [O agendador que olha só a data publica rascunho](licoes/produto/agendador-que-olha-so-a-data-publica-rascunho.md) | publicação sem aprovação |

### LGPD e CDC

| Lição | O que quebrou |
|---|---|
| [Checklist LGPD e CDC para SaaS, e o que faltou em quatro SaaS auditados](licoes/lgpd-e-cdc/checklist-lgpd-e-cdc-para-saas.md) | conformidade de todos os produtos |

### Frontend

| Lição | O que quebrou |
|---|---|
| [Um ancestral com `backdrop-filter` muda o `position: fixed` do filho](licoes/frontend/backdrop-filter-quebra-position-fixed.md) | menu mobile cortado |
| [`placeholderData` mostra as mensagens do contato anterior ao trocar de conversa](licoes/frontend/placeholderdata-mostra-a-conversa-anterior.md) | conversa errada na tela por um instante |

### Ferramentas

| Lição | O que quebrou |
|---|---|
| [`git worktree remove` entra na junction e apaga o `node_modules` original](licoes/ferramentas/git-worktree-com-junction-apaga-node-modules.md) | ambiente de desenvolvimento |

## Contribuir

Viveu uma armadilha dessas? Leia o [CONTRIBUTING.md](CONTRIBUTING.md) e use o [modelo de lição](modelo.md). Sem tempo para escrever, abra uma issue com o modelo "Nova lição".

## Licença

O conteúdo está sob [Creative Commons Atribuição 4.0](https://creativecommons.org/licenses/by/4.0/deed.pt-br): pode copiar, adaptar e usar em curso, post ou documentação interna, desde que cite a fonte.
