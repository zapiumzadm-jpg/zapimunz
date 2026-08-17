# Notificações Aplicativo (web push)

Como adicionar o ZPRO como App na tela inicial do celular e acionar o WebPush

**O Aplicativo Z-PRO** O Z-PRO utiliza a moderna tecnologia PWA (Progressive Web App), o que proporciona uma experiência de aplicativo completa diretamente no seu celular ou computador, sem a necessidade de baixar em lojas como App Store ou Play Store. Ao instalá-lo na sua tela inicial, o Z-PRO opera como um app nativo: rodando em tela cheia, com navegação fluida e suporte a notificações em tempo real.

**Notificações Web Push** Para manter você sempre atualizado, o sistema utiliza notificações Web Push. Essa tecnologia permite que seu dispositivo receba alertas de novos atendimentos e mensagens mesmo quando o aplicativo não estiver ativamente aberto na tela. Para garantir o recebimento desses alertas, basta seguir uma configuração rápida em três etapas.

## 1. Adicione o App na tela inicial do celular

O primeiro passo é adicionar o atalho (ícone) do ZPRO no seu celular (Android ou iOS). **É obrigatório abrir o Z-PRO por esse ícone** — no iOS, as notificações Web Push só funcionam quando o app é aberto pelo atalho instalado, e não pelo navegador.

{% tabs %}
{% tab title="Android (Google Chrome)" %}
{% stepper %}
{% step %}
Abra o endereço do seu Z-PRO no **Chrome**.
{% endstep %}

{% step %}
Toque no menu **⋮** (três pontos) no canto superior direito.
{% endstep %}

{% step %}
Selecione **"Instalar app"** ou **"Adicionar à tela inicial"** e confirme.
{% endstep %}

{% step %}
Abra o Z-PRO pelo **ícone** que foi criado na tela inicial.

![](<../.gitbook/assets/image (36)>)
{% endstep %}
{% endstepper %}
{% endtab %}

{% tab title="iPhone (iOS) — pelo Safari" %}
{% stepper %}
{% step %}
Confirme que o iPhone está no **iOS 16.4 ou superior** (versões anteriores não suportam Web Push em PWA).
{% endstep %}

{% step %}
Abra o endereço do seu Z-PRO no **Safari**.
{% endstep %}

{% step %}
Toque no botão **Compartilhar** (o quadrado com a seta para cima).
{% endstep %}

{% step %}
Selecione **"Adicionar à Tela de Início"** e confirme.
{% endstep %}

{% step %}
Abra o Z-PRO pelo **ícone** criado na tela inicial — **não** pelo Safari.

![](<../.gitbook/assets/image (37)>)
{% endstep %}
{% endstepper %}
{% endtab %}
{% endtabs %}

## 2. Passo a Passo para Ativar as Notificações

### Ative as Notificações no Aplicativo PWA

Primeiro, você precisa habilitar a recepção de notificações dentro do próprio PWA.

* Localize e acione o **botão (...)** (ao lado do ícone de sino).

{% hint style="info" %}
Este botão só é visível quando o Z-PRO é executado a partir do celular, com atalho na tela inicial (PWA).
{% endhint %}

![](<../.gitbook/assets/image (38)>)

### Habilite o Web Push no Canal Desejado

Em seguida, você precisa dizer ao Z-PRO para qual canal você quer receber os alertas.

* No painel do Z-PRO, acesse **Canais**.
* Edite o canal para o qual deseja receber notificações.
* Marque a opção **"Habilitar WebPush"** e salve as alterações.

![](<../.gitbook/assets/image (39)>)

## 3. Customizações do ícone e nome do App

{% hint style="info" %}
**Disponível no perfil: Super-Administrador**
{% endhint %}

### Alterando o Nome do Aplicativo

O nome definido aqui aparecerá no título da aba do navegador, nas telas de instalação do aplicativo e nos menus do sistema.

{% stepper %}
{% step %}
No campo **Nome do Aplicativo**, apague o nome atual e digite o nome da sua empresa.
{% endstep %}

{% step %}
Clique no botão azul **Salvar**.

![](<../.gitbook/assets/image (40)>)
{% endstep %}
{% endstepper %}

### Configurando o Ícone do Aplicativo (PWA)

Para que o ícone do seu app fique com a sua marca na tela inicial dos celulares dos clientes:

{% stepper %}
{% step %}
Vá até a seção **Ícone PWA**.
{% endstep %}

{% step %}
Clique em **Alterar ícone PWA**.
{% endstep %}

{% step %}
Envie a imagem da sua logo.
{% endstep %}
{% endstepper %}

{% hint style="info" %}
Para evitar distorções ou erros na instalação, a imagem enviada deve ser obrigatoriamente no formato **PNG quadrado**, com o tamanho mínimo de **512x512 pixels**.
{% endhint %}

Ao enviar esta única imagem, o sistema trabalhará de forma inteligente: ele gerará automaticamente 9 tamanhos diferentes (de 72px a 512px) e atualizará o arquivo interno (manifest.json) necessário para a instalação em qualquer dispositivo.

## 4. Solução de Problemas

<details>

<summary><strong>Não estou recebendo as notificações. O que verificar?</strong></summary>

1. Você abriu o Z-PRO pelo **ícone instalado** na tela inicial (e não pelo navegador)? Esse é o erro mais comum — sem isso, o push não dispara (obrigatório no iOS).
2. Tocou no **botão (...)** ao lado do sino, **dentro do app**, para ativar as notificações? Ativar apenas nas configurações do celular **não basta** (Etapa 2).
3. A opção **"Habilitar WebPush"** está marcada no **canal** desejado (Configurações do Z-PRO → Canais)?
4. As **permissões de notificação** estão concedidas ao app/navegador nas configurações do celular?
5. Os modos **"Não Perturbe" / "Foco"** estão desativados?

**Específico do iPhone (iOS):** o Web Push exige **iOS 16.4 ou superior** e que o app seja **aberto pelo ícone da tela inicial**. Pelo Safari normal, as notificações não funcionam.

**Específico do Android:** a **otimização de bateria** e a **economia de dados** costumam bloquear notificações em segundo plano. Em **Configurações → Apps → (Z-PRO/Chrome) → Bateria**, deixe **"Sem restrições"**, e libere o uso de **dados em segundo plano**. Mantenha também o **Chrome atualizado**.

</details>
