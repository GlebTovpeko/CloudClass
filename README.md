# Узел №1 — Debian Router / Storage / HAProxy

[К общей документации](../README.md)

## 1. Назначение

VM1 (`debian1`) — центральный шлюз проекта. Он маршрутизирует трафик между логическими подсетями, обеспечивает NAT, фильтрует доступ к сервисам, предоставляет ZFS/NFS-хранилище, балансирует RDP и экспортирует метрики. Debian 12 заменил FreeBSD из исходного задания: nftables вместо pf, tc/HTB вместо dummynet, OpenZFS вместо встроенного ZFS FreeBSD.

## 2. Установка и ресурсы

Debian 12 minimal, SSH server, standard system utilities; графическая оболочка не требуется. Пример: 2 vCPU, 2–4 ГБ RAM, системный диск 20 ГБ и отдельный диск 50 ГБ под ZFS. На физическом ноутбуке использовалось свободное пространство SSD; точное имя раздела проверяется на месте.

```bash
sudo apt update
sudo apt install openssh-server nftables iproute2 tcpdump curl netcat-openbsd \
  nfs-kernel-server nfs-common samba haproxy prometheus-node-exporter cron
ip -br a
ip route
lsblk -o NAME,SIZE,FSTYPE,MOUNTPOINTS
```

## 3. Сетевая конфигурация

Из фактического вывода пользователя: `enp1s0` — WAN, DHCP 192.168.122.218/24; `enp9s0` — LAN, четыре адреса 10.0.10.1/24, 10.0.20.1/24, 10.0.30.1/24, 10.0.40.1/24. На физической машине был один USB Ethernet `enx00e04c2247b0` с внешним статическим адресом 10.23.68.226/23 и шлюзом 10.23.68.1. Ниже — конфигурация виртуального варианта.

`/etc/network/interfaces`:

```ini
source /etc/network/interfaces.d/*
auto lo
iface lo inet loopback

auto enp1s0
iface enp1s0 inet dhcp

auto enp9s0
iface enp9s0 inet static
    address 10.0.10.1/24
    post-up ip address replace 10.0.20.1/24 dev enp9s0
    post-up ip address replace 10.0.30.1/24 dev enp9s0
    post-up ip address replace 10.0.40.1/24 dev enp9s0
```

В поздней инструкции использовались также ifupdown-алиасы `enp9s0:vdi`, `:backup`, `:storage`. Пример выше выполняет ту же адресацию через идемпотентный `ip address replace`; не нужно одновременно использовать оба способа. Шлюз по умолчанию должен приходить через WAN, не через LAN. Не управляйте интерфейсом одновременно несколькими менеджерами сети. Применять изменения из локальной консоли, чтобы не потерять SSH.

```bash
sudo systemctl restart networking
ip -br a
ip route
ping -c 2 192.168.122.1
```

## 4. Forwarding и NAT

`/etc/sysctl.d/90-cloudclass-router.conf`:

```ini
net.ipv4.ip_forward=1
```

```bash
sudo sysctl --system
sysctl net.ipv4.ip_forward
```

Маршрутизация разрешает пересылку IPv4-пакетов. Masquerade заменяет исходный адрес внутреннего клиента на текущий WAN-адрес. Conntrack сопоставляет ответ исходному соединению. Виртуальная сеть Libvirt затем выполняет свой NAT.

## 5. nftables

Вариант `/etc/nftables.conf`, адаптированный из позднего конфига к выделенному WAN/LAN. Пример ограничивает входящие соединения доверенной лабораторной сетью; перед использованием сохранить имеющийся конфиг. `flush ruleset` удаляет все действующие правила и подходит только для выделенного шлюза без других подсистем, управляющих nftables.

```nft
#!/usr/sbin/nft -f
flush ruleset

table inet filter {
    chain input {
        type filter hook input priority filter; policy drop;
        iifname "lo" accept
        ct state established,related accept
        ct state invalid drop
        ip protocol icmp accept
        iifname "enp1s0" udp sport 67 udp dport 68 accept
        iifname "enp9s0" ip saddr 10.0.10.0/24 tcp dport {22,9100} accept
        iifname "enp9s0" ip saddr 10.0.0.0/16 ip daddr 10.0.20.1 tcp dport 3389 accept
        iifname "enp9s0" ip saddr {10.0.10.2,10.0.10.4,10.0.20.0/24} ip daddr 10.0.40.1 tcp dport 2049 accept
        iifname "enp9s0" ip saddr 10.0.20.0/24 ip daddr 10.0.40.1 tcp dport 445 accept
    }
    chain forward {
        type filter hook forward priority filter; policy drop;
        ct state established,related accept
        ct state invalid drop
        iifname "enp9s0" oifname "enp1s0" ip saddr 10.0.0.0/16 accept
        iifname "enp9s0" oifname "enp9s0" ip saddr 10.0.0.0/16 ip daddr 10.0.0.0/16 accept
    }
    chain output {
        type filter hook output priority filter; policy accept;
    }
}

table ip nat {
    chain postrouting {
        type nat hook postrouting priority srcnat; policy accept;
        ip saddr 10.0.0.0/16 oifname "enp1s0" masquerade
    }
}
```

