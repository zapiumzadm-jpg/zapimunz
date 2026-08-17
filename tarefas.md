# Tarefas

To Do List

**Disponível para o perfil: Administrador, Supervisor e Usuário**

Crie e gerencie tarefas com prioridades, prazos, responsáveis e recorrência. As tarefas podem ser visualizadas em lista ou em um quadro Kanban, facilitando o acompanhamento do progresso pela equipe.

### Como acessar

Acesse **Gestão → Tarefas**.

![](<.gitbook/assets/image (262)>)

### Você verá a seguinte tela

![](<.gitbook/assets/image (263)>)

![](<.gitbook/assets/image (264)>)

### Visualizações disponíveis

Use os botões no topo da página para alternar entre as duas formas de visualizar as tarefas:

* **Lista** — exibe todas as tarefas em formato de tabela, com colunas de Tarefa, Prioridade, Prazo, Status e Responsável.
* **Kanban** — exibe as tarefas em colunas por status (Pendente, Atrasada e Concluída), permitindo arrastar os cards entre as colunas.

### Criando uma tarefa

{% stepper %}
{% step %}
## Clique em **+ Nova Tarefa**
{% endstep %}

{% step %}
## Preencha os campos do formulário

| Campo           | Descrição                                                                                     |
| --------------- | --------------------------------------------------------------------------------------------- |
| **Nome**        | Título da tarefa — obrigatório                                                                |
| **Descrição**   | Detalhamento do que precisa ser feito — opcional                                              |
| **Comentários** | Campo para registrar observações ou atualizações — opcional                                   |
| **Prioridade**  | Nível de urgência da tarefa (Baixa, Média ou Alta) — obrigatório                              |
| **Status**      | Situação atual: Pendente, Atrasada ou Concluída — obrigatório                                 |
| **Prazo**       | Data limite para conclusão — obrigatório                                                      |
| **Recorrência** | Define se a tarefa se repete automaticamente (Sem recorrência, Diária, Semanal, Mensal, etc.) |
| **Responsável** | Usuário designado para executar a tarefa — obrigatório                                        |
{% endstep %}

{% step %}
## Clique em **Salvar**

A tarefa aparecerá na lista com status **Pendente**.

![](<.gitbook/assets/image (265)>)
{% endstep %}
{% endstepper %}

### Gerenciando tarefas

* Clique no ícone de **lápis** para editar qualquer campo de uma tarefa.
* Clique no ícone de **lixeira** para excluir uma tarefa.
* Na visualização **Kanban**, arraste os cards entre as colunas para atualizar o status visualmente.
* Use a **barra de busca** para localizar rapidamente uma tarefa pelo nome.

### Status das tarefas

| Status        | Descrição                                           |
| ------------- | --------------------------------------------------- |
| **Pendente**  | Tarefa criada, aguardando início                    |
| **Atrasada**  | Prazo vencido sem conclusão — destacada em vermelho |
| **Concluída** | Tarefa finalizada                                   |

{% hint style="info" %}
Use a recorrência para tarefas que se repetem com frequência — como relatórios semanais ou revisões mensais — e evite recriar manualmente a cada ciclo.
{% endhint %}
