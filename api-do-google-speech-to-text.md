# API do Google Speech-to-Text

Como usar a API do Google Speech-to-Text e baixar o JSON de autenticação

## Passo 1: Criação do Projeto no Google Cloud

{% stepper %}
{% step %}
### Acesse o Google Cloud Console

Faça login com sua conta do Google.
{% endstep %}

{% step %}
### Crie um novo projeto

Clique no ícone de seleção de projeto no topo da página e depois clique em "Novo Projeto".
{% endstep %}

{% step %}
### Nomeie e crie o projeto

Dê um nome ao seu projeto e clique em "Criar".
{% endstep %}
{% endstepper %}

## Passo 2: Ativando a API Speech-to-Text

{% stepper %}
{% step %}
### Selecione o projeto criado

No Google Cloud Console, certifique-se de que você está no projeto criado.
{% endstep %}

{% step %}
### Acesse a biblioteca de APIs

No menu lateral, vá para "API e Serviços" > "Biblioteca".
{% endstep %}

{% step %}
### Localize a API

Pesquise por "Cloud Speech-to-Text API" e clique nela.
{% endstep %}

{% step %}
### Ative a API

Clique no botão "Ativar".
{% endstep %}
{% endstepper %}

## Passo 3: Criando Credenciais de API

{% stepper %}
{% step %}
### Acesse as credenciais

No menu lateral, vá para "API e Serviços" > "Credenciais".
{% endstep %}

{% step %}
### Crie uma chave de conta de serviço

Clique em "Criar Credenciais" e selecione "Chave de conta de serviço".
{% endstep %}

{% step %}
### Crie uma nova conta de serviço

Na janela que aparece, selecione "Nova conta de serviço".
{% endstep %}

{% step %}
### Configure a conta de serviço

Dê um nome à sua conta de serviço e, opcionalmente, atribua um papel, como "Administrador de Projeto".
{% endstep %}

{% step %}
### Conclua a criação

Clique em "Criar" e depois em "Concluir".
{% endstep %}

{% step %}
### Acesse as chaves

Após a conclusão da etapa anterior, acesse a seção "Chaves".
{% endstep %}

{% step %}
### Adicione uma nova chave

Clique em "Adicionar chave" e selecione a opção "Criar nova chave".
{% endstep %}

{% step %}
### Selecione o tipo de chave

No campo "Tipo de chave", certifique-se de que a opção "JSON" esteja selecionada.
{% endstep %}

{% step %}
### Crie e baixe o arquivo JSON

Clique em "Criar". Um arquivo no formato JSON será automaticamente baixado para o seu computador. Este arquivo contém suas credenciais de autenticação.
{% endstep %}

{% step %}
### Abra o arquivo JSON

Abra o arquivo JSON que foi baixado.
{% endstep %}

{% step %}
### Copie o conteúdo

Copie todo o conteúdo do arquivo JSON.
{% endstep %}

{% step %}
### Cole as credenciais no canal

Cole o conteúdo copiado no campo apropriado para "Habilitar transcrição de áudio" dentro das configurações do canal desejado.
{% endstep %}
{% endstepper %}
