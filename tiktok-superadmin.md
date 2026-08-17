# Tiktok - Superadmin

{% hint style="warning" %}
**Funcionalidade em beta:** este recurso foi lançado recentemente e ainda está em fase de testes. Alguns comportamentos podem apresentar instabilidade ou não funcionar como esperado em todos os cenários. Estamos coletando feedback e aplicando melhorias e correções ao longo das próximas versões. Se encontrar algum problema, entre em contato com o suporte.
{% endhint %}

**Disponível para o perfil:** Super Administrador

Nesta página o Super Administrador cadastra os apps TikTok globais usados para conectar contas e acessar comentários de vídeos anunciados.

{% hint style="info" %}
**Configuração global vs. por tenant:** os apps cadastrados aqui ficam disponíveis para todos os tenants. A conexão e o gerenciamento do número WABA de cada tenant é feito individualmente pelo Administrador em Configurações → Integrações
{% endhint %}

{% hint style="info" %}
**Como funciona a API do TikTok:** a API só permite ler e responder comentários de conteúdo veiculado como anúncio (Ads / Spark Ads), via TikTok API for Business. Posts orgânicos não anunciados **não têm comentários acessíveis pela API**. O Login Kit (Client Key/Secret) habilita login e listagem de vídeos.
{% endhint %}

#### Como acessar

No painel Super Admin, acesse **Redes Sociais e Marketplaces → Apps TikTok**.

![](<.gitbook/assets/image (118)>)

![](<.gitbook/assets/image (119)>)

#### Como configurar

{% stepper %}
{% step %}
## Crie um app

Acesse [developers.tiktok.com](https://developers.tiktok.com/) e crie um app. [(veja o artigo passo a passo aqui)](como-criar-um-app-no-tiktok-for-business-developers.md)
{% endstep %}

{% step %}
## Habilite os escopos

Habilite os escopos `user.info.basic` e `video.list`.
{% endstep %}

{% step %}
## Informe as credenciais

Copie o **Client Key** e o **Client Secret** para os campos abaixo.
{% endstep %}

{% step %}
## Cadastre o Redirect URI

Cadastre o **Redirect URI** exibido no formulário no TikTok Developer Portal.
{% endstep %}
{% endstepper %}

#### Campos do formulário

**Login Kit (obrigatório)**

| Campo                             | Descrição                                                                     |
| --------------------------------- | ----------------------------------------------------------------------------- |
| **Tenant**                        | Global = todos os tenants usam esta config. Ou selecione um tenant específico |
| **Client Key**                    | Chave do app gerada no TikTok Developer Portal                                |
| **Client Secret**                 | Chave secreta do app                                                          |
| **Redirect URI (OAuth callback)** | URL fixa — cadastre exatamente esta URL no TikTok Developer Portal            |
| **Webhook URL**                   | URL fixa do proxy de integração — não pode ser alterada                       |
| **Descrição**                     | Identificação opcional (ex.: App principal TikTok)                            |
| **Ativo**                         | Liga ou desliga esta configuração                                             |

![](<.gitbook/assets/image (120)>)

**TikTok API for Business (opcional)**

Necessário apenas para acessar comentários de conteúdo anunciado (Ads / Spark Ads). Crie um app separado em [business-api.tiktok.com](https://business-api.tiktok.com/).

| Campo                   | Descrição                                 |
| ----------------------- | ----------------------------------------- |
| **Business App ID**     | ID do app de negócios (começa com `7...`) |
| **Business App Secret** | Chave secreta do app de negócios          |

{% hint style="info" %}
**Importante:**

* O `access_token` expira em 24h — o sistema renova automaticamente via `refresh_token`
* A configuração **Global** aplica para todos os tenants que não tiverem configuração própria
{% endhint %}

#### Páginas relacionadas

* [Canal TikTok — conectar a conta TikTok ao Z-PRO](/broken/pages/377c79b0f47dd895b138d71ef8e051a84e241eb8)
* [Apps TikTok — Configurações Admin](/broken/pages/ff946ba26a1a86a613b9fb9467b6cb8ee89cd1ca)
* [Comentários Tiktok](/broken/pages/a248c2fc7a4b331282374d6da71c79ad7b288e95)
