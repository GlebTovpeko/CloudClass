# Узел №4 — Reserve Node / резервирование / мониторинг


## 1. Назначение

VM4 (`debian4`) — дополнительный резервный узел. В исходном задании четвёртый ноутбук опционален: он может стать вторым гипервизором, дополнительным VDI, резервным мониторингом или узлом восстановления. В поздней виртуальной архитектуре выбрана облегчённая роль Debian 12: NFS-клиент, мониторинг через Node Exporter, резервное копирование конфигураций и потенциальная площадка для восстановления сервисов.

VM4 не является автоматически полноценным HA-кластером. Если все четыре ВМ находятся на одном QEMU/KVM-хосте, отказ физического хоста затрагивает все. Хранение копии в том же ZFS/NFS на VM1 не является независимым резервированием. Для реального резервирования нужен собственный диск/отдельный сервер и проверяемое восстановление.

## 2. Установка и ресурсы

- Debian 12 minimal + SSH server, без GUI.
- Пример 1–2 vCPU, 1–2 ГБ RAM; диск 16–20 ГБ под ОС. При создании независимой копии добавить отдельный диск достаточной ёмкости.
- NIC VirtIO в `cloudclass-lan`.
- Статический IP 10.0.10.4/24, gateway 10.0.10.1.

`/etc/network/interfaces` (проверить фактическое имя адаптера):

```ini
source /etc/network/interfaces.d/*
auto lo
iface lo inet loopback

auto ens18
iface ens18 inet static
    address 10.0.10.4/24
    gateway 10.0.10.1
    dns-nameservers 77.88.8.88 77.88.8.2
```

Применить из локальной консоли, проверить:

```bash
sudo systemctl restart networking
ip -br a
ip route
ping -c 2 10.0.10.1
ping -c 2 10.0.10.2
ping -c 2 10.0.10.3
ping -c 2 10.0.40.1
ping -c 2 1.1.1.1
getent hosts deb.debian.org
```

На хосте `virsh domiflist ИМЯ_VM4` и `bridge link show master virbr-cloud` помогают убедиться, что интерфейс подключён к нужному мосту. В переписке отсутствие связности VM3 и VM4 связывалось с неправильной привязкой NIC; после исправления пользователь сообщил об успехе. VM4 не требует собственного веб-интерфейса в базовой роли; доступ через SSH и Grafana на VM3.

## 3. Пакеты и службы

```bash
sudo apt update
sudo apt install openssh-server nfs-common prometheus-node-exporter curl \
  htop netcat-openbsd rsync cron
sudo systemctl enable --now ssh prometheus-node-exporter cron
```

SSH используется для администрирования и передачи конфигов. Ограничить доступ доверенной сетью и SSH-ключами. Не публиковать private keys. Node Exporter слушает 9100, cron используется для запланированных копий.

## 4. Подключение NFS VM1

Хранилище резервных копий: `10.0.40.1:/tank/backups`. В поздней инструкции использовалась точка `/mnt/cloudclass-backups`. В безопасном базовом варианте VM4 монтирует её read-only для чтения/восстановления. Если VM4 должна писать конфиги на NFS, на VM1 предоставить отдельный каталог/экспорт с ограниченной записью; не открывать всем доступ ко всем архивам.

```bash
sudo mkdir -p /mnt/cloudclass-backups
sudo mount -t nfs -o ro,vers=4 10.0.40.1:/tank/backups /mnt/cloudclass-backups
findmnt /mnt/cloudclass-backups
df -h /mnt/cloudclass-backups
ls -lah /mnt/cloudclass-backups
```

После проверки добавить в `/etc/fstab`:

```fstab
10.0.40.1:/tank/backups /mnt/cloudclass-backups nfs ro,hard,_netdev,nofail,x-systemd.automount,vers=4 0 0
```

```bash
sudo systemctl daemon-reload
# Если каталог уже смонтирован вручную, сначала завершить работу с ним.
sudo mount -a
findmnt /mnt/cloudclass-backups
```

