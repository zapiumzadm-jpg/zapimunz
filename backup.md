# Backup

**Disponível para o perfil: Superadministrador**

A página de Backup no painel SuperAdmin do Z-PRO é a ferramenta central para a gestão de segurança de dados. Ela permite que o administrador realize cópias de segurança manuais, configure rotinas automáticas e gerencie o armazenamento para garantir a integridade das informações de todos os tenants (empresas).

![](<.gitbook/assets/image (308)>)

## 1. Visão Geral do Armazenamento

No topo da página, o sistema apresenta indicadores em tempo real sobre o estado geral dos backups:

* **Total de backups:** Quantidade total de arquivos de segurança armazenados;
* **Tamanho total:** Espaço em disco ocupado por todos os backups no servidor;
* **Último backup:** Data e hora da última rotina de segurança executada com sucesso.

## 2. Criando Backups

O sistema permite a geração de cópias de segurança de duas formas:

### Backup Geral

Ao clicar no botão "Backup Geral" (localizado no canto superior direito), o sistema iniciará um processo de cópia de toda a estrutura do banco de dados e arquivos globais.

### Backup por Empresa

Para realizar a cópia de segurança de um cliente específico:

{% stepper %}
{% step %}
## Selecione o tenant

No campo "Backup por Empresa", selecione o tenant desejado na lista suspensa.
{% endstep %}

{% step %}
## Faça o backup

Clique no botão "Fazer backup".
{% endstep %}
{% endstepper %}

{% hint style="info" %}
O backup inclui integralmente o banco de dados e os arquivos (anexos e mídias) pertencentes ao tenant selecionado.
{% endhint %}

## 3. Configuração de Backup por Empresa

Esta seção é utilizada para definir parâmetros específicos de automação:

* **Selecionar Empresa:** Escolha o tenant para aplicar ou editar uma regra;
* **Nova configuração:** Define a frequência da rotina automática (diária, semanal, etc);
* **Recriar padrão:** Restaura as configurações de backup para os parâmetros originais do sistema.

## 4. Gerenciando Backups Existentes

Na listagem de Configuração de todas as empresas, o administrador pode monitorar o status de cada tenant.

* **Detalhes:** Clique para visualizar informações completas de um arquivo específico;
* **Restauração:** Ao clicar em "Restaurar", o sistema aplicará o arquivo de backup ao tenant correspondente.

{% hint style="warning" %}
**Atenção:** A restauração sobrescreve os dados atuais. Recomenda-se realizar um backup manual antes de iniciar qualquer processo de restauração.
{% endhint %}

## 5. Manutenção e Limpeza

Para garantir a performance do servidor e evitar o preenchimento total do disco, utilize a seção Limpar backups antigos:

* **Por Empresa:** Selecione um tenant e clique em "Limpar backups desta empresa" para remover arquivos históricos específicos;
* **Global:** O botão "Limpar backups de todas as empresas" remove todos os arquivos de segurança armazenados no servidor.

{% hint style="warning" %}
**Importante:** A limpeza de backups é uma ação irreversível. Certifique-se de que não há necessidade de restaurar dados antigos antes de prosseguir com a exclusão.
{% endhint %}
