# Integrando APIs Externas (Evolution, Wuzapi, Z-API, Uazapi)

{% hint style="warning" %}
A instalação, manutenção e o funcionamento de todas as APIs e ferramentas de terceiros (sejam de código aberto ou serviços pagos) são de **inteira responsabilidade do assinante**.

Nosso suporte **não presta assistência** para a configuração ou falhas de softwares externos. O Z-PRO **não oferece nenhuma garantia** sobre a estabilidade, segurança ou funcionamento de qualquer ferramenta de terceiro.
{% endhint %}

Esta documentação fornece o guia técnico para integrar e configurar APIs de conexão não oficiais externas com a sua plataforma Z-PRO.

O foco é mostrar o passo a passo para a integração, caso queira aprender **como instalar as APIs**, clique nos links:

* [Evoluiton API](/broken/pages/1c7d1817976781063acf18d33bd3fa4593d027e0)
* [Wuzapi (Meow)](/broken/pages/aa0011cb13796653bc229549cb13c095a81827a4)
* [Z-API](https://www.z-api.io/)
* [Uazapi](https://uazapi.dev/)

## Tutorial em Vídeo para integração:

## Passo a passo:

### Pré-requisito: Habilitando as Integrações no Painel Admin

Por padrão, as opções de conexão com APIs externas não são visíveis por padrão. É necessário habilitar no painel do Administrador.

{% stepper %}
{% step %}
#### Acesse o painel Admin
{% endstep %}

{% step %}
#### Navegue até o menu **Configurações > Integrações**

![](.gitbook/assets/image)
{% endstep %}

{% step %}
#### Preencha as informações

Preencha as informações (URL e Chave Global/Token) para cada API que deseja disponibilizar.

![](<.gitbook/assets/image (1)>)

Somente após esta configuração, a opção de canal correspondente aparecerá no painel dos canais.
{% endstep %}
{% endstepper %}

## Integração com Evolution API

A Evolution API é uma solução auto-hospedada (self-hosted) e gratuita, baseada na tecnologia Baileys.

Tutorial de como instalar a Evolution API: https://www.youtube.com/watch?v=ibXm0HHbhhs

{% stepper %}
{% step %}
### Configuração no Painel Admin

1. Navegue até **Configurações > Integrações > Evolution API**.
2. Preencha os seguintes campos:
   * **URL da API:** A URL base da sua instalação da Evolution API.
   * **Global API Key:** A chave de autenticação (API\_KEY) definida durante a instalação da sua Evolution.

{% hint style="warning" %}
Não inclua a barra (/) no final da URL da API. Uma URL incorreta (ex: .../ em vez de ...) causará falha na conexão.
{% endhint %}
{% endstep %}

{% step %}
### Criando o Canal

1. Acesse o painel **Admin** do tenant desejado.
2. Navegue até **Canais > Adicionar Canal**. A opção **"Evolution API"** estará visível.
3. Dê um nome à conexão e salve. O Z-PRO irá criar a instância e configurar o webhook automaticamente na sua Evolution API.
{% endstep %}
{% endstepper %}

**Observações Importantes:**

* **Conectando uma Instância Existente:** Se você já possui uma instância criada na Evolution, basta criar um novo canal no Z-PRO com o **mesmo nome exato** da instância. O sistema irá sincronizar e configurar o webhook.
* **Nomenclatura:** Não utilize caracteres especiais (como \_) no nome da instância, pois isso pode causar falhas na sincronização.
* **Nome da Instância:** Uma vez criado, o nome da instância não pode ser alterado.

## Integração com Wuzapi (Meow)

Wuzapi (também conhecida como Meow) é outra solução auto-hospedada (self-hosted) e gratuita.

Tutorial de como instalar a **Wuzapi** (Meow): https://www.youtube.com/watch?v=s7G1ZuQLw0Y\&t=2s

### Pré-requisito na Instalação do Wuzapi

* No arquivo de configuração (.env) da sua instalação do Wuzapi, é **obrigatório** preencher a variável API\_URL com a URL pública onde sua instância do Wuzapi está acessível.

{% stepper %}
{% step %}
### Configuração no Painel Admin

1. Navegue até **Configurações > Integrações > Wuzapi**.
2. Preencha os seguintes campos:
   * **URL da API:** A URL base da sua instalação do Wuzapi.
   * **Chave Global:** O token de administrador definido na variável APP\_ADMIN\_TOKEN do arquivo .env do seu Wuzapi.
{% endstep %}

{% step %}
### Criando o Canal

1. Acesse o painel **Admin** e navegue até **Canais > Adicionar Canal**. A opção **"Wuzapi"** estará visível.
2. Dê um nome à conexão e salve. A instância será criada no seu Wuzapi e o webhook será configurado automaticamente. O painel do Z-PRO permitirá gerar tanto o QR Code quanto o Paring Code.
{% endstep %}
{% endstepper %}

## Integração com Z-API

A Z-API é uma solução não oficial **paga e gerenciada** por uma empresa externa. https://www.z-api.io/

### Pré-requisito na Plataforma Z-API

* Diferente das outras APIs, a **instância precisa ser criada primeiro** no painel de controle da Z-API. O Z-PRO não pode criar instâncias na Z-API, apenas conectar-se a existentes.

{% stepper %}
{% step %}
### Configuração no Painel Admin

1. Navegue até **Configurações > Integrações > Z-API**.
2. Preencha os seguintes campos:
   * **URL da API:** A URL padrão do serviço (https://api.z-api.io).
   * **Chave Global:** O seu "Token de Segurança" gerado nas configurações da sua conta na Z-API.
{% endstep %}

{% step %}
### Criando o Canal

1. Acesse o painel **Admin** e navegue até **Canais > Adicionar Canal**. A opção **"Z-API"** estará visível.
2. Preencha os campos com as credenciais da instância que você criou na plataforma Z-API:
   * **ID da Instância**
   * **Token da Instância**
3. Salve. A partir deste momento, você poderá gerar o QR Code e gerenciar a conexão diretamente pelo painel do Z-PRO.
{% endstep %}
{% endstepper %}

## Integração com Uazapi

A Uazapi também é uma solução não oficial **paga e gerenciada**. https://uazapi.dev/

{% stepper %}
{% step %}
### Configuração no Painel Admin

1. Navegue até **Configurações > Integrações > Uazapi**.
2. Preencha os seguintes campos:
   * **URL da API:** A URL do servidor da sua conta Uazapi.
   * **Chave Global:** O "Admin Token" fornecido no painel da sua conta Uazapi.
{% endstep %}

{% step %}
### Criando o Canal

A integração com a Uazapi oferece duas possibilidades:

#### A) Criar uma Nova Instância

1. No painel **Admin**, vá em **Canais > Adicionar Canal** e selecione **"Uazapi"**.
2. Dê um nome para a nova instância (ex: "Cliente A").
3. Deixe os campos **ID da Instância** e **Token** em branco.
4. Salve. O Z-PRO irá criar a nova instância na sua conta Uazapi e preencherá as credenciais automaticamente.

#### B) Conectar a uma Instância Existente

1. Siga os mesmos passos acima, mas desta vez preencha os campos **ID da Instância** e **Token** com as informações da instância já existente na sua conta Uazapi.
{% endstep %}
{% endstepper %}
