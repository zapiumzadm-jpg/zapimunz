# Dados Internos

Acesso as variáveis de ambiente

**Disponível para o perfil: Superadministrador**

A seção de Informações do Sistema permite ao SuperAdmin visualizar dados técnicos estruturais e variáveis de ambiente que compõem a instância atual do Z-PRO. Esta página é fundamental para diagnósticos técnicos, verificação de versões e suporte especializado.

As informações são extraídas diretamente dos arquivos de configuração do servidor e do arquivo `package.json` da aplicação.

![](<.gitbook/assets/image (323)>)

## Visualizando Dados Técnicos

Para acessar estas informações, navegue até o menu de administração e selecione a opção SISTEMA - Dados Internos.

![](<.gitbook/assets/image (324)>)

As principais funcionalidades desta tela são:

* **Cópia Rápida:** Ao lado de cada valor, existe um ícone de cópia para facilitar o envio de informações ao suporte técnico;
* **Atualização:** O botão "Atualizar" no canto superior direito permite recarregar as variáveis sem a necessidade de atualizar a página inteira do navegador.

## Variáveis de Ambiente

Neste bloco, são listadas as variáveis globais que definem o comportamento do ecossistema Z-PRO:

* `FRONTEND_URL`: Indica o endereço de URL da interface do usuário;
* `NODE_ENV`: Define o ambiente de execução do sistema (ex: production, development);
* `BACKEND_URL`: Indica o endereço de URL da API e processamento de dados.

## Dados do Package.json

Este bloco detalha informações específicas do código-fonte e metadados da aplicação:

* `name`: Nome técnico do pacote da aplicação (ex: zprobackend);
* `version`: Versão atual do sistema instalada. É essencial verificar este campo para garantir que o sistema esteja atualizado;
* `description`: Descrição breve da finalidade do módulo consultado.

{% hint style="info" %}
**Diagnóstico:** Utilize os dados desta página sempre que precisar relatar uma instabilidade ou comportamento inesperado ao suporte técnico.
{% endhint %}
