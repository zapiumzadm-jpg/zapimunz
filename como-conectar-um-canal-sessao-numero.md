# Como conectar um canal (sessão/número)

Instrução para conexão das APIs (canais) disponíveis no ZPRO

No menu lateral do seu painel, clique em ADMINISTRAÇÃO, aba _**Canais**_.

![](<.gitbook/assets/image (340)>)

Você verá a seguinte tela:

![](<.gitbook/assets/image (341)>)

Aqui é onde você fará a conexão com os números oficiais da sua empresa, para realizar os atendimentos.

{% stepper %}
{% step %}
## Nova conexão

Clique em _**Adicionar Canal**_ no canto superior da tela.

![](<.gitbook/assets/image (342)>)

Assim que selecionar esse botão, um pop up se abrirá para que você preencha as informações. Veja o exemplo:

![](<.gitbook/assets/image (343)>)
{% endstep %}

{% step %}
## Escolha do Tipo de Canal

Ao clicar em **"Adicionar Canal"**, a primeira etapa é selecionar a tecnologia de conexão. Cada tipo possui características específicas de estabilidade e recursos.

Para detalhes técnicos e passo a passo de conexão (QR Code ou Token) de cada tipo, consulte as documentações específicas:

[**WhatsApp Oficial (OAuth)**](/broken/pages/a4daac83714d74b153097b169396dd5f1457229f)

[**Instagram Direct** e **Facebook Messenger**](/broken/pages/b77e08549815ed72cd414c278a2f6ffefecdb1e6)

[**Waba: WhatsApp Oficial - Cloud API**](/broken/pages/687324882c289770fdcbefd672ae796d63d6c7bc)

Para essa documentação vamos passar o tutorial para conectar APIs não oficiais

![](<.gitbook/assets/image (344)>)
{% endstep %}

{% step %}
## Preencha dos dados

### Código de pareamento

![](<.gitbook/assets/image (345)>)

Apenas para o canal tipo **BAILEYS, WebJS e Meow**

Opção caso não seja possível ler o QR Code

### Nome

![](<.gitbook/assets/image (346)>)

Insira um nome para identificar esse canal.

* **Canal padrão:** Define se este será o canal principal para envios automáticos do sistema.

### Atribuições

![](<.gitbook/assets/image (347)>)

Em _**ChatFlow**_ você pode escolher o _**Fluxo (BOT)**_ que usará como padrão para o atendimento desse número. Voce pode atribuir apenas um fluxo para cada número/conexão.

Em _**Fila**_ você pode escolher uma _**Fila**_ que usará como padrão para o atendimento desse número.

Em _**Usuário**_ você pode escolher uma _**Usuário**_ que usará como padrão para o atendimento desse número.

_Essa função você só consegue habilitar depois de criar o canal_

### Importar mensagem do Aparelho

Apenas para o canal tipo **BAILEYS (QR CODE)**

![](<.gitbook/assets/image (348)>)
{% endstep %}
{% endstepper %}

## [Wavoip](ferramentas-adicionais-e-integracoes/wavoip-ligacoes-pelo-whatsapp.md)

![](<.gitbook/assets/image (349)>)

Ativação da ligação por meio de Chamadas VoIP

Documentação completa: [Wavoip - Ligações pelo WhatsApp](ferramentas-adicionais-e-integracoes/wavoip-ligacoes-pelo-whatsapp.md)

### Mensagem de Despedida do Atendimento

![](<.gitbook/assets/image (350)>)

Mensagem enviada assim que finaliza um atendimento nesse botão:

![](<.gitbook/assets/image (351)>)

### Integrações com IAs

Para integrar as inteligencias artificiais com o canal que está sendo criado é preciso adicionar as informações específicas de cada IA. Verificar os campos necessários em cada aba abaixo.

É necessário ativar a integração do seu Z-PRO com a IA desejada dentro do Painel do Admin - Configurações gerais para que seja possível ativar dentro do Canal criado

[Bots e IA](bots-e-ia.md)

![](<.gitbook/assets/image (352)>)

Assim que habilitar a integração com Bots IA, ela aparecerá na criação do canal para colocar as informações:

![](<.gitbook/assets/image (353)>)

## Webhook do canal

Dispara notificações para uma URL exclusiva deste canal, em paralelo ao webhook geral do tenant

![](<.gitbook/assets/image (354)>)

## Pix

Configuração padrão pré-salva para o botão PIX. Os campos são carregados automaticamente ao abrir o envio e podem ser alterados antes de enviar.

![](<.gitbook/assets/image (355)>)

## Recursos do canal

![](<.gitbook/assets/image (356)>)

