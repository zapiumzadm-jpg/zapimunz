# Facebook Login incorporado (waba/insta/messenger)

## Login do Facebook Incorporado (WABA)

A funcionalidade de **Login do Facebook** permite que seus clientes conectem contas de WhatsApp Business API (WABA) ao Z-PRO de forma simplificada.

Ao configurar seu aplicativo da Meta no Superadmin, o cliente final não precisará gerar tokens manuais. Ele apenas clicará em um botão "Logar com Facebook", aceitará as permissões e selecionará os números disponíveis para criar o canal.

**Vídeo Tutorial:**

## Parte 1: Configuração na Meta (Facebook Developers)

Para que o login funcione, você precisa configurar um aplicativo no painel de desenvolvedores do Facebook.

{% stepper %}
{% step %}
### Criar e Configurar o App

Acesse [developers.facebook.com](https://developers.facebook.com/) e crie um aplicativo do tipo **Empresa (Business)**.

No painel do app, vá em **Configurações Básicas** e copie o **ID do Aplicativo** e a **Chave Secreta (App Secret)**. Você precisará deles depois.

Adicione o domínio do seu Z-PRO (onde o front-end roda) no campo **Domínios do Aplicativo**.
{% endstep %}

{% step %}
### Adicionar o Produto "Login do Facebook"

No menu lateral ou em "Adicionar Produto", selecione **Login do Facebook**.

Vá em **Configurações** (dentro de Login do Facebook).

Ative a opção **Login com o SDK do JavaScript**.

Em **Domínios permitidos para o SDK do JavaScript**, insira o domínio do seu painel (ex: `https://app.seusistema.com.br`).

**IMPORTANTE:** No campo **URIs de redirecionamento do OAuth**, adicione o caminho do arquivo de embed: `https://app.seusistema.com.br/facebook_embed_signup.html` _(Substitua_ `*app.seusistema.com.br*`\* pelo seu domínio real).\*
{% endstep %}

{% step %}
### Configurar Permissões e Casos de Uso

Dependendo da versão do painel da Meta, vá em **Revisão do App > Permissões e Recursos** ou **Casos de Uso**. Certifique-se de adicionar e conceder acesso avançado (ou standard para testes) às seguintes permissões:

* `email`
* `public_profile`
* `whatsapp_business_management`
* `business_management`
{% endstep %}

{% step %}
### Configuração do Cadastro Incorporado (Embedded Signup)

Adicione o produto **WhatsApp** ao seu app.

Vá em **Configuração > Cadastro Incorporado**.

Crie uma nova configuração (Config ID).

Selecione as permissões citadas acima e marque a opção **"Token nunca expira"**.

Ao salvar, ele gerará um código de **Config ID**. Copie este número.
{% endstep %}

{% step %}
### Gerar Token do Sistema (Business Manager)

Acesse o **Gerenciador de Negócios** (Business Manager) vinculado ao app.

Vá em **Usuários > Usuários do Sistema**.

Adicione um usuário (se não houver) e clique em **Gerar Novo Token**.

Selecione o Aplicativo que você criou.

Marque as permissões (`whatsapp_business_management`, `business_management`) e gere o token.

Copie este token (ele é o Token Permanente do Sistema).
{% endstep %}
{% endstepper %}

## Parte 2: Configuração no Z-PRO (Superadmin)

Agora que você tem os dados da Meta, vamos configurar no seu sistema.

{% stepper %}
{% step %}
### Acesse o Superadmin

Acesse o painel **Superadmin** do Z-PRO.
{% endstep %}

{% step %}
### Localize Apps WABA

No menu lateral, localize a opção **Apps WABA** (ou Configurações do Facebook).
{% endstep %}

{% step %}
### Adicione a configuração

Clique em **Adicionar** e preencha os campos com os dados obtidos na Parte 1:

* **App ID:** (Copiado da Configuração Básica).
* **App Secret:** (Copiado da Configuração Básica).
* **Token:** (Gerado no Business Manager - Usuário do Sistema).
* **Config ID:** (Gerado no Cadastro Incorporado do WhatsApp).
* **Versão da API:** Utilize a versão atual (ex: `v21.0` ou a mais recente disponível no seu app Meta).
{% endstep %}

{% step %}
### Salve a configuração

Salve a configuração.
{% endstep %}
{% endstepper %}

## Parte 3: Como o Cliente Utiliza (Tenant)

Com tudo configurado, o processo para o seu cliente é extremamente simples:

{% stepper %}
{% step %}
### Acesse o painel da empresa

O cliente acessa o painel da empresa dele (Admin).
{% endstep %}

{% step %}
### Acesse as integrações

Vá em **Configurações > Integrações**.
{% endstep %}

{% step %}
### Faça login com Facebook

Na sessão do Facebook/Meta, ele verá o botão **"Login com Facebook"** (ou "Continuar com Facebook").
{% endstep %}

{% step %}
### Autorize na Meta

Ao clicar, abrirá um popup da Meta pedindo autorização.
{% endstep %}

{% step %}
### Selecione a conta

Após autorizar, o sistema listará as contas de WhatsApp Business vinculadas ao usuário.
{% endstep %}

{% step %}
### Selecione o número desejado

O cliente seleciona a conta e o número desejado.
{% endstep %}

{% step %}
### Canal WABA criado

O sistema cria o canal **WABA** automaticamente, pronto para uso.
{% endstep %}
{% endstepper %}

{% hint style="info" %}
**Nota sobre Permissões:** Se o cliente encontrar erros ao logar, verifique se o seu Aplicativo na Meta está no modo **"Ao Vivo" (Live)** e se o "Acesso à Empresa" foi concluído. Apps em modo de "Desenvolvimento" só funcionam para administradores do próprio app.
{% endhint %}
