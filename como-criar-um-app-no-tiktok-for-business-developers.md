# Como criar um App no TikTok for Business Developers

Esta documentação detalha o processo para criar uma conta de desenvolvedor e um **App** na plataforma **TikTok for Business Developers**. Esse App é o pré-requisito para integrar o **TikTok** ao Z-PRO, permitindo que sua equipe **visualize e responda comentários de conteúdo anunciado** (Ads / Spark Ads) diretamente no painel de atendimento.

**Pré-requisitos:**

* Uma conta comercial no TikTok (**TikTok Business Account**).
* Dados da empresa à mão: nome, e-mail comercial e telefone para o cadastro de desenvolvedor.
* Saber que a integração do Z-PRO acessa **apenas comentários de conteúdo anunciado** (Ads / Spark Ads) — isso impacta o que você vai descrever para a TikTok nas próximas etapas.

## Como funciona a integração

A integração de **Comentários de Redes Sociais** do Z-PRO usa a API do TikTok para:

* Listar as publicações de anúncios (Ads / Spark Ads) do anunciante.
* Buscar os comentários de **nível primário** feitos nessas publicações.
* Permitir que a equipe responda aos comentários diretamente do painel Z-PRO.

{% hint style="warning" %}
**Atenção ao escopo:** a TikTok aprova o App com base na descrição de uso que você fornece. Como o Z-PRO acessa **somente conteúdo anunciado** (não conteúdo orgânico) e **somente comentários de nível primário**, descreva exatamente esse escopo nos campos de revisão — não amplie o uso descrito.
{% endhint %}

{% stepper %}
{% step %}
## Criar conta no TikTok for Business Developers

Acesse o portal de registro:

* https://business-api.tiktok.com/portal/developer/register

Preencha a etapa **Business Information**: **First Name**, **Last Name**, **Communication Email** (com confirmação por código de verificação) e, opcionalmente, **Phone Number** (também com código de verificação).

Avance para a etapa **Additional Information** e conclua o cadastro.

![](<.gitbook/assets/image (121)>)
{% endstep %}

{% step %}
## Criar um novo App

Com o cadastro de desenvolvedor concluído, acesse **My Apps** no menu superior.

Se ainda não houver nenhum App, a TikTok exibirá o card **Marketing API App**.

Clique em **Create an App**.

![](<.gitbook/assets/image (122)>)
{% endstep %}

{% step %}
## Preencher os dados do App

Preencha o formulário **Create New App**:

| Campo                       | Como preencher                                                                                            |
| --------------------------- | --------------------------------------------------------------------------------------------------------- |
| **App name**                | Nome do seu App (ex.: o nome da sua empresa/marca).                                                       |
| **App description**         | **Em inglês**, descreva o uso real da integração (máx. **500 caracteres**). Ver sugestão de texto abaixo. |
| **Advertiser redirect URL** | Campo **fixo** — `https://oauth.techprovider.com.br/callback.html`.                                       |

{% hint style="warning" %}
**Importante:** o **Advertiser redirect URL** deve ser cadastrado **exatamente** como `https://oauth.techprovider.com.br/callback.html`. Qualquer divergência impede o funcionamento da integração.
{% endhint %}

Sugestão de texto para **App description\*** (439/500 caracteres):

_\*Substitua ZPRO pelo nome do seu sistema e crie variações de acordo com o contexto do seu negócio._

```
Our TikTok integration is scoped specifically to advertised content (Ads / Spark Ads) and uses the TikTok API to: 
Retrieve the list of the advertiser's ad/Spark Ads posts, so the user can select which advertised content to monitor. 
Fetch top-level comments left by viewers on that advertised content. 
Allow the business user to reply to those comments directly from the ZPRO dashboard, which publishes the reply back to TikTok via the API.
```

**App logo:** envie uma imagem **512x512**, em **JPG, JPEG ou PNG**, com até **50MB**.
{% endstep %}

{% step %}
## Selecionar as permissões (Scope of permission)

No campo **Scope of permission**, busque e marque apenas as permissões necessárias para o caso de uso de comentários em anúncios:

| Categoria                                  | Permissão                       |
| ------------------------------------------ | ------------------------------- |
| **TikTok Accounts → Account User**         | **Get Account User Basic Info** |
| **TikTok Accounts → Account Post Content** | **Read Video Library**          |

{% hint style="warning" %}
**Atenção:** Marcar escopos não utilizados (ex.: Ads Management, Creative Management, Pixel Management) pode atrasar ou reprovar a revisão, já que a descrição do App precisa corresponder ao que de fato é solicitado.
{% endhint %}

Após selecionar as permissões, clique em **Submit**.
{% endstep %}

{% step %}
## Revisão da TikTok

A TikTok pode solicitar informações complementares antes de aprovar o App. Os campos mais comuns e como respondê-los:

| Campo solicitado                                       | O que informar                                                                                                                                                     |
| ------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **Main business scope of the company**                 | Descreva a empresa como uma plataforma de atendimento omnichannel, licenciada (B2B, white-label, multi-tenant) para outras empresas/agências.                      |
| **Required permission and main application scenarios** | Comment Management, escopado a Ads/Spark Ads: listar publicações, buscar comentários de nível primário e responder pelo painel.                                    |
| **Scope of the account authorization**                 | Cada empresa licenciada autoriza **sua própria** conta TikTok Business via OAuth; vocês não autorizam contas de terceiros não relacionados à sua base de clientes. |
| **Cooperative clients/account**                        | ID e nome de uma conta de anunciante real usada como referência na submissão.                                                                                      |
{% endstep %}
{% endstepper %}

## Resumo das Funcionalidades

| Funcionalidade               | Onde acessar                                                                |
| ---------------------------- | --------------------------------------------------------------------------- |
| Criar conta de desenvolvedor | business-api.tiktok.com/portal/developer/register                           |
| Criar App                    | My Apps → Marketing API App → Create an App                                 |
| Definir permissões           | Scope of permission → TikTok Accounts → Account User / Account Post Content |

## Encerramento

Com o App aprovado pela TikTok, guarde o **App ID** e o **App Secret** gerados — eles serão usados na próxima etapa, de conexão do canal TikTok dentro do Z-PRO.

## Possíveis Erros e Soluções

<details>

<summary>TikTok solicita informações adicionais na revisão</summary>

**Causa:** a TikTok pede detalhamento do escopo de negócio e de autorização de contas antes de aprovar o App.

**Solução:** responda usando os campos da tabela da Etapa 5, mantendo a descrição alinhada ao uso real (somente comentários em conteúdo anunciado).

</details>

<details>

<summary>Redirect URL rejeitado ou integração não autentica</summary>

**Causa:** o **Advertiser redirect URL** cadastrado no App diverge do esperado.

**Solução:** verifique se está cadastrado **exatamente** como `https://oauth.techprovider.com.br/callback.html`.

</details>