В примере оставлен разрешённый транзит между внутренними подсетями, как в позднем стенде. Он не обеспечивает строгую изоляцию зон. Для продакшена заменить его матрицей разрешённых потоков, разделить L2, ограничить SSH и GUI по адресам администратора. WAN SSH намеренно не открыт. Для IPv6 нужна отдельная политика, если используется.

```bash
sudo cp /etc/nftables.conf /root/nftables.conf.bak # до редактирования
sudo nft -c -f /etc/nftables.conf
sudo nft -f /etc/nftables.conf
sudo systemctl enable nftables
sudo nft list ruleset
```

Если используется NFSv3 или Proxmox проверяет список экспортов через RPC, потребуются TCP/UDP 111 и фиксированные порты mountd/statd/lockd в зависимости от версии. Проверить `rpcinfo -p`; открыть только необходимые порты для доверенных клиентов. Не открывать без необходимости весь диапазон 1024–65535.

## 6. Ограничение трафика tc/HTB

В физической версии создавался `/usr/local/sbin/tc-vdi.sh`, использовались классы HTB и лимит 3–5 Mbit/s. На виртуальном стенде выполнение этой настройки не подтверждено. Ниже исправленный вариант: отдельный обычный класс, чтобы не ограничивать весь исходящий трафик. Это агрегатный лимит исходящего трафика к VDI, а не лимит каждой сессии.

```bash
#!/bin/sh
set -eu
IF=enp9s0
VDI_NET=10.0.20.0/24
# Проверить подходящую пропускную способность интерфейса.
tc qdisc del dev "$IF" root 2>/dev/null || true
tc qdisc add dev "$IF" root handle 1: htb default 20
tc class add dev "$IF" parent 1: classid 1:1 htb rate 100mbit ceil 100mbit
tc class add dev "$IF" parent 1:1 classid 1:10 htb rate 3mbit ceil 5mbit
tc class add dev "$IF" parent 1:1 classid 1:20 htb rate 90mbit ceil 100mbit
tc filter add dev "$IF" parent 1: protocol ip prio 1 u32 match ip dst "$VDI_NET" flowid 1:10
```

```bash
sudo chmod +x /usr/local/sbin/tc-vdi.sh
sudo /usr/local/sbin/tc-vdi.sh
sudo tc -s qdisc show dev enp9s0
sudo tc -s class show dev enp9s0
sudo tc filter show dev enp9s0 parent 1:
```

Добавлять автозапуск в `post-up` только после успешного теста. Для ограничения клиентского RDP в обоих направлениях и отдельно на пользователя нужны дополнительные классификаторы/IFB или отдельные классы; прямой L2-трафик между узлами VM1 не увидит. В прежней конфигурации отсутствующий скрипт ломал `ifup`, а класс default 10 мог ограничивать весь трафик. Проверять счётчики под реальной нагрузкой, не только наличие qdisc.

## 7. Установка ZFS

Debian 12: пакет ZFS доступен через `contrib`. В используемом источнике APT для bookworm добавить `contrib` к `main`, при необходимости сохранить `non-free-firmware`. Если используется `.sources`, изменить `Components`, не дублировать репозитории. Затем:

```bash
sudo apt update
sudo apt install linux-headers-$(uname -r) zfs-dkms zfsutils-linux zfs-auto-snapshot
sudo modprobe zfs
zfs version
lsmod | grep zfs
```

Если пакет не найден, проверить `apt-cache policy zfsutils-linux` и источники. Если DKMS не собрал модуль, проверить совпадение заголовков и ядра, `dkms status`, Secure Boot. Предупреждение о возможной недостающей firmware USB-адаптера не всегда блокирует работу; проверять фактический сетевой интерфейс и `dmesg`.

На узле с малым RAM ограничить ARC по фактической нагрузке. Пример для VM1 с 2 ГБ RAM — лимит 512 МиБ; для физической машины с 16 ГБ ранее обсуждались 4 ГБ. Не применять 4 ГБ к ВМ с 2 ГБ RAM.

`/etc/modprobe.d/zfs.conf` (создать, если файла нет):

```ini
options zfs zfs_arc_max=536870912
```

```bash
sudo update-initramfs -u
# Перезагрузка при необходимости в согласованное окно.
cat /sys/module/zfs/parameters/zfs_arc_max
```

## 8. Пул и datasets

