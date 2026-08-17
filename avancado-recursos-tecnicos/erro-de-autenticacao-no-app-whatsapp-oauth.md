# Erro de Autenticação no app Whatsapp Oauth

Checklist para investigar o erro "PERMISSION CONNECTIONS LIMITED" na hora de se conectar ao tech provider

Se ao conectar um número WhatsApp pela API Oficial (via App Techprovider/compartilhado da ZDG) você recebeu a tela de erro **"Erro na autenticação"** com o código `ERR_NO_PERMISSION_CONNECTIONS_LIMIT`, siga este checklist na ordem abaixo.

![](<../.gitbook/assets/image (41)>)

## Como funciona

Esse erro aparece na etapa de autenticação OAuth, quando o Z-PRO tenta conectar um número à API Oficial usando o **Login Incorporado (Oauth)**. O nome do erro indica uma restrição de **conexões**, não necessariamente uma permissão isolada faltando.

[**Saiba mais sobre o cálculo de Score do APP Tech Provider Compartilhado**](../score-do-app-tech-provider.md)

## Caso esteja usando o App Tech Provider ZDG: Verifique seu Score (causa mais comum no modo compartilhado)

Quando uma licença acumula números de baixa reputação (amarelos/vermelhos) no App compartilhado da ZDG, ela **perde a permissão de conectar novos números** por esse App — o que gera exatamente um erro de "sem permissão" por limite de conexões.

{% stepper %}
{% step %}
### Acesse o Score do App Tech Provider

Acesse **Superadmin → Tenants e Licença → Gerenciar Licença → Score do App Tech Provider**.
{% endstep %}

{% step %}
### Verifique o score da licença

Verifique se a licença está com o **score baixo** (faixa "Alerta" ou "Crítico") ou se aparece algum aviso de **bloqueio de conexão de novos números**.
{% endstep %}

{% step %}
### Desbloqueie a licença, se necessário

Se estiver bloqueada, siga os passos de **limpeza dos números ruins** e **desbloqueio (cortesia ou manual)** descritos no artigo completo: 👉 Score do App Tech Provider
{% endstep %}
{% endstepper %}

Se a sua licença estiver saudável (score 90-100, sem bloqueio ativo), esse **não** é o seu caso — siga para a Etapa 2.

## Caso esteja usando App Próprio: Verifique as permissões do Meta App

Se a licença está com o Score saudável e o erro persiste, confirme a configuração do lado da Meta:

{% stepper %}
{% step %}
### Acesse o Painel do Meta for Developers

Acesse o **Painel do Meta for Developers**, selecione o seu App.
{% endstep %}

{% step %}
### Confirme as permissões do Usuário do Sistema

Confirme que o **Usuário do Sistema** (ou token) tem, explicitamente, as permissões:

* `whatsapp_business_management`
* `whatsapp_business_messaging`
{% endstep %}
{% endstepper %}

### Desconecte e reconecte

{% stepper %}
{% step %}
### Desconecte o canal

No Z-PRO, desconecte o canal do WhatsApp Cloud afetado.
{% endstep %}

{% step %}
### Limpe o cache

Limpe o cache do navegador.
{% endstep %}

{% step %}
### Reautorize a conexão

Reautorize a conexão (Cadastro Incorporado / OAuth) do zero, para renovar os tokens e garantir que as permissões acima sejam herdadas corretamente.
{% endstep %}
{% endstepper %}

### Verifique o status da WABA

{% stepper %}
{% step %}
### Acesse o WhatsApp Manager

Acesse o **Meta Business Suite → WhatsApp Manager**.
{% endstep %}

{% step %}
### Confirme o status da conta

Confirme que a conta está **verificada**, o número está **ativo** (não restrito/banido) e há um **cartão de crédito válido** vinculado para cobrança das mensagens.
{% endstep %}
{% endstepper %}

## Possíveis Erros e Soluções

<details>

<summary><code>ERR_NO_PERMISSION_CONNECTIONS_LIMIT</code> com licença que já teve números banidos/vermelhos</summary>

**Causa:** gate de proteção do Score do App Tech Provider ativo.

**Solução:** siga a Etapa 1 — limpar números ruins e desbloquear a licença antes de tentar conectar o número novo novamente.

</details>
