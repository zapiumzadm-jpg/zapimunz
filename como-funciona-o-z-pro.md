# Como funciona o Z-PRO

Visão geral do Z-PRO: plataforma omnichannel self-hosted com WhatsApp, Instagram, chatbot, multi-tenant e white-label para empresas e revendas.

O Z-PRO é uma plataforma omnichannel de atendimento e automação de conversas. Centraliza em um único painel mensagens de múltiplos canais — WhatsApp, Instagram, Facebook Messenger, Telegram, E-mail e Webchat —, distribui atendimentos entre filas e equipes, automatiza jornadas com chatbot nativo (ChatFlow) e integra com ferramentas externas via API, N8N e provedores de IA. É voltado tanto para empresas que operam o próprio atendimento quanto para revendas que oferecem o sistema como SaaS para seus clientes.

O Z-PRO é **self-hosted**: o sistema é instalado e roda no servidor (VPS) contratado pelo próprio assinante. Isso significa que os dados ficam na infraestrutura do assinante, sem dependência de nuvem da ZDG. A instalação pode ser feita pela equipe técnica da ZDG ou pelo próprio assinante usando o auto-instalador disponibilizado após a compra.

**API Oficial do WhatsApp (WABA):** o Z-PRO é Tech Provider homologado da Meta. Você conecta números pela API Oficial — o método mais estável, seguro e recomendado para operações profissionais, sem risco de banimento e com suporte direto da Meta.

Em ambos os planos a plataforma é **white-label**: você usa sua própria marca, seu domínio e suas cores. A diferença está na escala — o plano **Uso Próprio** opera com uma única conta, enquanto o plano **Revenda** permite criar contas isoladas para múltiplos clientes (multi-tenant) e comercializá-las como SaaS.

***

## O que está incluso na assinatura

A licença é **anual, sem cobrança por usuário, conexão ou volume de mensagens**. Inclui:

* **Licença de uso** — usuários, conexões e chatbots ilimitados (limitados apenas pela capacidade do seu servidor)
* **Instalação inicial** — nossa equipe faz o primeiro setup no seu servidor, ou você usa o auto-instalador com tutorial em vídeo
* **Portal de treinamento** — área de membros com vídeo-aulas para configurar, operar e escalar
* **Suporte técnico** — via sistema de tickets, segunda a sexta, 8h–18h
* **Atualizações contínuas** — novas funcionalidades e correções enquanto a licença estiver ativa

**Prazo de instalação pela equipe:** 2 a 5 dias úteis após agendamento e envio das credenciais da VPS e do domínio. Se preferir mais agilidade, o auto-instalador está disponível com download liberado imediatamente após confirmação do pagamento.

[→ Termos e Condições de Uso](termos-e-condicoes-gerais-de-uso-e-licenciamento.md)

[→ Política de Suporte Técnico](diretrizes-e-politicas/politica-de-suporte-tecnico.md)

***

## Planos disponíveis

| Plano                            | Para quem                                                       | O que inclui                                                                                                                           |
| -------------------------------- | --------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------- |
| **Uso Próprio**                  | Quem quer centralizar o próprio atendimento                     | 1 conta (tenant), canais e usuários ilimitados, todos os recursos operacionais                                                         |
| **Revenda (SaaS / White-Label)** | Quem quer criar um negócio de software e revender para clientes | Tudo do Uso Próprio + Painel Super Admin para múltiplas contas, white-label com sua marca, integração com gateway de pagamento (Asaas) |

**A principal diferença:** o Uso Próprio centraliza o atendimento em uma única conta. O plano de Revenda (Multi-Tenant) permite criar contas isoladas para múltiplos clientes, separando a gestão e os números conectados de cada um. Ambos os planos não possuem limite de números e usuários.