Внимание: `zpool create` записывает метаданные на выбранное устройство. Использовать только пустой выделенный диск; не применять к системному разделу. В виртуальной инструкции пример `/dev/vdb` — не гарантированное имя. Неразмеченное пространство само по себе в `lsblk` не отображается: используйте `parted -l` или `parted /dev/... print free`; предпочтительнее добавить отдельный виртуальный диск, а не уменьшать существующий корневой раздел.

```bash
lsblk -f
sudo zpool list
# Только если tank ещё не существует и /dev/vdb проверен как пустой:
sudo zpool create -o ashift=12 tank /dev/vdb
sudo zfs set compression=lz4 tank
sudo zfs set atime=off tank
sudo zfs create tank/iso
sudo zfs create tank/backups
sudo zfs create tank/profiles
sudo zpool status tank
sudo zfs list -o name,used,avail,mountpoint,compressratio
```

| Dataset | Назначение |
|---|---|
| tank/iso | ISO-образы и структура каталога Proxmox |
| tank/backups | Архивы vzdump и резервные конфигурации |
| tank/profiles | Пользовательские документы |

ZFS использует copy-on-write, контрольные суммы, компрессию и снапшоты. Один диск не обеспечивает зеркалирование и устойчивость к отказу SSD. `zpool status` должен показывать ONLINE, а `zfs list` — ожидаемые mountpoint. Контролировать заполнение, ARC и ошибки.

## 9. NFS

NFS предоставляет удалённым Linux-системам файловые каталоги, доступные как локальные точки монтирования. Proxmox использует его для ISO, бэкапов, при необходимости дисков ВМ. При добавлении ISO storage Proxmox создаёт `template/iso`, поэтому read-only экспорт приводил к ошибке mkdir. Разрешение записи необходимо только соответствующему административному клиенту.

Пример `/etc/exports` для доверенного стенда:

```exports
/tank/iso 10.0.10.2(rw,sync,no_subtree_check,no_root_squash)
/tank/backups 10.0.10.2(rw,sync,no_subtree_check,no_root_squash) 10.0.10.4(ro,sync,no_subtree_check,root_squash)
/tank/profiles 10.0.20.11(rw,sync,no_subtree_check,root_squash)
```

`no_root_squash` даёт root удалённого Proxmox высокий уровень доступа, поэтому ограничен одним доверенным IP. Для профилей создать пользовательские каталоги и согласовать UID/GID; не делать их общими `chmod 777`. Для VM4 запись разрешать отдельно, если требуется; предпочтительно отдельный экспорт/каталог с минимальными правами.

```bash
sudo exportfs -rav
sudo systemctl enable --now nfs-kernel-server
sudo exportfs -v
sudo ss -lntup | grep -E '2049|111'
showmount -e localhost
```

`showmount` зависит от RPC и NFSv3, поэтому для NFSv4 дополнительно выполнять реальное монтирование. На VM2:

```bash
mkdir -p /mnt/nfs-test
mount -t nfs -o vers=4 10.0.40.1:/tank/backups /mnt/nfs-test
findmnt /mnt/nfs-test
touch /mnt/nfs-test/.cloudclass-test
rm /mnt/nfs-test/.cloudclass-test
umount /mnt/nfs-test
```

## 10. Samba (совместимость с Windows)

В физической инструкции настраивалась шара `[profiles]`. Для виртуального варианта её готовность не подтверждена, поэтому приводится рекомендуемая настройка с аутентификацией. Создать локальную учётную запись `student` при отсутствии, отдельный каталог и пароль Samba:

```bash
sudo install -d -o student -g student -m 0700 /tank/profiles/student
sudo smbpasswd -a student
```

Добавить в `/etc/samba/smb.conf`:

```ini
[profiles]
    path = /tank/profiles/student
    browseable = yes
    read only = no
    guest ok = no
    valid users = student
    create mask = 0600
    directory mask = 0700
```

```bash
sudo testparm -s
sudo systemctl enable --now smbd
sudo systemctl reload smbd
```

Windows: `\\10.0.40.1\profiles`. Для нескольких пользователей создавать отдельные каталоги и права. Общие документы по NFS/SMB не равны полноценному roaming OS-профилей.

## 11. HAProxy

Зафиксированный в переписке `/etc/haproxy/haproxy.cfg`:

```haproxy
 global
    log /dev/log local0
    maxconn 4096
 defaults
    mode tcp
    timeout connect 5000ms
    timeout client 50000ms
    timeout server 50000ms
 frontend rdp_in
    bind 10.0.20.1:3389
    default_backend vdi_servers
 backend vdi_servers
    balance source
    option tcp-check
    server debian-virt 10.0.20.11:3389 check
    server win-vdi 10.0.20.12:3389 check
```

