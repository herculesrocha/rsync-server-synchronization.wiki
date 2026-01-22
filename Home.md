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
### Habilitar rsyncd no boot
```sh
vi /etc/rc.conf
```
adicionar:
```conf
rsyncd_enable="YES"
```
### Configurar rsyncd.conf
```sh
vi /usr/local/etc/rsync/rsyncd.conf
```
Conteúdo:
```ini
max connections = 2
log file = /var/log/rsync.log
timeout = 300

## Path que deve ser sincronizado
[www]
comment = Diretorios de Dominios
path = /usr/local/www/intranet.dominio.com.br/www
read only = yes
list = yes
uid = root
gid = nobody
hosts allow = IPDOHOST
```
🔒 hosts allow limita quais IPs podem acessar o módulo.

Reiniciar serviço
```sh
/usr/local/etc/rc.d/rsyncd restart
```
Validar porta
```sh
sockstat -4 -l | grep rsync
```
## 5️⃣ Configuração – Server Secundário
Habilitar rsyncd
```sh
vi /etc/rc.conf
```
Adicionar:
```conf
rsyncd_enable="YES"
```
## 6️⃣ Script de Sincronização – Server Secundário
Criar script
```sh
vi /usr/local/rsync.sh
```
### Conteúdo do Script (Comentado e auditável)
- [rsync.sh](../../rsync-server-synchronization/blob/main/scripts/rsync.sh)

### Permissões
```sh
chmod +x /usr/local/rsync.sh
```
## 7️⃣ Agendamento (Cron)
Editar crontab do sistema
```sh
vi /etc/crontab
```
### Exemplo de agendamento (execução a cada hora)
```cron
# Sistema SeuSistemas
# Minuto Hora Dia Mes DiaSemana Usuario Comando
# Rsync
00 * * * * root /bin/sh /usr/local/rsync.sh
```
### 8️⃣ Monitoramento (Zabbix)
UserParameter – Rsync
```conf
UserParameter=rsync.status,find /usr/local/www/intranet.telecall.com/logs -type f -mmin -60 | xargs tail -1 | grep total | wc -l
```
### O que é monitorado
- Execução recente do rsync
- Presença de estatísticas no log
- Falha se retorno = 0
Reiniciar agente Zabbix:
```sh
service zabbix_agentd restart
```
## 9️⃣ Restore de Arquivos
Restaurar arquivo específico
```sh
cp /usr/local/www/intranet.dominio.com.br/delete/arquivo.txt /usr/local/www/intranet.dominio.com.br/www/
```

Restaurar backup compactado
```sh
tar -jxvf del-www-20260121-0200.tar.bz2 -C /
```

## 🔟 Troubleshooting
### Erro: `Undefined symbol "locale_charset"`
Um erro comum já encontrado em produção, a causa: rsync compilado contra bibliotecas incompatíveis

Essa correção deve ser analisada para o seu abiente, pode ser que um simples install da libconv já faça o upgrade das dependências nenessárias:
```sh
pkg upgrade
pkg reinstall rsync gettext-runtime libiconv
```
### Testes úteis
```sh
rsync --dry-run -av HOST::www /tmp/teste
tail -f /var/log/rsync.log
```
