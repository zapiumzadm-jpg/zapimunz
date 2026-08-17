# WooCommerce - Superadmin

Como integrar o WooCommerce ao Z-PRO

{% hint style="warning" %}
**Funcionalidade em beta:** este recurso foi lançado recentemente e ainda está em fase de testes. Alguns comportamentos podem apresentar instabilidade ou não funcionar como esperado em todos os cenários. Estamos coletando feedback e aplicando melhorias e correções ao longo das próximas versões. Se encontrar algum problema, entre em contato com o suporte.
{% endhint %}

Esta documentação detalha o processo completo para integrar uma loja **WooCommerce** (plugin de e-commerce do WordPress) à plataforma **Z-PRO**, permitindo que você gerencie pedidos, produtos e seja notificado em tempo real sobre as compras realizadas em sua loja.

O **WooCommerce** é o plugin de e-commerce mais popular do WordPress. Com essa integração, o Z-PRO se conecta à sua loja para sincronizar produtos, receber pedidos como tickets e permitir a gestão comercial diretamente do painel.

{% hint style="info" %}
**Configuração global vs. por tenant:** os apps cadastrados aqui ficam disponíveis para todos os tenants. A conexão e o gerenciamento do número WABA de cada tenant é feito individualmente pelo Administrador em Configurações → Integrações
{% endhint %}

**Pré-requisitos:**

* Uma loja WordPress com o plugin **WooCommerce** instalado e ativo.
* Acesso de **Super Admin** na sua instalação do Z-PRO.
* Acesso de **Administrador** no painel do WordPress.

**Páginas de referência das telas do admin:** [Apps — WooCommerce](/broken/pages/05922fd687d9ebb9920d7e87b9a4d936d11dc13b)

[Canal WooCommerce](/broken/pages/0acf642479e7e1b3a1b55bff7b39d5babace813e)

{% stepper %}
{% step %}
## Acessando o App WooCommerce no Painel Super Admin

A integração com o WooCommerce é configurada inicialmente pelo painel **Super Admin** do Z-PRO.

1. Faça login no Z-PRO com o usuário **Super Administrador** da sua instalação.
2. No menu lateral, localize a seção **Redes Sociais / Marketplace**.
3. Clique na opção **App WooCommerce**.
4. Clique no botão **Novo App** para criar uma nova integração.

Caso já existam integrações criadas, elas serão listadas nesta tela. Para criar uma nova, basta clicar em **Novo App**.
{% endstep %}

{% step %}
## Definindo o Escopo da Integração (Global ou Tenant)

Ao criar um novo app, o Z-PRO solicitará que você defina o escopo da integração:

* **Global:** A integração será aplicada para toda a instalação (todos os tenants).
* **Tenant (Empresa):** A integração será aplicada apenas para uma conta/empresa específica.

{% hint style="info" %}
**Recomendação:** Na maioria dos casos, escolha o escopo **Tenant**. Cada cliente normalmente possui seu próprio e-commerce, portanto, o uso global é raro e indicado apenas para cenários muito específicos.
{% endhint %}

Selecione a empresa (tenant) para a qual o e-commerce será integrado. Para quem revende o Z-PRO, esta será a conta do cliente final.
{% endstep %}

{% step %}
## Obtendo a URL da Loja e o Callback

Após selecionar o escopo, preencha os seguintes campos no formulário:

1. **URL da Loja:** Copie e cole o endereço completo da sua loja WooCommerce (ex.: `https://minhaloja.com.br`).
2. **Callback:** Este campo já vem **preenchido automaticamente** pelo Z-PRO. Não é necessário alterar.

{% hint style="warning" %}
**Importante:** Só é permitida **uma integração por loja**. Se você já possuir uma URL integrada, não será possível cadastrar a mesma novamente sem antes excluir a integração existente, sob pena de conflito.
{% endhint %}
{% endstep %}

{% step %}
## Gerando as Chaves de API no WooCommerce

Para conectar o Z-PRO à sua loja, é necessário gerar as chaves de API (**Consumer Key** e **Consumer Secret**) no painel do WordPress.

1. Acesse o **Dashboard** do seu WordPress como administrador.
2. No menu lateral, vá em **WooCommerce > Configurações**.
3. Clique na aba **Avançado**.
4. Dentro de "Avançado", clique em **REST API**.
5. Clique em **Adicionar uma nova chave**.
6. Preencha os campos:
   * **Descrição:** Informe uma identificação para a chave (ex.: `Zepro Integração WooCommerce`).
   * **Usuário:** Selecione o usuário administrador.
   * **Permissões:** Selecione **Leitura/Escrita**.
7. Clique em **Gerar chave API**.
8. O WordPress exibirá o **Consumer Key** e o **Consumer Secret**. **Copie e guarde ambos imediatamente**, pois o Consumer Secret só é mostrado uma única vez.