`hard` предпочтительнее для надёжной работы NFS; при недоступности сервера операция может ожидать его восстановления. `nofail` и automount помогают не блокировать загрузку ОС. В старом варианте использовались `soft,timeo=30,rw`, однако soft-mount может возвращать ошибки и создавать риски целостности при записи. Проверить права на VM1 (`exportfs -v`) и доступ к TCP 2049. Не писать в обычную директорию вместо ожидаемого NFS, если mount не поднялся.

## 5. Резервное копирование локальной конфигурации

В исходном скрипте `backup-configs.sh` копировались `/etc/network/interfaces` и `/etc/fstab` в `/mnt/cloudclass-backups/vm4-daily`. Это сохраняет конфигурацию централизованно, но не защищает от отказа VM1. Ниже безопасная адаптация: хранить локальную копию VM4, затем при необходимости передавать её на отдельное хранилище. Каталог должен находиться на независимом носителе для защиты от физического отказа.

`/usr/local/bin/backup-configs.sh`:

```bash
#!/bin/sh
set -eu
umask 077
STAMP=$(date +%Y%m%d-%H%M%S)
DEST=/var/backups/cloudclass/vm4
mkdir -p "$DEST"
TMP=$(mktemp -d "$DEST/.partial.XXXXXX")
trap 'rm -rf -- "$TMP"' EXIT HUP INT TERM
cp -a /etc/network/interfaces "$TMP/interfaces"
cp -a /etc/fstab "$TMP/fstab"
if [ -d /etc/network/interfaces.d ]; then
    cp -a /etc/network/interfaces.d "$TMP/"
fi
hostname > "$TMP/hostname.txt"
ip -br a > "$TMP/ip-addresses.txt"
ip route > "$TMP/routes.txt"
ARCHIVE="$DEST/config-$STAMP.tar.gz"
tar -C "$TMP" -czf "$ARCHIVE.tmp" .
mv -- "$ARCHIVE.tmp" "$ARCHIVE"
logger -t cloudclass-backup "Created VM4 config archive $ARCHIVE"
```

```bash
sudo chmod 750 /usr/local/bin/backup-configs.sh
sudo /usr/local/bin/backup-configs.sh
sudo ls -lh /var/backups/cloudclass/vm4
```

Проверить содержимое `tar -tzf /var/backups/cloudclass/vm4/config-ИМЯ.tar.gz`. Не восстанавливать сетевые конфиги поверх действующих без проверки и доступа к консоли. Хранить архивы с ограниченными правами, согласовать retention (например, последние 7–14 ежедневных копий). В примере не автоматизировано удаление архивов, чтобы не удалять пользовательские данные без явной политики.

Планировщик `/etc/cron.d/cloudclass-backup`:

```cron
0 3 * * * root /usr/local/bin/backup-configs.sh
```

```bash
sudo systemctl status cron --no-pager
journalctl -t cloudclass-backup --no-pager
```

## 6. Копии архивов Proxmox на отдельном диске (расширение)

Если VM4 предназначена для независимой копии, подготовить выделенное хранилище `/srv/cloudclass-replica`, проверить, что оно смонтировано на другом устройстве, и ёмкость достаточна. На одном физическом хосте отдельный виртуальный диск всё равно не является защитой от его аппаратного отказа. Следующий сценарий — рекомендуемое расширение, не подтверждённый этап исходной работы.

Пример скрипта `/usr/local/bin/replicate-vzdump.sh` (копирует законченные архивы, не удаляет исходные):

