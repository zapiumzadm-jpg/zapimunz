# Projeto no Dialogflow

Como criar um projeto no Dialogflow, obter o ID do projeto, definir a linguagem e baixar o JSON de autenticação

{% stepper %}
{% step %}
## Criação do Projeto no Google Cloud

1. Acesse o _Google Cloud Console._
2. Faça login com sua conta do Google.
3. Clique no ícone de seleção de projeto no topo da página e depois clique em "Novo Projeto".
4. Dê um nome ao seu projeto e clique em "Criar".
{% endstep %}

{% step %}
## Ativando a API Dialogflow

1. No Google Cloud Console, certifique-se de que você está no projeto criado.
2. No menu lateral, vá para "API e Serviços" > "Biblioteca".
3. Pesquise por "Dialogflow API" e clique nela.
4. Clique no botão "Ativar".
{% endstep %}

{% step %}
## Criando um Agente no Dialogflow

1. Acesse o Dialogflow Console.
2. Clique em "Criar Agente".
3. Preencha os detalhes do agente:
   * Nome do Agente
   * Projeto do Google Cloud (selecione o projeto criado anteriormente)
   * Idioma Padrão (por exemplo, "Português (Brasil)")
   * Fuso Horário
4. Clique em "Criar".
{% endstep %}

{% step %}
## Obtendo o ID do Projeto

1. No Google Cloud Console, vá para o menu "IAM e Administração" > "Configurações".
2. O ID do Projeto estará listado na seção "Informações do Projeto". Copie este ID.
{% endstep %}

{% step %}
## Criando Credenciais de API

1. No Google Cloud Console, vá para "API e Serviços" > "Credenciais".
2. Clique em "Criar Credenciais" e selecione "Chave de conta de serviço".
3. Na janela que aparece, selecione "Nova conta de serviço".
4. Dê um nome à sua conta de serviço e, opcionalmente, atribua um papel, como "Administrador de Projeto".
5. Clique em "Criar" e depois em "Concluir".
6. Um arquivo JSON será baixado automaticamente para o seu computador. Esse é o seu arquivo de autenticação.
{% endstep %}
{% endstepper %}
