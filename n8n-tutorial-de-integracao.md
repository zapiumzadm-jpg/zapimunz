# N8N - Tutorial de integração

O N8N é uma ferramenta de automação de fluxos de trabalho (workflows). Ao integrá-lo ao Z-PRO, você pode centralizar processos e conectar a plataforma a múltiplos sistemas externos, como CRMs, planilhas, agendas e agentes de Inteligência Artificial.

Abaixo está o passo a passo da integração nativa, que é a forma mais simples e recomendada de conectar as duas ferramentas.

{% stepper %}
{% step %}
## Habilitar o N8N no Z-PRO

O primeiro passo é ativar o módulo do N8N dentro do painel administrativo.

1. Acesse o **Painel Admin**.
2. Vá em **Configurações Gerais** > aba **Bots e IA**.
3. Localize a seção do N8N e ative a opção **Ativar integração com N8N**.

O campo para inserir a URL no seu canal (descrito no Passo 3) **só aparecerá** se esta chave de integração estiver ativada nas Configurações Gerais.

![](<.gitbook/assets/image (278)>)

![](<.gitbook/assets/image (279)>)
{% endstep %}

{% step %}
## Criar o fluxo e obter a URL no N8N

Para que o Z-PRO consiga enviar os dados para o N8N, você precisa criar um fluxo para receber o Webhook.

### Acessando o n8n

1. Acesse o n8n no navegador em http://localhost:5678 ou no endereço configurado na sua instalação.
2. Faça login com o usuário e senha configurados (se aplicável).

### Criando um Workflow no n8n

1. No painel do n8n, clique em "New" para criar um novo workflow.
2. No painel de nós (nodes), procure por "Webhook" e arraste o nó "Webhook" para o espaço de trabalho.

### Configurando o Nó Webhook

1. Selecione o nó "Webhook" que você adicionou ao espaço de trabalho.
2. Configure as seguintes opções:
   * Method: POST
   * Path: /meu-webhook
3. O nó "Webhook" deve aparecer semelhante a este:
   * Method: POST
   * Path: /meu-webhook

### Adicionando um Nó de Resposta

1. No painel de nós (nodes), procure por "Set" e arraste o nó "Set" para o espaço de trabalho.
2. Conecte a saída do nó "Webhook" à entrada do nó "Set".
3. Configure o nó "Set" para definir uma resposta simples:
   * Clique em "Add Field".
   * Selecione "String".
   * No campo "Name", digite message.
   * No campo "Value", digite Webhook received!.

![](<.gitbook/assets/image (280)>)

### Salvando e Executando o Workflow

1. Clique em "Save" para salvar o workflow.
2. Com o nó "Webhook" selecionado, clique em "Execute Node" para iniciar a escuta do webhook.
3. Você verá a URL do webhook gerada, algo como http://localhost:5678/webhook-test/meu-webhook.
4. Copie essa URL.
{% endstep %}

{% step %}
## Adicionar a URL no Canal do Z-PRO

Com a URL do N8N copiada e a opção ativada no admin, você fará a integração diretamente no canal.

1. No Z-PRO, vá em **Canais** e edite a conexão desejada.

![](<.gitbook/assets/image (281)>)

2. Role a janela de configurações até localizar a área **Configurações do N8N**.
3. No campo **URL do N8N**, cole o endereço do Webhook que você gerou no passo anterior.
4. Clique em Salvar.

![](<.gitbook/assets/image (282)>)
{% endstep %}
{% endstepper %}

## Como acionar o N8N durante a operação?

O Z-PRO permite que o N8N atue nos seus atendimentos de diferentes formas:

* **Ativação Global:** Você pode marcar a opção _"Ativar integração com N8N para todos os atendimentos por Padrão"_ nas Configurações Gerais. Assim, o N8N escutará e interagirará com todos os novos tickets.

![](<.gitbook/assets/image (283)>)

* **Pelo Chatbot (Flowbuilder):** É possível direcionar o contato para o N8N em uma etapa específica da sua automação interna, adicionando a interação **"Nó N8N"** ou **"Adicionar Webhook"** no construtor de fluxo. _(Lembre-se: integrações externas devem ser a última ação do bloco)_

![](<.gitbook/assets/image (284)>)

* **Manualmente no Atendimento:** Na tela de chat, o atendente pode ativar ou desativar a chave do N8N individualmente para aquele contato usando o menu lateral direito em "Detalhes do contato" aba "Integr."

![](<.gitbook/assets/image (285)>)

* **Desligamento Automático:** Para evitar que o fluxo automatizado atrapalhe o operador, você pode habilitar a opção _"Habilitar desligamento automático das integrações externas"_. Com isso, o N8N é desligado no momento em que um atendente humano assume a conversa. Configuração realizada dentro do canal:

![](<.gitbook/assets/image (286)>)

## Escopo do Suporte Técnico

A Z-PRO fornece os pontos de conexão para a integração com o N8N.

{% hint style="info" %}
**Não faz parte do nosso escopo de suporte:**

* A criação, lógica, depuração (debug) ou otimização de fluxos dentro do N8N.
* A configuração, manutenção e estabilidade do servidor ou conta onde o N8N do cliente está hospedado.
{% endhint %}

#### Exemplo de fluxo n8n para agendamento

#### Exemplo de fluxo no N8N + API Z-PRO + WABA
