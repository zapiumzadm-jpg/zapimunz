# BM do Facebook

Como criar um aplicativo na BM do Facebook para usar a API do WhatsApp

{% stepper %}
{% step %}
## Passo 1: Criação de Conta e Configuração Inicial

### Criação de Conta na Business Manager (BM)

Acesse o _Facebook Business Manager._

Faça login com sua conta do Facebook.

Clique em "Criar Conta" e siga as instruções para configurar sua conta Business Manager.
{% endstep %}

{% step %}
## Passo 2: Criando um Aplicativo no Facebook Developers

Acesse o _Facebook Developers._

Faça login com sua conta do Facebook.

Clique em "Meus Aplicativos" no canto superior direito e depois em "Criar Aplicativo".

Escolha a categoria "Gerenciar integrações empresariais" e clique em "Avançar".

Preencha o nome do aplicativo, seu e-mail de contato e selecione sua conta Business Manager. Clique em "Criar ID do aplicativo".
{% endstep %}

{% step %}
## Passo 3: Configurando o Aplicativo para Usar o WhatsApp

No painel do seu novo aplicativo, vá para "Configurações" > "Básico".

Anote o "App ID" e o "App Secret", pois você precisará deles mais tarde.

No menu lateral, clique em "Adicionar Produto" e selecione "WhatsApp".

Clique em "Configurar" no WhatsApp.
{% endstep %}

{% step %}
## Passo 4: Ativando a API do WhatsApp

Siga as instruções para configurar uma conta do WhatsApp Business. Você precisará fornecer um número de telefone válido e outras informações comerciais.

No painel do WhatsApp, você verá uma seção para "Access Tokens". Clique em "Generate Token" para gerar um token temporário.

Anote esse token temporário para testes iniciais.
{% endstep %}

{% step %}
## Passo 5: Definindo um Token Permanente no Gerenciador de Negócios

No _Facebook Business Manager,_ vá para "Configurações do Negócio".

No menu lateral, vá para "Sistema de Segurança" > "Tokens de Acesso".

Clique em "Gerar Token" e siga as instruções para gerar um token permanente.

No campo de permissões, selecione as permissões necessárias para a API do WhatsApp, como whatsapp\_business\_messaging, whatsapp\_business\_management, etc.

Anote o token gerado.
{% endstep %}

{% step %}
## Passo 6: Habilitando o Webhook de Escuta

No painel do seu aplicativo no _Facebook Developers_, vá para "Configurações" "Básico" e adicione a URL do webhook.

No menu lateral, vá para "Produtos" > "Webhooks".

Clique em "Configurar Webhooks" e depois em "Assinar um Webhook".

Selecione "WhatsApp Business Account" e adicione a URL do seu endpoint de webhook e o token de verificação.

Defina os campos de assinatura para escutar os eventos desejados, como messages, messages\_status, etc.

Clique em "Verificar e Salvar" para ativar o webhook.
{% endstep %}
{% endstepper %}