{% hint style="warning" %}
**Atenção às permissões!** A integração com o Z-PRO precisa de permissão de **Leitura e Escrita** para funcionar corretamente. Isso porque, além de receber dados, o Z-PRO também precisa **gerir produtos e pedidos** diretamente na loja. Se você selecionar apenas leitura, várias funcionalidades não funcionarão.
{% endhint %}

![woocommerce\_api\_consumer\_key\_secret](<.gitbook/assets/image (127)>)
{% endstep %}

{% step %}
## Inserindo as Chaves no Z-PRO

Volte para a tela de criação do app no Z-PRO e preencha:

1. **Consumer Key:** Cole o valor copiado do WooCommerce.
2. **Consumer Secret:** Cole o valor copiado do WooCommerce.
3. **Webhook Secret:** Deixe este campo **em branco**. Ele será preenchido automaticamente ao conectar via OAuth na próxima etapa.
4. **Canal Vinculado:** Campo **opcional**. Pode ser deixado em branco neste momento — o canal pode ser criado posteriormente.

![wocommerce\_integration\_zpro](<.gitbook/assets/image (128)>)

Clique em **Criar** para salvar a integração.
{% endstep %}

{% step %}
## Conectando via OAuth e Registrando os Webhooks

Após criar a integração, é necessário conectá-la via OAuth para que o Z-PRO registre automaticamente todos os webhooks necessários para receber os eventos da loja.

1. Localize a integração recém-criada na lista.
2. Clique nos **três pontinhos** (menu de ações) ao lado da integração.
3. Selecione a opção **Conectar via OAuth**.
4. Uma nova tela será aberta para configurar os webhooks dos eventos.

![oauth\_woocommerce\_zpro](<.gitbook/assets/image (129)>)

**Login no WordPress:** Caso você não esteja logado no WordPress no navegador, será solicitado que você faça login com seu usuário administrador antes de aprovar a conexão.

5. Clique em **Aprovar** para que o Z-PRO crie automaticamente todos os webhooks necessários.
6. O sistema exibirá a mensagem **"Registrando webhooks"** e, em seguida, **"Webhooks registrados"**, confirmando o sucesso da conexão.

### Verificando os webhooks criados

Caso queira conferir os webhooks que foram criados automaticamente pela integração OAuth, acesse:

* **WordPress > WooCommerce > Configurações > Avançado > Webhooks**

Você verá um webhook para cada evento do e-commerce (criação de pedidos, atualização de status, gestão de produtos etc.).

**Por que usar OAuth?** O método OAuth elimina a necessidade de criar manualmente cada webhook na loja, automatizando todo o processo e garantindo que a integração esteja completa e funcional.
{% endstep %}

{% step %}
## Acessando a Gestão Comercial do WooCommerce no Z-PRO

Com a integração ativa, acesse o painel administrativo do Z-PRO da conta (Tenant) integrada e vá em:

* **Gestão Comercial > WooCommerce**

Nesta tela você terá acesso a duas abas principais: **Pedidos** e **Produtos**.

### Aba "Pedidos"

A aba de pedidos lista todas as compras realizadas na sua loja após a integração ser ativada.

{% hint style="info" %}
**A integração não importa o histórico de pedidos anteriores.** A aba de pedidos começará vazia e será preenchida à medida que novos pedidos forem realizados na loja após a configuração da integração.
{% endhint %}

Cada pedido exibirá:

* Nome do **cliente**
* **Data** do pedido
* **Status** do pedido
* **Quantidade de itens**
* **Valor total**
* **Forma de pagamento**

![](<.gitbook/assets/image (130)>)

Você poderá:

* Ver mais detalhes do pedido
* **Alterar o status** (Em espera, Concluído, Cancelado, Reembolsado etc.)
* **Enviar mensagem ao comprador** escolhendo o canal de envio (Z-PRO, WhatsApp oficial, WhatsApp não oficial, E-mail etc.)

### Aba "Produtos"

A aba de produtos lista **todos** os produtos cadastrados na sua loja WooCommerce (não apenas os novos — todo o catálogo é exibido).

Você poderá:

* **Criar novos produtos** diretamente pelo Z-PRO
* **Editar** produtos existentes (preço, estoque, descrição, imagem etc.)
* **Gerenciar estoque** sem precisar acessar o painel do WordPress

![](<.gitbook/assets/image (131)>)

**Criando um novo produto pelo Z-PRO**

1. Clique em **Novo Produto**.
2. Preencha os campos:
   * **Nome do produto**
   * **Tipo** (Simples, Variável etc.)
   * **Status** (Publicado, Rascunho)
   * **Preço** e **Preço promocional**
   * **SKU**
   * **Quantidade em estoque**
   * **Imagem do produto**
3. Clique em **Salvar**. O produto será criado simultaneamente na loja WooCommerce.

{% hint style="warning" %}
**Atenção ao formato das imagens.** Caso a imagem enviada esteja em um formato não suportado, ela poderá não aparecer no produto. Utilize formatos padrão (JPG, PNG) com dimensões adequadas.
{% endhint %}
{% endstep %}

{% step %}
## Criando um Canal WooCommerce para Receber Notificações

