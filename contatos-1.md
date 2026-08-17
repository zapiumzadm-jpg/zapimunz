# Contatos

Lista de Contatos

**Disponível para o perfil: Administrador, supervisor e usuário**

A página de **Contatos** é o diretório central de clientes do sistema Z-PRO. Ela funciona como um CRM integrado, permitindo o armazenamento, segmentação e gestão de toda a base de dados de pessoas que interagem com a sua empresa. Através desta tela, é possível realizar cadastros manuais, importações massivas e a organização de clientes por carteiras e etiquetas.

#### Principais funções

* **Gestão de Cadastros:** Criação, edição e exclusão de fichas de clientes.
* **Importação e Exportação:** Ferramentas para subir listas via CSV ou baixar a base para Excel.
* **Saneamento de Base:** Funções para remover duplicados e validar o 9º dígito.

#### Caso de uso

Um gestor de vendas deseja realizar uma campanha para clientes que não compram há 30 dias. Ele acessa a página de **Contatos**, utiliza o filtro por **Etiqueta** (ex: "Inativo") e **Carteira** (ex: "Vendedor João"). Após segmentar a lista, ele utiliza a função **Exportar Contatos** para gerar um relatório de disparos ou inicia atendimentos individuais clicando no ícone de **Iniciar Atendimento** de cada contato.

#### Como acessar a página

No menu lateral esquerdo, clique no Menu **Atendimento** e selecione a aba **Contatos**.

![](<.gitbook/assets/image (205)>)

#### Você verá a seguinte tela:

![](<.gitbook/assets/image (208)>)

**Explicação dos campos e ícones**

**Barra de Ferramentas Superior:**

* **Utilitários:** Menu com funções de manutenção (Sincronizar Contatos/Grupos, Remover Duplicados, Agrupar LID e Verificar 9º Dígito).

![](<.gitbook/assets/image (211)>)

* **Importar Contatos:** Permite o upload de arquivos CSV/XLSX com mapeamento simples.

![](<.gitbook/assets/image (212)>)

* **Importação Inteligente:** Assistente passo a passo para importar bases complexas, identificando origem e estrutura.

![](<.gitbook/assets/image (214)>)

* **Modelo CSV:** Atalho para baixar o arquivo padrão aceito pelo sistema.
* **Exportar Contatos:** Gera um arquivo com os contatos visíveis na tela (respeitando os filtros aplicados).
* **Adicionar Contato:** Abre o formulário para cadastro manual unitário.

**Filtros e Colunas:**

* **Localize:** Busca global por nome, e-mail ou número de telefone.
* **Tags:** Filtra contatos que possuem Etiquetas específicas.
* **Carteiras:** Filtra contatos vinculados a um atendente ou departamento específico.
* **Colunas:** Permite marcar quais informações aparecerão na tabela (ex: CPF, Cidade, CEP, Bloqueado).

![](<.gitbook/assets/image (215)>)

**Ações na Tabela:**

![](<.gitbook/assets/image (216)>)

* **Balão de Mensagem (Iniciar Atendimento):** Abre o menu para escolher por qual Canal você deseja enviar uma mensagem ao cliente.
* **Olho (Espiar):** Permite visualizar as informações do perfil do contato sem abrir um ticket.
* **Lápis (Editar):** Abre o modal para alterar dados cadastrais.
* **Lixeira (Excluir):** Remove o contato permanentemente da base.

***

#### Passo a passo de uso

{% stepper %}
{% step %}
## Criar um contato manualmente

1. Clique em **+ Adicionar Contato**.
2. Preencha o **Nome** e o **Número** (obrigatório usar DDI + DDD + Número, ex: 5511999999999).
3. Adicione o e-mail, vincule a uma **Carteira** ou adicione **Tags**.
4. Se necessário, clique em **Adicionar campo** para criar campos personalizados (ex: "Data de Vencimento").
5. Clique em **Salvar**.

![](<.gitbook/assets/image (217)>)
{% endstep %}

{% step %}
## Importação massiva de contatos

1. Clique em **Importação Inteligente**.
2. Arraste seu arquivo (CSV, XLS, XLSX ou TXT) de até 30MB.
3. Siga as etapas de mapeamento de colunas para garantir que o Nome e o Telefone sejam identificados corretamente pelo sistema.
4. Ao finalizar, o sistema processará a lista e exibirá o progresso.
{% endstep %}

{% step %}
## Iniciar um atendimento pela lista

1. Localize o contato desejado.
2. Clique no ícone de **Balão (Ações)**.
3. Escolha no menu suspenso qual canal conectado será o remetente da mensagem.
4. O sistema abrirá automaticamente a Central de Atendimentos com o chat deste contato pronto para uso.

![](<.gitbook/assets/image (218)>)
{% endstep %}
{% endstepper %}

***

#### Detalhamento das Funções de Utilitários

* **Sincronizar Contatos:** Força a atualização da lista de contatos a partir do aparelho celular conectado.
* **Remover Duplicados:** Analisa a base em busca de números repetidos e unifica os cadastros.
* **Verificar 9º Dígito:** Ajusta automaticamente números brasileiros que estão sem o dígito 9 ou que o possuem de forma incorreta.
