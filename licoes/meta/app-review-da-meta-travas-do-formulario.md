# App Review da Meta: as travas do formulário que não estão escritas em lugar nenhum

> **Em uma frase:** cadastre a plataforma Website antes de tudo, confira o que o autopreenchimento copia e espere o contador de chamadas atualizar antes de enviar.

**Plataforma:** Meta for Developers (App Review) · **Impacto:** dias perdidos no envio de um app para revisão das permissões de WhatsApp e Instagram · **Visto em:** dez/2026

Quem integra WhatsApp Business, Instagram ou Páginas num SaaS precisa passar pelo App Review para usar as permissões nas contas dos clientes. O formulário novo tem travas que só aparecem quando você bate nelas.

## O que travou e como passar

- **O campo "Instruções para o analista" não liberava.** Ele só aparece depois de cadastrar a plataforma **Website** em Configurações > Básico. As instruções ficam no botão "Adicionar ou atualizar as instruções", dentro da plataforma, e não na tela da revisão.
- **Tratamento de dados com o dono errado.** A seção tem a opção "Preencher automaticamente de outro app". Ela copia tudo, inclusive o **controlador dos dados**, que era a empresa do outro app. Confira campo a campo depois de usar.
- **Contador de chamadas atrasado.** Cada permissão exige chamadas de teste à API, e o contador do painel leva até 24 horas para mostrar. Faça as chamadas, espere o contador subir e só então envie.
- **`whatsapp_business_management` pede "Descrição do negócio"** no card da permissão, antes do botão Começar. Aparece uma sugestão escrita por IA; o campo de verdade fica embaixo dela.
- **O ícone do app só entra arrastando** o arquivo para a área de soltar. Não há botão para escolher arquivo.
- **Salvar às vezes pede dois cliques:** o primeiro termina o upload do vídeo, o segundo salva.
- **O diálogo de cada permissão leva uns 10 segundos para abrir.** Não é travamento.

## Como evitar desde o início

- Comece o App Review no início do projeto, não na semana do lançamento. Revisão negada volta para o fim da fila.
- Grave os vídeos de demonstração com uma conta de teste, mostrando o fluxo inteiro: login, consentimento e o uso de cada permissão pedida.
- Tenha a política de privacidade e a página de exclusão de dados publicadas antes de abrir o formulário.