![](<.gitbook/assets/image (357)>)

| **Opção**                                                               | **Descrição e Funcionamento**                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      |
| ----------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Habilitar avaliação automática                                          | <p>Envio automático de pesquisa de satisfação.<br><br>Ao resolver um ticket, o sistema envia automaticamente a mensagem de avaliação configurada para o cliente, sem necessidade de ação manual do atendente.</p>                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  |
| Habilitar transcrição de áudio                                          | <p>Conversão de voz para texto.<br><br>Os áudios recebidos no chat serão processados e transcritos para texto, facilitando a leitura e a indexação do conteúdo.</p>                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                |
| Habilitar auto distribuir                                               | <p>Balanceamento de carga entre a equipa.<br><br>Novos tickets que chegam sem dono definido serão distribuídos automaticamente e de forma equitativa entre os atendentes que estiverem online no sistema.</p>                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      |
| Habilitar destruição de mensagem                                        | <p>Privacidade e limpeza de dados.<br><br>Quando uma mensagem é apagada na interface do chat (pelo utilizador ou admin), ela é removida permanentemente da base de dados do sistema, e não apenas ocultada visualmente.</p>                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        |
| Habilitar envio de mensagem para aniversariantes                        | <p>Marketing e relacionamento automático.<br><br>Envia automaticamente uma mensagem de felicitações (definida no campo abaixo desta opção) na data de aniversário do contacto.<br><br>• Nota: Esta função ignora as configurações de horário de atendimento, garantindo que os parabéns sejam enviados mesmo fora do expediente.</p>                                                                                                                                                                                                                                                                                                                                                                                                               |
| Ignorar Horário de Atendimento                                          | Ignora o horário de atendimento do sistema para este canal.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        |
| Redistribuição Automática de Tickets                                    | Redistribui automaticamente tickets de usuários que ficarem offline por mais do que o tempo configurado.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           |
| Posição na fila                                                         | Quando um novo atendimento entra na fila como pendente, o sistema envia uma mensagem automática informando a posição do cliente e o tempo médio de espera. Herdar: segue a configuração global do tenant. Ativado: sobrescreve o global e usa a configuração deste canal. Desativado: sobrescreve o global e não envia. O gatilho dispara apenas uma vez por ticket, depois que o chatbot/flow termina. Se o ticket for atribuído a um agente automaticamente ou se um chatbot assumir, a mensagem não é enviada. Escopo da posição: contagem na mesma fila (queue) do ticket; se não houver fila, conta pelo canal. Canais suportados: WhatsApp Web, Baileys, WABA, Instagram, Messenger, Webchat, Telegram, Evolution, Z-API, UazAPI, Meow, Hub. |
| Habilitar desligamento automático das integrações externas              | <p>Transição suave de Robô para Humano.<br><br>Quando um atendente abre ou assume um ticket, o sistema desativa automaticamente as integrações de IA (ChatGPT, Typebot, Dify, N8N, DialogFlow) para aquela conversa, evitando que o robô interrompa o atendimento humano.</p>                                                                                                                                                                                                                                                                                                                                                                                                                                                                      |
| Habilitar espera no processamento de mensagens com integrações externas | <p>Fila de processamento para Chatbots.<br><br>Evita que o bot se confunda quando o cliente envia várias mensagens seguidas. O sistema processará uma mensagem de cada vez, aguardando a resposta da integração (ex: Typebot) antes de processar a frase seguinte do cliente.</p>                                                                                                                                                                                                                                                                                                                                                                                                                                                                  |
| Habilitar Web Push                                                      | <p>Notificações do Sistema.<br><br>Ativa o envio de notificações <em>push</em> (alertas de navegador ou PWA) para avisar os utilizadores sobre novas mensagens ou atividades no painel, mesmo quando a aba não está em primeiro plano.</p>                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         |
| Contingência                                                            | Se ativo: o canal recebe mensagens. Se inativo: permanece conectado mas não recebe mensagens.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      |
| Palavra-chave para fechamento automático                                | <p>Ao receber esta palavra-chave o ticket será encerrado automaticamente.<br><br>Você pode habilitar uma palavra chave para fechamento automático do atendimento. Essa é uma palavra chave que ao ser recebida irá encerrar o ticket automaticamente.</p>                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          |

## Configurações adicionais (Proxy)

Apenas para o canal tipo **BAILEYS, WebJS, Meow, Evolution API, Uazapi**

![](<.gitbook/assets/image (358)>)

[Proxy IPv4 no Proxy-Seller](proxy-ipv4-no-proxy-seller.md)

## Ações finais

![](<.gitbook/assets/image (359)>)
