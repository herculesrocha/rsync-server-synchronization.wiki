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
O modelo aqui documentado é testado em produção e segue boas práticas operacionais.

## 2️⃣ Arquitetura
### Definições

- Server Principal
Servidor que possui os dados originais e disponibiliza os arquivos via rsync daemon.

- Server Secundário
Servidor que recebe a sincronização, mantém cópia local, backups de deletados e logs.