```bash
#!/bin/sh
set -eu
SRC=/mnt/cloudclass-backups
DEST=/srv/cloudclass-replica
# Чтение триггерит systemd automount при необходимости.
ls "$SRC" >/dev/null
mountpoint -q "$SRC" || { echo 'NFS not mounted' >&2; exit 1; }
mountpoint -q "$DEST" || { echo 'Replica disk not mounted' >&2; exit 1; }
mkdir -p "$DEST/vzdump"
rsync -a --partial-dir=.rsync-partial --include='*/' \
  --include='*.vma.zst' --include='*.tar.zst' --include='*.log' \
  --exclude='*' "$SRC/" "$DEST/vzdump/"
```

Запускать после завершения заданий vzdump, не одновременно с записью архивов. Для иных форматов добавить подходящие расширения. Сверить хэши архива после копирования, проверить свободное место. Не применять `--delete` без отдельной согласованной политики. Для действительно независимого хранилища переместить копию на другой физический носитель.

```bash
sudo chmod 750 /usr/local/bin/replicate-vzdump.sh
sudo /usr/local/bin/replicate-vzdump.sh
sudo du -sh /srv/cloudclass-replica
```

## 7. Мониторинг

```bash
sudo systemctl enable --now prometheus-node-exporter
systemctl status prometheus-node-exporter --no-pager
ss -ltnp | grep 9100
curl -fsS http://127.0.0.1:9100/metrics | head
```

На VM3 в `prometheus.yml` присутствует цель:

```yaml
- job_name: vm4-reserve
  static_configs:
    - targets: ['10.0.10.4:9100']
      labels:
        role: backup
```

Проверить `http://10.0.10.3:9090/targets`; статус UP; в Grafana выбрать instance VM4. Для соединений с 9100 разрешить только мониторинг/доверенную сеть. Node Exporter — источник метрик, а не резервный экземпляр Prometheus. Для резервного мониторинга требуется отдельно развернуть Prometheus/Grafana, обеспечить их настройки и storage; это дополнительная роль.

## 8. Восстановление при сбое других узлов

- VM2: использовать архив vzdump на NFS/независимой копии, восстановить в доступном Proxmox с новым VM ID. Для второго Proxmox необходима его установка и подходящее железо, либо отдельный nested-хост.
- VM3: при наличии Docker на резервном узле и резервных конфигов восстановить Compose, секреты и необходимые volumes. Назначить другой IP или изменить маршруты/адрес портала по плану аварийного переключения. Не запускать одновременно два узла с одинаковым IP.
- VM1: восстановление требует сетевых конфигов, резервных данных и настройки ZFS/NFS. Снимки внутри потерянного пула недоступны при полном отказе диска.

Для теста восстановления выбрать одноразовую ВМ и тестовые данные, записать время восстановления и выявленные ограничения. Переключение HAProxy не означает перенос существующего сеанса. Автоматический failover на VM4 не реализован одним лишь NFS mount и Node Exporter.

## 9. Диагностика

| Симптом | Действия |
|---|---|
| Нет связи с VM1/VM3 | Проверить static IP, маску, gateway, NIC в cloudclass-lan, bridge link и ARP |
| NFS не монтируется | Проверить `nc -zv 10.0.40.1 2049`, exports на VM1, права и версию NFS |
| Backup пишет на системный диск вместо реплики | Проверить `findmnt` и mountpoint перед запуском |
| Node Exporter DOWN | Проверить systemctl, порт 9100 и цель на VM3 |
| cron не срабатывает | Проверить права на файл/скрипт, абсолютные пути, службу cron и журнал |
| Мало места | `df -h`, `du -sh`, согласовать ротацию, не удалять единственную резервную копию |

## 10. Демонстрация

```bash
hostname
ip -br a
ip route
findmnt -t nfs,nfs4
ls -lh /mnt/cloudclass-backups
systemctl status prometheus-node-exporter --no-pager
sudo ls -lh /var/backups/cloudclass/vm4
```

Показать NFS на VM4, доступность архивов, работу exporter через Prometheus и графики Grafana. При наличии скрипта бэкапа продемонстрировать создание/проверку архивов. Результаты реального восстановления и независимой репликации фиксировать отдельно, не считать их автоматически выполненными.