Если Windows VDI ещё не создан, временно убрать его из backend или оставить недоступным для health check. Для длительных RDP-сеансов увеличить слишком короткие idle timeout (например, до 1h) после проверки политики простоя. `balance source` использует IP клиента; при единственном guacd многие пользователи имеют одинаковый IP. Linux и Windows не взаимозаменяемы, предпочтительно отдельные backends для разных типов окружений.

```bash
sudo haproxy -c -f /etc/haproxy/haproxy.cfg
sudo systemctl enable --now haproxy
sudo ss -ltnp | grep 3389
nc -zv -w2 10.0.20.11 3389
nc -zv -w2 10.0.20.12 3389
```

В переписке HAProxy был running, но порт не слушал: проверять наличие алиаса и порядок старта. `sudo systemctl edit haproxy`:

```ini
[Unit]
Wants=network-online.target
After=network-online.target
```

```bash
sudo systemctl daemon-reload
sudo systemctl restart haproxy
journalctl -u haproxy -b --no-pager -n 50
```

Убедиться, что wait-online действительно работает с используемым сетевым менеджером. HAProxy не мигрирует активный RDP-сеанс; health check только выявляет доступность TCP-порта.

## 12. ZFS-снапшоты — бонус

В физическом варианте `zfs-auto-snapshot` создавал снимки, но systemd timers отсутствовали: пакет использует cron. В виртуальном варианте был вывод `no datasets available` при просмотре снимков. Проверить обе части:

```bash
sudo systemctl enable --now cron
ls -l /etc/cron.d/zfs-auto-snapshot /etc/cron.hourly /etc/cron.daily
zfs list tank/profiles
zfs list -t snapshot -o name,creation,used
```

Корректный ручной вызов использует метку как опцию `--label`, а не позиционный аргумент `hourly` (именно это вызывало ошибку `hourly is not a ZFS filesystem or volume`):

```bash
sudo /usr/sbin/zfs-auto-snapshot --verbose --label=hourly --keep=4 tank/profiles
sudo zfs snapshot tank/profiles@demo-$(date +%Y%m%d-%H%M%S)
zfs list -t snapshot -o name,creation,used
```

Если настраивается собственное расписание, пример `/etc/cron.d/cloudclass-snapshots`:

```cron
0 * * * * root /usr/sbin/zfs-auto-snapshot --quiet --label=hourly --keep=24 tank/profiles
15 2 * * * root /usr/sbin/zfs-auto-snapshot --quiet --label=daily --keep=7 tank/profiles
```

Не дублировать пакетные задачи с теми же метками. Снапшоты занимают место изменённых/удалённых блоков, а не полную копию dataset. Проверка:

```bash
zfs get usedbysnapshots tank/profiles
zpool list
zfs list -t snapshot -o name,used,refer
```

Безопасная демонстрация восстановления: создать тестовый файл, сделать снимок, изменить файл, скопировать старую версию из `/tank/profiles/.zfs/snapshot/ИМЯ_СНИМКА/`. `zfs rollback` откатывает весь dataset и уничтожает последующие изменения; не применять к рабочим данным без отдельной копии и подтверждения.

## 13. Node Exporter

```bash
sudo systemctl enable --now prometheus-node-exporter
systemctl status prometheus-node-exporter --no-pager
curl -fsS http://127.0.0.1:9100/metrics | head
```

На VM3 добавить цель `10.0.10.1:9100`. Метрики CPU, RAM, filesystem, сеть доступны через exporter; специфические метрики ZFS зависят от сборки и collector, проверить `curl ... | grep '^node_zfs'`.

## 14. Диагностика и демонстрация

```bash
ip -br a; ip route
sysctl net.ipv4.ip_forward
sudo nft list ruleset
zpool status; zfs list; zfs list -t snapshot
sudo exportfs -v
sudo ss -lntup
systemctl status haproxy --no-pager
nc -zv -w2 10.0.20.11 3389
```

| Проблема | Проверка и решение |
|---|---|
| IP пропадает | Проверить имя/MAC интерфейса, ifupdown, конфликт менеджеров; использовать постоянное имя или привязку к MAC |
| `RTNETLINK answers: File exists` | Дублирующиеся адреса/маршруты; заменить `ip addr add` на `replace`, устранить дубли, применять из консоли |
| `tc-vdi.sh` не найден | Создать скрипт, права на запуск; не вызывать отсутствующий файл из post-up |
| NFS not online | Проверить маршрут, exportfs, права, RPC/NFSv4 и firewall |
| HAProxy не слушает | Проверить IP bind, `haproxy -c`, порядок старта, журнал |
| `Connection refused` от VDI | Проверить `ss` и xrdp/TermService внутри гостя |
| Снапшотов нет | Проверить dataset, cron, правильный `--label` и журнал |

Подтверждённые имена и адреса относятся к виртуальной конфигурации из переписки. Остальные команды — воспроизводимый план настройки с улучшениями безопасности; выполнение всех пунктов на текущем стенде не подтверждено.
