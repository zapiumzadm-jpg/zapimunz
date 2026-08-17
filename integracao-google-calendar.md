# Integração Google Calendar

### Vídeo Tutorial

### Etapa 1: Criação do Projeto no Google Cloud

Para começar, precisamos criar um projeto no Google e ativar a API de calendário.

{% stepper %}
{% step %}
## Acesse o Google Cloud Console

Faça login com sua conta Google em [console.cloud.google.com](https://www.google.com/url?sa=E\&q=https%3A%2F%2Fconsole.cloud.google.com%2F).
{% endstep %}

{% step %}
## Crie um Novo Projeto

* No topo da página, clique no seletor de projetos e selecione **"Novo Projeto"**.
* Dê um nome ao projeto (ex: "Integração ZPRO Calendar") e clique em **Criar**.
{% endstep %}

{% step %}
## Ative a API

* No menu lateral, vá em **"APIs e Serviços" > "Biblioteca"**.
* Na barra de pesquisa, digite Google Calendar API.
* Selecione o resultado e clique no botão **"Ativar"**.
{% endstep %}
{% endstepper %}

***

### Etapa 2: Configurando a Tela de Permissão OAuth

Antes de gerar as chaves de acesso, é necessário configurar como o aplicativo aparecerá para o usuário.

{% stepper %}
{% step %}
## Acesse a tela de permissão OAuth

No menu lateral de "APIs e Serviços", clique em **"Tela de permissão OAuth"**.
{% endstep %}

{% step %}
## Selecione o tipo de usuário

Selecione o tipo de usuário como **"Externo"** e clique em **Criar**.
{% endstep %}

{% step %}
## Preencha as informações do App

* **Nome do App:** Ex: "Calendar ZPRO".
* **E-mail para suporte do usuário:** Selecione seu e-mail.
* **Dados de contato do desenvolvedor:** Insira seu e-mail novamente.
{% endstep %}

{% step %}
## Salve e continue

Clique em **Salvar e Continuar** nas próximas etapas (Escopos e Usuários de Teste) até finalizar.
{% endstep %}

{% step %}
## Publique o App

Na tela de resumo (Visão Geral), clique no botão para **"Publicar Aplicativo"** (ou tirar do modo de teste). Isso é importante para evitar limitações de expiração do token.
{% endstep %}
{% endstepper %}

***

### Etapa 3: Criando as Credenciais de Acesso

Agora vamos gerar o ID e o Segredo que conectam o Z-PRO ao Google.

{% stepper %}
{% step %}
## Acesse as credenciais

No menu lateral, clique em **"Credenciais"**.
{% endstep %}

{% step %}
## Crie as credenciais OAuth

Clique em **"Criar Credenciais"** e selecione **"ID do cliente OAuth"**.
{% endstep %}

{% step %}
## Configure a credencial

* **Tipo de aplicativo:** Selecione **"Aplicativo da Web"**.
* **Nome:** Ex: "Conexão ZPRO".
{% endstep %}

{% step %}
## Adicione a URI de redirecionamento autorizada

* Role até a seção "URIs de redirecionamento autorizados" e clique em **"Adicionar URI"**.
* Você deve inserir a URL do seu sistema Z-PRO seguida do caminho de callback.

{% hint style="warning" %}
**ATENÇÃO À URL DE REDIRECIONAMENTO**

A URL deve seguir estritamente o formato abaixo, substituindo pelo domínio do seu sistema:

https://seu-subdominio-zpro.com.br/google-callback.html

Exemplo: Se você acessa seu painel em https://app.minhaempresa.com, a URI será https://app.minhaempresa.com/google-callback.html
{% endhint %}
{% endstep %}

{% step %}
## Copie as credenciais

Clique em **Criar**.

Uma janela abrirá com o **"ID do cliente"** e a **"Chave secreta do cliente"**. Copie essas informações ou mantenha a janela aberta.
{% endstep %}
{% endstepper %}

***

### Etapa 4: Conectando no Z-PRO

Com as credenciais em mãos, vamos finalizar a configuração dentro do Z-PRO.

{% stepper %}
{% step %}
## Acesse as integrações

Acesse o painel do Z-PRO e vá em **Configurações > Integrações**.
{% endstep %}

{% step %}
## Adicione o Google Calendar

Localize a opção **Google Calendar** e clique em **Adicionar**.
{% endstep %}

{% step %}
## Preencha os campos

* **Nome da Sessão:** Dê um nome para identificar (ex: Minha Agenda).
* **ID do Cliente:** Cole o código gerado na Etapa 3.
* **Secret (Segredo):** Cole o código gerado na Etapa 3.
{% endstep %}

{% step %}
## Obtenha o token

Clique em **"Obter Token"** ou **"Salvar"**.

![](<.gitbook/assets/image (45)>)
{% endstep %}
{% endstepper %}

#### Autorizando o Acesso

Ao salvar, o sistema abrirá uma janela pop-up do Google para você fazer login:

{% stepper %}
{% step %}
## Selecione a conta Google

Selecione a conta Google que deseja integrar.
{% endstep %}

{% step %}
## Prossiga pela tela de aviso do Google

Como seu app não foi verificado pela Google (processo normal para apps internos), aparecerá um aviso de segurança.

* Clique em **"Avançado"**.
* Clique em **"Acessar \[Nome do seu App] (não seguro)"**.
{% endstep %}

{% step %}
## Conceda as permissões

Marque as caixas de permissão para que o Z-PRO possa ver, editar e criar eventos na sua agenda.
{% endstep %}

{% step %}
## Continue

Clique em **Continuar**.

Se tudo der certo, o sistema retornará a mensagem de "Conexão Estabelecida".
{% endstep %}
{% endstepper %}

***

### Etapa 5: Utilizando a Integração

Após conectado, você pode utilizar o calendário diretamente no seu funil de vendas.

#### 1. Criando Eventos no Kanban

Dentro do menu **Kanban (CRM)**:

{% stepper %}
{% step %}
## Abra ou crie uma Oportunidade
{% endstep %}

{% step %}
## Localize a opção de agendamento

Na criação da oportunidade, localize a opção de **Agendamento**.
{% endstep %}

{% step %}
## Selecione a conexão

Selecione a **Conexão** (a conta do Google que você acabou de integrar).
{% endstep %}

{% step %}
## Defina os detalhes do evento

Defina a data, hora e detalhes do evento.
{% endstep %}

{% step %}
## Salve o evento

Ao salvar, o evento será criado automaticamente na sua Google Agenda.

![](<.gitbook/assets/image (46)>)
{% endstep %}
{% endstepper %}

#### 2. Visualizando a Agenda

No menu lateral do Z-PRO, acesse a aba **Calendário**.

* Selecione a conexão desejada.
* Clique em **Buscar** para visualizar todos os seus compromissos sincronizados.
* Você também pode criar novos eventos clicando diretamente nas datas deste calendário.

![](<.gitbook/assets/image (47)>)

#### 3. Automatizando no Chatbot

Você pode criar agendamentos automáticos durante uma conversa do bot com seu cliente.

{% stepper %}
{% step %}
## Edite o fluxo do chatbot

Acesse o menu **Chatbot** e edite o fluxo desejado.
{% endstep %}

{% step %}
## Adicione o elemento de calendário

Na barra de ferramentas, clique no ícone de **Calendário** (Google Agenda) para adicionar o elemento ao fluxo.

![](<.gitbook/assets/image (48)>)
{% endstep %}

{% step %}
## Configure o elemento

* **Configuração:** Selecione a conta do Google Calendar que você integrou anteriormente.
* **Tipo de Data:** Defina quando o evento será marcado (ex: "Hoje", "Amanhã" ou uma data específica).
* **Título do Evento:** Digite o nome que aparecerá na agenda (Ex: Reunião com Cliente).
* **Descrição:** Detalhes adicionais sobre o agendamento.
* **Local:** Onde ocorrerá o evento
{% endstep %}
{% endstepper %}