[→ Ver valores e adquirir licença](https://zpro.zdg.com.br/#oferta)

### Como funciona a Revenda (White-Label)

Com o Plano Revenda, você:

{% stepper %}
{% step %}
## Instala o Z-PRO no seu servidor

Com a sua própria marca (logo, cores, domínio).
{% endstep %}

{% step %}
## Acessa o Painel Super Admin

Cria contas isoladas (**tenants**) para cada cliente.
{% endstep %}

{% step %}
## Define os recursos e os limites

Define os recursos e os limites disponíveis para cada conta.
{% endstep %}

{% step %}
## Revende os acessos com sua marca

O nome Z-PRO não aparece para o seu cliente final.
{% endstep %}

{% step %}
## Integra com o gateway Asaas

Cobra seus clientes automaticamente.
{% endstep %}
{% endstepper %}

A estratégia de preços é 100% sua.

[→ Como aplicar o White-Label na prática](artigo-usando-o-white-label-para-varios-clientes.md)

***

## Servidor (VPS) e responsabilidades

**O Z-PRO é self-hosted.** Você contrata e mantém o servidor (VPS) onde o sistema roda. A VPS não está inclusa na licença — é um custo de infraestrutura seu, pago diretamente ao provedor de hospedagem.

**Suas responsabilidades:**

* Contratar e manter o servidor online com recursos adequados
* Gerenciar firewall, segurança e controle de acesso
* Executar rotinas de backup
* Aplicar as atualizações do Z-PRO no seu ambiente

**Responsabilidades do Z-PRO:**

* Fornecer o software funcional e atualizado
* Realizar a instalação inicial no seu servidor
* Prestar suporte técnico focado no funcionamento da plataforma

[→ Pré-requisitos de instalação (especificações mínimas da VPS)](diretrizes-e-politicas/pre-requisitos-de-instalacao-e-utilizacao.md)

***

## Canais suportados

* **WhatsApp** — API Oficial (WABA) ou APIs não oficiais (Baileys, Evolution, Wuzapi, Z-API, Uazapi, WebJs)
* **Instagram Direct e Facebook Messenger** — integração nativa ou via Hub NotificaMe
* **Webchat** — widget para embutir no seu site
* **E-mail** — integração com Gmail via OAuth2
* **Telegram** — via bot nativo
* **Voz / SIP** — ligações via WhatsApp (Wavoip) ou integração com PABX via protocolo SIP

[→ API Oficial vs. APIs Não Oficiais — qual escolher](api-oficial-vs-api-nao-oficial.md)

***

## Automação, IA e integrações

**Chatbot nativo (ChatFlow):** construtor visual interno para criar fluxos automáticos sem ferramentas adicionais.

**IAs suportadas:** ChatGPT (OpenAI), Claude (Anthropic), Gemini (Google), Grok (xAI), Deepseek, Qwen — e modelos self-hosted via Ollama e LM Studio. Basta inserir sua chave de API.

**Integração com sistemas externos:** o Z-PRO pode se conectar a outros sistemas de duas formas:

1. **API própria documentada** — rotas disponíveis via Postman para integrações personalizadas com CRMs, ERPs e outros sistemas: [→ Ver documentação da API (Postman)](https://www.postman.com/comunidade-zdg/z-pro/collection/s16subg/postman-v3?action=share\&creator=25151510)
2. **N8N** — crie automações no N8N e integre ao Z-PRO para que o fluxo seja consumido dentro do canal desejado (WhatsApp, Instagram etc.)

A viabilidade de uma integração específica deve ser avaliada por você ou por alguém da sua equipe técnica. O Z-PRO não realiza o serviço de desenvolvimento de integrações personalizadas — a construção e a manutenção da conexão são de responsabilidade do assinante.

***

## Custos além da licença

O valor pago ao Z-PRO refere-se à licença de uso do software, à instalação inicial, ao suporte e às atualizações no período. Custos adicionais são pagos diretamente aos respectivos provedores:

**Obrigatórios:**

* Servidor (VPS) e domínio

**Variáveis (conforme o que você usar):**

* API Oficial do WhatsApp — cobrada pela Meta por janela de conversa
* Tokens de IA (OpenAI, Google, Anthropic etc.)
* Ferramentas externas como N8N, Typebot, Hub NotificaMe

O investimento total dependerá das suas escolhas de ferramentas complementares.

***

## Perguntas frequentes

<details>

<summary>A licença é mensal ou anual?</summary>

Anual. O modelo cobre os custos de setup, instalação e horas técnicas dedicadas da nossa equipe.

</details>

<details>

<summary>Posso testar antes de comprar?</summary>

Sim. Liberamos 7 dias de acesso em um ambiente de demonstração. Solicite pelo canal comercial: https://zdg.dev.br/contato

</details>

<details>

<summary>Há limite de usuários, conexões ou disparos?</summary>

Não. O Z-PRO não impõe limites de software. A capacidade depende dos recursos do seu servidor (VPS).

</details>

<details>

<summary>O suporte atende pelo WhatsApp ou faz reuniões?</summary>

Não. O suporte opera exclusivamente por sistema de tickets (segunda a sexta, 8h–18h). Não há atendimento via WhatsApp, call ou consultoria.

</details>

<details>

<summary>O que o suporte cobre?</summary>

Bugs e falhas nativas da plataforma, dúvidas sobre funcionalidades do Z-PRO e auxílio na instalação inicial. **Não cobre** criação de fluxos de chatbot, configuração de ferramentas externas nem problemas de infraestrutura do servidor. → Escopo completo da Política de Suporte

</details>

<details>

<summary>Quanto posso cobrar dos meus clientes?</summary>

A estratégia de preços é 100% sua. O Z-PRO não define nem limita o quanto você cobra para revender o serviço.

</details>

<details>

<summary>O código-fonte é aberto?</summary>

O front-end é acessível e customizável. O back-end é fechado — isso garante a integridade e a segurança contínua da plataforma.

</details>

***

## Próximo passo

**Quero testar:** solicite 7 dias de demonstração pelo WhatsApp comercial: https://zdg.dev.br/contato

**Quero comprar:** veja os planos e adquira a licença: [zpro.zdg.com.br](https://zpro.zdg.com.br/#oferta)

**Já comprei:** acesse o guia com os primeiros passos: → Onboarding para Novos Assinantes

[→ Política de Privacidade](aviso-de-privacidade.md)
