# Sistema

Esta seção reúne todas as documentações sobre as tarefas de administração, manutenção e configuração técnica da sua instância Z-PRO.

**Disponível para o perfil: Superadministrador**

Esta seção reúne as ferramentas de operação e manutenção técnica da instância. Use-a para monitorar a saúde do sistema, executar tarefas administrativas, fazer backups e gerenciar armazenamento e logs.

![](<.gitbook/assets/image (28)>)

***

### Operação

Ferramentas para monitorar e operar a instância em tempo real.

#### [Monitor](monitor.md)

Visão em tempo real do estado dos serviços da instância — consumo de recursos, processos ativos e alertas de falha.

#### [Terminal](terminal.md)

Acesso ao terminal do servidor diretamente pelo painel Superadmin. Permite executar comandos sem precisar de acesso SSH externo.

#### [Backup](backup.md)

Criação e restauração de backups da instância Z-PRO. Essencial antes de atualizações e migrações.

#### [Migração de Tenants](migracao-de-tenants.md)

Transferência de tenants entre instâncias Z-PRO — útil para reorganizar infraestrutura ou mover clientes para um servidor dedicado.

***

### Dados e Configuração

Gestão de armazenamento, cache e rastreabilidade de ações administrativas.

#### [Dados Internos](dados-internos.md)

Gerenciamento do banco de dados Redis e limpeza de cache da instância. Use quando a plataforma apresentar comportamento inconsistente ou após atualizações.

#### [Storage S3](storage-s3.md)

Configuração do armazenamento externo de mídia via Amazon S3 ou serviços compatíveis. Recomendado para instâncias com alto volume de arquivos e mídias.

#### [Log de Auditoria](log-de-auditoria.md)

Histórico de ações administrativas realizadas na instância — quem fez o quê e quando. Útil para rastrear alterações e investigar incidentes.
