# Infra - Recriação do Redis

Redis é a aplicação utilizada pelo Z-PRO para armazenar memória rápida (de curto prazo) e gerenciar a execução dos processos do sistema.

#### As Funções do Redis no Z-PRO

**1. Gerenciamento de Estado (State) e Sessões da API**

* **O Problema:** No Z-PRO, como você pode ter dezenas de conexões do WhatsApp e centenas de usuários ativos, o sistema precisa saber instantaneamente quem está logado, qual o estado da conexão e em qual ponto de um fluxo de chatbot o cliente parou.
* **A Solução com Redis:** O Redis armazena a **"sessão"** de cada conexão de WhatsApp e o **"estado"** atual de cada conversa.

**2. Cache de Dados Frequentes**

* **O Problema:** Buscar configurações, permissões de usuário, ou a definição de um fluxo de chatbot do banco de dados principal é lento.
* **A Solução com Redis:** Os dados acessados constantemente (como as regras de um chatbot ou a licença de um cliente) são copiados do banco de dados para o Redis. Dessa forma, o Z-PRO consegue acessá-los de forma muito mais rápida, refletindo em um melhor desempenho e velocidade para os usuários do sistema.

![](<.gitbook/assets/image (266)>)

## Vídeo tutorial:

## OPÇÃO 1: Recriar Redis pelo terminal

{% stepper %}
{% step %}
### Acessar o terminal do seu servidor

Caminho para servidores hospedados na hostinger:

[![Logo](<.gitbook/assets/image (267)>)hPanel - Hostingerhpanel.hostinger.com](https://hpanel.hostinger.com/)

![](<.gitbook/assets/image (268)>)
{% endstep %}

{% step %}
### Executar o zpro

```bash
sudo chmod +x ./zpro_passaporte_shell/zpro 
cd ./zpro_passaporte_shell 
sudo ./zpro
```

![](<.gitbook/assets/image (269)>)
{% endstep %}

{% step %}
### Digitar 8

O sistema irá listar as instâncias instaladas e pedir para digitar o número da instância em que quer recriar o redis, na maioria dos casos, vai aparecer apenas uma instância, nesse caso, digite 1 para continuar o processo.

Após a finalização do processo, aperte crtl + c para voltar na página inicial do terminal.
{% endstep %}

{% step %}
### Reiniciar o sistema

a) Entre no terminal do seu servidor.

b) Faça login com o usuário deployzdg.

```bash
su deployzdg
```

c) Execute os comandos abaixo:

```bash
pm2 flush 
pm2 restart all 
pm2 log
```

_Exemplo de resposta após o pm2 flush_

![](<.gitbook/assets/image (270)>)

_Exemplo de resposta após o pm2 restart all_

![](<.gitbook/assets/image (271)>)

_Exemplo de resposta após o pm2 log_

![](<.gitbook/assets/image (272)>)
{% endstep %}
{% endstepper %}

## OPÇÃO 2: Recriar Redis pelo Portainer

{% stepper %}
{% step %}
### Acessar o portainer pelo navegador

http://\[seu\_endereco]:9000

Fazer login com usuário e senha.

![](<.gitbook/assets/image (273)>)

usuário: admin ( esse é o padrão para todas as instalações, caso você não tenha alterado)

senha: (a que foi informada no dia da instalação do zpro, se precisar, é possível redefinir a senha pelo terminal)

<details>

<summary>OPCIONAL - CASO PRECISE REDEFINIR A SENHA</summary>

Para alterar a senha, volte ao terminal com o usuário raiz (root) e execute os comandos abaixo.

`docker ps`

Procure por um contêiner com a imagem `portainer/portainer-ce` (ou similar) e anote o nome do contêiner. Exemplo: \[portainer-x]

Execute os comandos abaixo, substituindo o \[portainer-x] pelo nome que você anotou.

`docker stop [portainer-x]`

`docker run --rm -v portainer_data:/data portainer/helper-reset-password`

> Verifique a Saída:
>
> Se for bem-sucedido, o terminal mostrará uma mensagem como esta, fornecendo a nova senha:
>
> ```
> 2020/06/04 00:13:58 Password successfully updated for user: admin 
> 2020/06/04 00:13:58 Use the following password to login: Aqui_EstA_a_Senha
> ```

Reinicie o container novamente (substituindo o \[portainer-x] pelo nome que você anotou).

`docker start [portainer-x]`

</details>
{% endstep %}

{% step %}
### Acessar o Docker onde está instalado o Z-PRO

Após fazer o login, entre dentro do docker onde está instalado o zpro.

![](<.gitbook/assets/image (274)>)
{% endstep %}

{% step %}
### Acessar o container do Redis

Acesso o menu "containers" e clique no container em que está instalado o redis.

![](<.gitbook/assets/image (275)>)
{% endstep %}

{% step %}
### Recriar o Redis

Clique em "Recreate".

![](<.gitbook/assets/image (276)>)

Marque a opção e "Re-pull image" e confirme o processo clicando no botão "Recreate".

![](<.gitbook/assets/image (277)>)

Após esse processo, o portainer efetuará a recriação do redis para a última versão disponível.
{% endstep %}

{% step %}
### Reiniciar o Z-PRO

Reinicie seu zpro pelo terminal, seguindo o passo-a-passo:

[4 - Reiniciar o sistema](infra-recriacao-do-redis.md#id-4-reiniciar-o-sistema)
{% endstep %}
{% endstepper %}
