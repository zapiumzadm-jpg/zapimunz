# Como configurar a integração de Planos com o Stripe

Esse guia mostra como gerar a chave API + configuração de webhook para que o Stripe atue como gateway de pagamento do sistema integrado de planos e pagamentos self-service do Z-PRO

**Existem duas formas de integrar o Stripe ao Z-PRO:**

* **Integração nativa** (este artigo): você conecta as chaves do Stripe no painel superadmin e o sistema de planos do Z-PRO cuida do fluxo de pagamento.
* **Integração via API**: você constrói o fluxo por fora (sua própria página de pagamento + sistema de orquestração dos webhooks/api, como o n8n por exemplo), sem conectar nenhuma chave stripe no superadmin. Nesse caso, quando houver eventos pagamento aprovado, pagamento atrasado, entre outros, basta chamar as rotas disponíveis no [Tenant API do Superadmin](tenant-api.md#post-tenantapistoretenant), como `/tenantApiStoreTenant` por exemplo.

Para que o Z-PRO passe a se comunicar com a sua conta Stripe, é necessário gerar a Chave API no Stripe e configurar o webhook de pagamento para fazer a integração.

Veja abaixo como fazer:

{% stepper %}
{% step %}
## Crie sua conta no Stripe

Crie a sua conta no Stripe e acesse o painel em [dashboard.stripe.com](https://dashboard.stripe.com/)
{% endstep %}

{% step %}
## Acesse as chaves da API

No painel do Stripe, vá até o menu **Desenvolvedores > Chaves da API**.
{% endstep %}

{% step %}
## Crie uma chave secreta

Clique em **+ Criar chave secreta**.

![](<.gitbook/assets/image (309)>)
{% endstep %}

{% step %}
## Escolha como usará a chave

Em “Como você usará esta chave”, escolha a opção **Alimentando uma integração que você criou**.
{% endstep %}

{% step %}
## Copie o token secreto

**Copie o token secreto** gerado e salve no seu computador — _ele deverá ser adicionado no painel do Z-PRO_.
{% endstep %}

{% step %}
## Adicione o token no Z-PRO

No painel do Z-PRO, acesse o menu **superadmin > Planos > Configuração Global de Gateway > Stripe** e cole o token secreto copiado.
{% endstep %}

{% step %}
## Copie a URL do webhook

Nessa mesma aba, role a página para baixo até os **webhooks de pagamento** e **copie a URL do webhook do Stripe** — _ela virá no formato:_ `[seu_url_de_backend]/stripe/webhook`

![](<.gitbook/assets/image (310)>)
{% endstep %}

{% step %}
## Crie um webhook no Stripe

Volte ao painel do Stripe e vá até o menu **Desenvolvedores > Webhooks**, na opção **Crie um webhook**.

![](<.gitbook/assets/image (311)>)
{% endstep %}

{% step %}
## Selecione os eventos

Marque os seguintes eventos:

* `invoice.paid`
* `invoice.payment_failed`
* `invoice.finalized`
* `invoice.marked_uncollectible`
* `customer.subscription.updated`
* `customer.subscription.deleted`

![](<.gitbook/assets/image (312)>)
{% endstep %}

{% step %}
## Configure a URL do webhook

Clique em continuar, escolha a opção "webhook", adicione a **URL copiada no painel do Z-PRO** (`https://SEU_BACKEND/stripe/webhook`) e clique em **Criar**.

![](<.gitbook/assets/image (313)>)
{% endstep %}

{% step %}
## Copie o Signing secret

**Copie o Signing secret** (`whsec_…`) gerado pelo Stripe.
{% endstep %}

{% step %}
## Adicione o webhook secret no Z-PRO

Volte ao painel do Z-PRO, em **Planos**, e cole no campo **Stripe Webhook Secret** (logo abaixo da URL do webhook copiada) e **salve**.

![](<.gitbook/assets/image (314)>)
{% endstep %}
{% endstepper %}

Pronto! O Stripe já está integrado ao Z-PRO. Agora será necessário criar os seus planos de assinatura e vinculá-los a uma página de pagamento, para que o cliente selecione o plano, adicione os dados e seja redirecionado para o fluxo de pagamento do Stripe.
