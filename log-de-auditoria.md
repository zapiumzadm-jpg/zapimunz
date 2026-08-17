# Log de Auditoria

**Disponível para o perfil: Superadministrador**

A página de Log de Auditoria é a ferramenta de rastreabilidade do Z-PRO, projetada para monitorar todas as ações realizadas no sistema. Ela permite que o SuperAdmin identifique quem realizou uma alteração, em qual momento, a partir de qual endereço IP e qual dado específico foi modificado.

![](<.gitbook/assets/image (327)>)

![](<.gitbook/assets/image (329)>)

{% stepper %}
{% step %}
## Filtrando Registros

Para localizar eventos específicos em meio ao histórico do sistema, utilize os filtros superiores:

* Tenant: Filtre as ações por uma empresa específica ou visualize "Todos os tenants";
* Ação: Selecione o tipo de operação realizada no sistema. As opções disponíveis no menu suspenso incluem:
  * Criar: Registros de novas inserções de dados;
  * Atualizar: Modificações em dados já existentes;
  * Deletar: Remoção de registros do sistema;
  * Testar: Ações de teste de conexões ou recursos;
  * Migrar: Registros de migrações de dados ou versões;
  * Reparar: Ações de correção ou manutenção de recursos.
* Entidade: Busque por um recurso específico do sistema, como `tickets`, `users` ou `messages`;
* Usuário: Filtre as ações executadas por um colaborador ou administrador específico;
* Data Inicial e Data Final: Defina um intervalo de tempo para restringir a busca.

Após configurar os campos desejados, clique no botão "Filtrar" para atualizar a listagem.
{% endstep %}

{% step %}
## Interpretando a Listagem de Logs

A tabela de resultados apresenta as seguintes colunas para análise rápida:

* Data/Hora: O momento exato da execução da tarefa;
* Usuário: Nome e e-mail de quem realizou a ação;
* Ação e Entidade: O tipo de modificação e o ID do recurso afetado (ex: `tickets #5934`);
* Método e Caminho: Informações técnicas da API (POST, PUT, DELETE) e a rota acessada;
* Status: Código de resposta do servidor (ex: 200 ou 201 para sucesso);
* IP: O endereço de rede de onde partiu a requisição, útil para identificar acessos suspeitos.
{% endstep %}

{% step %}
## Detalhes do Log

Ao clicar no ícone de olho (visualizar) na última coluna de um registro, uma janela modal será aberta com os Detalhes do Log.

![](<.gitbook/assets/image (330)>)

Esta visão contém:

* User-Agent: Identificação do navegador e sistema operacional utilizado pelo usuário;
* Corpo da Requisição: Exibe o arquivo JSON com os dados exatos que foram enviados ao servidor para realizar aquela ação específica.
{% endstep %}

{% step %}
## Exportação e Boas Práticas

Para manter a conformidade e segurança do ambiente, recomenda-se:

* Arquivamento Externo: Utilize o botão "Exportar CSV" (conforme disponível na interface) para baixar o histórico filtrado e armazená-lo em local seguro;

![](<.gitbook/assets/image (332)>)

* Auditoria Regular: Verifique periodicamente os logs de entidades sensíveis e ações de exclusão (DELETE);
* Investigação: Em caso de erros reportados por usuários, utilize o campo "Entidade" para rastrear as últimas modificações naquele recurso específico.
{% endstep %}
{% endstepper %}
