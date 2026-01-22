## 1️⃣ Visão Geral

Este runbook descreve o processo de sincronização de arquivos entre dois servidores FreeBSD, utilizando rsync daemon, com:
- Separação clara entre Server Principal (Origem) e Server Secundário (Destino)
- Backup automático de arquivos deletados
- Compactação dos backups
- Política de retenção
- Agendamento via cron
- Monitoramento via Zabbix
- Procedimentos de restore
- Troubleshooting dos erros mais comuns
O modelo aqui documentado é testado em produção e segue boas práticas operacionais. Estarei utilizando o Vi para editar. \
O parth dos arquivos podem mudar.

## 2️⃣ Arquitetura
### Definições

- Server Principal
Servidor que possui os dados originais e disponibiliza os arquivos via rsync daemon.

- Server Secundário
Servidor que recebe a sincronização, mantém cópia local, backups de deletados e logs.

Fluxo de Dados
```pgsql
Server Principal
 (rsync daemon)
        |
        | rsync://HOST::MODULO
        v
Server Secundário
 ├── www/        (dados sincronizados)
 ├── delete/     (backups de arquivos removidos)
 ├── zip/        (backups compactados)
 └── logs/       (logs de execução)
```
## 3️⃣ Instalação do Rsync (Server Principal e Secundário)
Executar em ambos os servidores

### Instalação via Ports
```sh
cd /usr/ports/net/rsync/ && make BATCH=yes DISABLE_VULNERABILITIES=yes FORCE_PKG_REGISTER=yes install
```
## 4️⃣ Configuração do Rsync Daemon – Server Principal
### vi /usr/local/etc/rsync/rsyncd.conf