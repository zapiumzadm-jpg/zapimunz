# Procedimento Padrão de Atualização

Como atualizar o Z-PRO: atualização automática via script ou manual via terminal. Diferença entre versão Homolog e Hotfix e quando usar cada uma.

Manter o Z-PRO atualizado garante segurança, estabilidade e acesso às novas funcionalidades. Este guia cobre os dois métodos disponíveis: atualização automática (recomendada para a maioria) e atualização manual (para ambientes com customizações).

Antes de iniciar, leia as notas da nova versão no Changelog para verificar se há **Breaking Changes** ou ações manuais necessárias.

[Changelog (4.0.x última versão)](changelog-4.0.x-ultima-versao.md)

## Versões disponíveis para download

O Z-PRO é distribuído em duas versões:

| Versão      | Para quem                          | Quando usar                                                                                                            |
| ----------- | ---------------------------------- | ---------------------------------------------------------------------------------------------------------------------- |
| **Homolog** | Operação padrão                    | Versão estável, recomendada para a maioria das instalações. Passou pela homologação antes do lançamento                |
| **Hotfix**  | Quem precisa de correções recentes | Contém correções e melhorias lançadas nos últimos dias. Mais recente que a Homolog, mas com ciclo de testes mais curto |

Os pacotes de download estão disponíveis na área de membros:

[**Portal do assinante → Módulo de Instalação**](https://portal.zdg.com.br/)

{% hint style="warning" %}
O pacote de instalação/atualização (`zpro_passaporte_shell`) é de uso exclusivo do assinante. É proibido compartilhá-lo em grupos ou com terceiros.
{% endhint %}

{% stepper %}
{% step %}
## Backup

**Faça um snapshot do servidor antes de continuar.**

Acesse o painel do seu provedor de VPS e crie um snapshot completo do servidor. Essa é a única garantia de reverter o sistema ao estado anterior em caso de falha durante a atualização. Não prossiga sem um backup recente.
{% endstep %}
{% endstepper %}

## Método 1 — Atualização automática via terminal

Recomendado para a maioria das instalações. Um script cuida de todo o processo automaticamente.

O vídeo completo desta aula está disponível no [portal do assinante](https://portal.zdg.com.br/270021-sistema-zpro/5179468-atualizacao-automatica-via-terminal).

### Pré-requisitos

1. Faça o download do pacote da versão desejada (Homolog ou Hotfix) na área de membros.
2. Descompacte o arquivo `.zip` no seu computador.

{% stepper %}
{% step %}
## Upload e substituição dos arquivos

1. Conecte-se ao servidor via **SFTP** (usando Bitvise ou outro cliente).
2. Envie a pasta `zpro_passaporte_shell` descompactada para o diretório `/root` do servidor.
3. **Substitua completamente** a pasta antiga e todos os seus arquivos.
{% endstep %}

{% step %}
## Execute o atualizador via SSH

Conecte-se ao servidor via SSH e execute os comandos em ordem:

```bash
sudo chmod +x ./zpro_passaporte_shell/zpro 
cd ./zpro_passaporte_shell 
sudo ./zpro
```

No menu interativo que aparecer, pressione `2` + `Enter` para selecionar **"Atualizar instância primária"**.

O script executará o processo completo de atualização. Ao final, o terminal confirmará a conclusão e o sistema estará na versão mais recente.
{% endstep %}
{% endstepper %}

## Método 2 — Atualização manual via terminal

Para usuários com instalações customizadas ou que realizaram a instalação com parâmetros diferentes do auto-instalador padrão.

{% hint style="warning" %}
**Faça o snapshot antes de iniciar** (ver Passo 1). A atualização manual envolve substituição de arquivos e alterações no banco de dados — sem backup, não há como reverter em caso de erro.
{% endhint %}

O vídeo completo desta aula está disponível no [portal do assinante](https://portal.zdg.com.br/270021-sistema-zpro/5179469-atualizacao-manual-via-terminal-v4).

{% stepper %}
{% step %}
## Acesso e preparação do ambiente

Acesse o servidor via SSH com o usuário da aplicação (geralmente `deployzdg`) e navegue até o diretório raiz da instalação do Z-PRO.
{% endstep %}

{% step %}
## Upload e substituição do frontend

1. Faça upload do pacote de atualização (`update.zip`) para a raiz da instalação.
2. Renomeie a pasta do frontend atual para preservar o backup local:

```bash
mv frontend frontend_old
```

3. Extraia o novo pacote:

```bash
unzip update.zip
```
{% endstep %}

{% step %}
## Configuração do novo frontend (Next.js)

1. Acesse o novo diretório do frontend.
2. Identifique a porta de execução no arquivo `server.js`.
3. Crie o arquivo de variáveis de ambiente:

```bash
cp .env.example .env.local
```

4. Edite `.env.local` e configure a URL da API, a porta identificada e demais variáveis necessárias.
{% endstep %}

{% step %}
## Build do frontend

```bash
npm install 
npm run build
```

{% hint style="warning" %}
O `npm run build` exige processamento intenso. Verifique se a VPS tem RAM e swap adequados — memória insuficiente pode interromper o build por travamento.
{% endhint %}
{% endstep %}

{% step %}
## Atualização dos serviços no PM2

```bash
pm2 list
```

1. Identifique e remova o processo do frontend antigo (Vue):

```bash
pm2 delete [nome_ou_id_do_processo_antigo]
```

2. Inicie o novo frontend conforme as diretrizes da nova versão.
3. Salve as configurações:

```bash
pm2 save
```
{% endstep %}

{% step %}
## Atualização do backend e banco de dados

1. Acesse o diretório do backend.
2. Instale as dependências:

```bash
npm install
```

3. Execute as migrações e seeders do banco de dados:

```bash
npx sequelize db:migrate 
npx sequelize db:seed:all
```

4. Reinicie o backend:

```bash
pm2 restart [nome_ou_id_do_backend]
```
{% endstep %}

{% step %}
## Validação e limpeza

1. Acesse o painel pelo navegador e verifique:
   * A nova interface carregou corretamente.
   * Os canais estão respondendo.
2. Após confirmar o pleno funcionamento, remova os arquivos temporários:

```bash
rm update.zip 
rm -rf frontend_old
```
{% endstep %}
{% endstepper %}