Por padrão, a aba **Gestão Comercial > WooCommerce** não emite notificações em tempo real sobre os pedidos. Para ser **notificado a cada novo pedido**, você precisa criar um **Canal WooCommerce**.

### Como criar o canal

1. Acesse o menu **Canais** no painel administrativo do Z-PRO.
2. Clique em **Adicionar Canal**.
3. Selecione o tipo **WooCommerce**.
4. Informe a **URL da loja** (a mesma utilizada na integração).
5. Clique em **Criar Canal**.

![canal\_wocommerce\_zpro](<.gitbook/assets/image (132)>)

A integração será automaticamente vinculada, e todos os novos pedidos passarão a chegar como **tickets** no Z-PRO.

{% hint style="info" %}
**O canal WooCommerce é apenas de entrada.** Não é possível responder mensagens ou conversar com o cliente diretamente por este canal. Ele serve **exclusivamente para receber notificações de pedidos**.
{% endhint %}

Para conversar com o cliente, abra um ticket em outro canal de comunicação (WhatsApp, E-mail etc.) usando os dados de contato do pedido.
{% endstep %}

{% step %}
## Funcionamento dos Tickets de Pedidos

Após a criação do canal, cada novo pedido realizado na loja gerará automaticamente um **ticket** no Z-PRO, contendo:

* **Número do pedido**
* **Valor**
* **Produto(s) comprado(s)**
* **Dados do comprador** (nome, e-mail, endereço)
* **Status do pedido**
* **Canais disponíveis para resposta** (e-mail, telefone — se o cliente informou no checkout)

{% hint style="info" %}
**Quer receber o telefone do cliente?** Por padrão, o WooCommerce não exige telefone no checkout. Para que o telefone apareça nos canais de resposta do ticket, configure o campo como **obrigatório** no checkout do WordPress.
{% endhint %}

### Fluxo recomendado de atendimento

1. O cliente realiza uma compra na loja.
2. Um ticket é gerado automaticamente no Z-PRO via canal WooCommerce.
3. O atendente visualiza o pedido e os dados do cliente.
4. Caso seja necessário entrar em contato com o cliente, abre-se um novo ticket em um canal de conversa (WhatsApp, E-mail etc.).
5. Após resolver o pedido, o ticket pode ser **encerrado**.
{% endstep %}
{% endstepper %}

## Resumo das Funcionalidades

| Funcionalidade                        | Onde acessar                              |
| ------------------------------------- | ----------------------------------------- |
| Listar e gerenciar pedidos            | Gestão Comercial > WooCommerce > Pedidos  |
| Listar, criar e editar produtos       | Gestão Comercial > WooCommerce > Produtos |
| Alterar status do pedido              | Aba Pedidos (botão de ação no pedido)     |
| Enviar mensagem ao comprador          | Aba Pedidos (botão de mensagem)           |
| Receber notificações de novos pedidos | Canal WooCommerce (criado em Canais)      |
| Configurar integração                 | Super Admin > App WooCommerce             |

## Encerramento

Com a integração concluída, o Z-PRO passa a:

* **Receber** automaticamente todos os pedidos realizados na sua loja WooCommerce.
* **Notificar** sua equipe via tickets sempre que um novo pedido for criado.
* **Permitir a gestão** completa de pedidos e produtos diretamente pelo painel do Z-PRO, sem necessidade de acessar o WordPress.
* **Centralizar** o atendimento ao cliente, vinculando os pedidos aos seus canais de comunicação (WhatsApp, E-mail etc.).

Essa integração é ideal para empresas que desejam **unificar a operação de e-commerce e atendimento** em uma única plataforma, ganhando agilidade na resposta aos clientes e melhor controle dos pedidos.

## Possíveis Erros e Soluções

<details>

<summary>Erro: "URL já cadastrada / integração duplicada"</summary>

**Causa:** Já existe uma integração ativa com a mesma URL da loja.

**Solução:** Exclua a integração antiga antes de criar uma nova. Lembre-se que só é permitida **uma integração por loja**.

</details>

<details>

<summary>Webhooks não foram registrados</summary>

**Causa:** Falha de login no WordPress durante o processo de OAuth ou permissões insuficientes da chave API.

**Solução:**

1. Verifique se você está logado como **administrador** no WordPress.
2. Confirme que a chave API foi gerada com permissão de **Leitura/Escrita**.
3. Refaça o processo de **Conectar via OAuth**.

</details>

<details>

<summary>Produtos criados pelo Z-PRO não aparecem com imagem</summary>

**Causa:** Formato ou tamanho da imagem fora do padrão suportado pelo WooCommerce.

**Solução:** Utilize imagens em formato **JPG ou PNG** com dimensões padronizadas (ex.: 800x800px).

</details>

<details>

<summary>Cliente não aparece com telefone no ticket</summary>

**Causa:** O campo telefone não está marcado como obrigatório no checkout do WooCommerce.

**Solução:** Configure o campo telefone como **obrigatório** nas configurações do checkout do WordPress.

</details>
