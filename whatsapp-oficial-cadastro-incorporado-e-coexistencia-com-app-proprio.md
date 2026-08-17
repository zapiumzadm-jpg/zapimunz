# Whatsapp Oficial- Cadastro Incorporado e Coexistência com APP próprio

Como conectar o WhatsApp Business pela API Oficial usando um App Próprio no Facebook Developers com Embedded Signup e coexistência.

#### Tutorial de como aprovar seu APP Próprio na meta

[Como aprovar seu App da Meta](como-aprovar-seu-app-da-meta.md)

#### Parte 1: Configurações no Facebook Developers

Antes de cadastrar no ZPRO, é necessário ajustar as configurações do seu aplicativo na Meta e gerar os dados necessários.

{% stepper %}
{% step %}
## Domínios do Aplicativo

Acesse as **Configurações Básicas** do seu App.

Adicione os domínios da sua instalação: **Subdomínio do Front**, **Subdomínio do Back** e o **Domínio do Site**.

Caso necessário, adicione também no campo "URL do Site" na parte inferior.
{% endstep %}

{% step %}
## Gerar Token de Sistema (Business Manager)

No seu Business Manager, vá em **Usuários do Sistema**.

Adicione o seu Aplicativo aos ativos.

Gere um novo Token selecionando o app e marcando as seguintes permissões obrigatórias:

* business\_management
* whatsapp\_business\_messaging
* whatsapp\_business\_management

**Copie o Token** gerado (ele será usado no Superadmin).
{% endstep %}

{% step %}
## Configuração do Cadastro Incorporado (Config ID)

No painel do App, vá em **WhatsApp** > **Configuração**.

Em "Configuração de Login", clique em **Criar Configuração**.

Selecione os produtos: **Cloud API** e **API de mensagens de marketing**.

Em permissões, selecione todas (Set) e garanta que as 3 permissões do passo anterior estejam marcadas, mais a permissão:

* whatsapp\_business\_management\_events

Salve e **copie o número da "ID da configuração"** (Config ID).
{% endstep %}
{% endstepper %}

***

#### Parte 2: Configuração no Superadmin

Com os dados em mãos, vamos configurar o aplicativo dentro do sistema.

{% stepper %}
{% step %}
## Acesse o painel

Acesse o painel **Superadmin** > **App Waba**.
{% endstep %}

{% step %}
## Adicione o aplicativo

Clique em **Adicionar** e preencha os campos:

* **App ID:** Encontrado no cabeçalho do Facebook Developers.
* **Versão da API:** Utilize a versão atual (ex: v24.0).
* **Token:** Cole o Token de Sistema gerado na Parte 1.
* **Config ID:** Cole o ID da configuração gerado na Parte 1.
* **App Secret:** Encontrado nas configurações básicas do App (clique em "Mostrar").
{% endstep %}

{% step %}
## Copie a URL de Redirecionamento

**Importante:** Copie a **URL de Redirecionamento** (Redirect URI) que o sistema exibe nesta tela.
{% endstep %}

{% step %}
## Configure a URL no Facebook Developers

Volte ao Facebook Developers > **Facebook Login** > **Configurações** e cole essa URL no campo "URIs de redirecionamento do OAuth válidos".
{% endstep %}

{% step %}
## Salve o cadastro

Salve o cadastro no Superadmin.
{% endstep %}
{% endstepper %}

***

#### Parte 3: Utilizando a Integração (Tenant)

Agora que o app está configurado, o cliente final pode conectar as contas.

{% stepper %}
{% step %}
## Acesse as integrações

No painel do cliente, vá em **Integrações** > **Meta**.
{% endstep %}

{% step %}
## Inicie o cadastro

Clique no botão **Cadastro Incorporado**.
{% endstep %}

{% step %}
## Faça login no Facebook

Uma janela do Facebook se abrirá. Siga o fluxo de login ("Continuar como...").
{% endstep %}
{% endstepper %}

### Cenário A: Criar/Adicionar Novo Número

{% stepper %}
{% step %}
## Crie ou selecione uma conta

Siga o passo a passo para criar uma nova conta de WhatsApp Business ou selecionar uma existente.
{% endstep %}

{% step %}
## Verifique a integração

Após concluir, o número aparecerá na lista de integrações.
{% endstep %}

{% step %}
## Registre o telefone

**Atenção:** Se for um número novo, ele aparecerá como "Não Registrado". Clique em **Registrar Telefone**, insira um PIN de 6 dígitos e conclua a ativação para poder enviar mensagens.
{% endstep %}
{% endstepper %}

### Cenário B: Modo Coexistência (Requer App Aprovado)

{% stepper %}
{% step %}
## Selecione um número existente

No fluxo do pop-up, selecione a opção de usar um número existente.
{% endstep %}

{% step %}
## Verifique a elegibilidade

O sistema identificará se o número é elegível para coexistência (deve ser uma conta Business).
{% endstep %}

{% step %}
## Conecte o WhatsApp Business App

Se já estiver conectado no WhatsApp Business App, o fluxo pulará a verificação de SMS e conectará automaticamente.
{% endstep %}

{% step %}
## Finalize a conexão

Ao finalizar, o canal será criado e você poderá ver o status "Conectado".

O número funcionará tanto no painel (API) quanto no celular (App Business) simultaneamente.
{% endstep %}
{% endstepper %}
