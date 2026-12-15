# Узел №2 — Proxmox VE / виртуальные рабочие столы


## 1. Назначение

Узел №2 — гипервизор Proxmox VE. Управляет виртуальными машинами через веб-интерфейс и CLI, предоставляет вычислительные ресурсы для Linux и Windows VDI, подключается к сетевому хранилищу узла №1. В виртуальном варианте сам Proxmox запущен как VM2 на QEMU/KVM, а рабочие столы являются вложенными гостями. Применяется аппаратная вложенная виртуализация; VM2 не является отдельным физическим сервером.

## 2. Требования и установка

- Исходный проект: Proxmox VE 8, ноутбук с 16 ГБ RAM и 512 ГБ SSD.
- В виртуальном варианте: CPU `host-passthrough`, доступ к VT-x/AMD-V, virtio NIC в `cloudclass-lan`, достаточная память для Proxmox и гостей. Практическая рекомендация — 8–12 ГБ VM2 при нескольких гостях; при ограниченной RAM запускать их по очереди.
- ISO Proxmox скачать с официального сайта. Debian внутри Proxmox используется как основа гипервизора; отдельная установка GUI не нужна.
- На установщике указать hostname, пароль администратора и статический IP. Не публиковать пароль в Git.

Проверка на хосте и VM2:

```bash
# Хост: проверить nested virtualization (выбрать соответствующий CPU)
cat /sys/module/kvm_intel/parameters/nested
cat /sys/module/kvm_amd/parameters/nested
# VM2:
pveversion -v
lscpu | grep -i virtualization
ls -l /dev/kvm
free -h
lsblk
```

При отсутствии KVM проверить настройки CPU VM2, модули внешнего хоста и аппаратную поддержку. Не отключать аппаратную виртуализацию, рассчитывая на полноценную производительность программной эмуляции.

## 3. Сеть Proxmox

| Параметр | Значение |
|---|---|
| IP управления | 10.0.10.2/24 |
| Default gateway | 10.0.10.1 |
| DNS | 77.88.8.88 и 77.88.8.2 (использовались в переписке; можно заменить доступным DNS) |
| Linux Bridge | vmbr0 |
| Физический/виртуальный uplink | определить через `ip -br link`; в примерах ens18 |
| Сеть внешнего гипервизора | cloudclass-lan |

`/etc/network/interfaces`:

```ini
auto lo
iface lo inet loopback

iface ens18 inet manual

auto vmbr0
iface vmbr0 inet static
    address 10.0.10.2/24
    gateway 10.0.10.1
    bridge-ports ens18
    bridge-stp off
    bridge-fd 0

source /etc/network/interfaces.d/*
```

Вместо `ens18` указать фактическое имя адаптера. IP назначается мосту, а не одновременно мосту и его порту. DNS настроить через Node → System → DNS или действующий механизм `/etc/resolv.conf`. В исходном задании упоминались vmbr0/vmbr1; в итоговой схеме без VLAN достаточно vmbr0. Вторая независимая сеть потребует отдельного интерфейса или VLAN/trunk и маршрутов.

```bash
ip -br link
ip -br addr
bridge link
ip route
# Из локальной консоли, после проверки конфигурации:
ifreload -a
ping -c 2 10.0.10.1
ping -c 2 10.0.40.1
ping -c 2 1.1.1.1
getent hosts deb.debian.org
```

На физическом стенде наблюдался внешний адрес 10.23.69.253 при наличии правильного статического IP: проверить внешний DHCP, дублирующие настройки и привязку vmbr0 к физическому порту. В виртуальной версии VM2 должна быть подключена к cloudclass-lan, а не к default. Не отключать рабочую сеть по SSH без доступа к консоли.

## 4. Веб-интерфейс и доступ

Адрес: `https://10.0.10.2:8006/`. Вход через учётную запись Proxmox/PAM, заданную при установке.

```bash
systemctl status pveproxy pvedaemon --no-pager
ss -ltnp | grep 8006
curl -k -sS -o /dev/null -w '%{http_code}\n' https://127.0.0.1:8006/
```

С хоста:

```bash
ping -c 2 10.0.10.2
nc -zv -w2 10.0.10.2 8006
curl -k -sS https://10.0.10.2:8006/ | head
```

В журнале проекта запрос HEAD (`curl -I`) возвращал `501 method 'HEAD' not available`, а TCP-соединение устанавливалось. Это не доказательство недоступности GUI: использовать GET. Если браузер не открывает страницу при успешном TCP/GET, проверить HTTPS, сертификат, прокси, расширения и маршрутизацию браузера. Доверять только проверенному сертификату лабораторного сервера; `curl -k` — лишь временная диагностика. Если pveproxy отсутствует, проверить, установлен ли полный Proxmox VE, а не обычный Debian.

## 5. NFS-хранилища

Сервер — VM1, адрес 10.0.40.1. Доступные datasets: `/tank/iso`, `/tank/backups`, `/tank/profiles`. `nfs-common` предоставляет клиентские утилиты.

```bash
apt update
apt install nfs-common prometheus-node-exporter
pvesm scan nfs 10.0.40.1
```

Если сканирование не работает из-за RPC, проверить экспорт на VM1 и использовать NFSv4 при поддержке. В GUI: Datacenter → Storage → Add → NFS. Пример команд (не создавать повторно существующий ID):

```bash
pvesm add nfs nfs-iso --server 10.0.40.1 --export /tank/iso --content iso --options vers=4
pvesm add nfs nfs-backups --server 10.0.40.1 --export /tank/backups --content backup --options vers=4
pvesm status
findmnt -t nfs,nfs4
ls -la /mnt/pve/nfs-iso /mnt/pve/nfs-backups
```

Хранилище `nfs-backups` предназначено для архивов. Для рабочих дисков использовать `local-lvm` или отдельное storage с content `images`; в прежнем варианте обсуждалось использование NFS для дисков, но смешивать архивы и активные диски без расчёта ёмкости не рекомендуется. NFS в Proxmox — каталог на удалённом сервере; данные физически находятся на ZFS VM1.

Проблемы из переписки:

- `storage 'nfs-backups' is not online (500)` — проверить NFS-сервер, адрес, маршруты, firewall, версии NFS и права.
- `Read-only file system` при создании `/mnt/pve/nfs-iso/template` — Proxmox должен создать служебные каталоги. Разрешить `rw` для VM2 в `/etc/exports` на VM1, повторно экспортировать и проверить.

Диагностика:

```bash
ping -c 2 10.0.40.1
nc -zv 10.0.40.1 2049
showmount -e 10.0.40.1
mkdir -p /mnt/nfs-test
mount -t nfs -o vers=4 10.0.40.1:/tank/backups /mnt/nfs-test
findmnt /mnt/nfs-test
umount /mnt/nfs-test
```

`showmount` зависит от mountd; отказ команды при рабочем NFSv4 не обязательно означает отказ NFS. Согласовать точный путь экспорта и версию с конфигурацией VM1.

## 6. Загрузка ISO

В веб-интерфейсе выбрать узел Proxmox → `nfs-iso` (или `local`) → ISO Images → Upload → выбрать ISO и дождаться завершения. При загрузке с официального зеркала можно использовать Download from URL, если эта функция доступна. Проверить свободное место и наличие файла. Образы не хранятся в Git.

## 7. Linux VDI (Debian 12 / XFCE / XRDP)

Первоначально планировались Ubuntu + X2Go, затем был выбран Debian с XRDP, совместимым с RDP-подключениями Guacamole. В переписке также обсуждался KDE, но XFCE предпочтителен для ограниченной памяти.

### 7.1. Параметры гостя

| Параметр | Значение |
|---|---|
| VM ID | например 201 (в переписке также встречался ID 100; проверить `qm list`) |
| Name | linux-vdi / debian-virt |
| ISO | Debian 12 netinst |
| BIOS | SeaBIOS для выбранной простой схемы |
| Machine | стандартная совместимая модель; не менять после установки без необходимости |
| Display | Standard VGA |
| CPU | 2 cores, type host |
| RAM | 2–4 ГБ по доступности; при установке 4 ГБ, если VM2 располагает памятью |
| Disk | 24–32 ГБ, SCSI + VirtIO SCSI |
| Network | VirtIO, bridge vmbr0, без VLAN tag |
| Guest Agent | enabled, затем установить пакет в госте |

Через GUI: Create VM → General → OS → System → Disks → CPU → Memory → Network → Confirm. Для установки выбрать XFCE и SSH server либо минимальную систему и установить GUI отдельно.

Пример CLI (ID, storage и имя ISO проверить):

```bash
qm create 201 --name linux-vdi --memory 3072 --cores 2 --cpu host \
  --bios seabios --vga std --scsihw virtio-scsi-pci \
  --scsi0 local-lvm:32 --net0 virtio,bridge=vmbr0 --agent enabled=1
qm set 201 --ide2 nfs-iso:iso/debian-12-netinst.iso,media=cdrom
qm set 201 --boot order='ide2;scsi0'
qm start 201
```

После установки отсоединить ISO и загрузиться с диска:

```bash
qm set 201 --ide2 none,media=cdrom
qm set 201 --boot order=scsi0
```

### 7.2. Сеть внутри Linux VDI

`/etc/network/interfaces` (имя интерфейса проверить):

```ini
auto lo
iface lo inet loopback

auto ens18
iface ens18 inet static
    address 10.0.20.11/24
    gateway 10.0.20.1
    dns-nameservers 77.88.8.88 77.88.8.2
```

```bash
ip -br a
ip route
ping -c 2 10.0.20.1
ping -c 2 1.1.1.1
getent hosts deb.debian.org
```

Если `apt update` не разрешает имена, проверить DNS, gateway и NAT на VM1 отдельно. Не назначать одинаковый адрес нескольким клонам.

### 7.3. Графическая среда и XRDP

```bash
sudo apt update
sudo apt install xfce4 xfce4-goodies xrdp xorgxrdp qemu-guest-agent dbus-x11
sudo adduser xrdp ssl-cert
sudo systemctl enable --now xrdp qemu-guest-agent
```

От имени обычного пользователя, например `test`, под которым будет RDP-вход:

```bash
printf '%s\n' 'xfce4-session' > ~/.xsession
chmod 600 ~/.xsession
```

Не выполнять эту команду от root, если подключение будет под `test`. Проверить владельца файла. Если нужен KDE, предварительно подтвердить свободную RAM и совместимость Xorg-сессии; не считать Wayland-сессию автоматически совместимой с XRDP.

```bash
systemctl status xrdp xrdp-sesman --no-pager
ss -ltnp | grep 3389
sudo tail -n 50 /var/log/xrdp.log
sudo tail -n 50 /var/log/xrdp-sesman.log
```

Из VM1:

```bash
nc -zv -w2 10.0.20.11 3389
```

Если TCP доступен, проверить реальное графическое подключение через Guacamole/RDP-клиент, а не только открытый порт. В GUI XRDP выбрать Xorg и ввести имя/пароль пользователя Linux. Завершить конкурирующую локальную GUI-сессию, если она вызывает конфликт.

### 7.4. Общие документы по NFS

При наличии персонального каталога `/tank/profiles/test` на VM1 и согласованных прав:

```bash
sudo apt install nfs-common
mkdir -p ~/profiles
sudo mount -t nfs -o vers=4 10.0.40.1:/tank/profiles ~/profiles
findmnt ~/profiles
```

В `/etc/fstab` использовать абсолютную точку монтирования, например:

```fstab
10.0.40.1:/tank/profiles /mnt/cloudclass-profiles nfs rw,hard,_netdev,nofail,x-systemd.automount,vers=4 0 0
```

Создать `/mnt/cloudclass-profiles` заранее. Не монтировать весь `/home` поверх существующих данных без миграции и проверки прав. Для roaming создать одинаковые UID/GID на Linux VDI, тестировать доступ к документам с разных машин. SMB даёт доступ Windows к общим файлам, но не полноценный roaming profile сам по себе.

## 8. Windows VDI

Целевой второй гость — Windows VDI с IP 10.0.20.12/24, gateway 10.0.20.1, RDP TCP 3389. Исходное задание предусматривает Windows 10 LTSC либо Windows Server 2019 с RDS. Фактическое успешное развёртывание Windows в предоставленном журнале не подтверждено.

- Создать VM ID 202 (пример), выделить до 6–7 ГБ RAM, 2–4 vCPU, диск от 64 ГБ; при 16 ГБ на VM2 учитывать другие гости.
- Установить подходящую лицензированную редакцию Windows с поддержкой входящего RDP; подключить ISO VirtIO и загрузить драйверы диска/сети при необходимости.
- Установить статический IP, разрешить Remote Desktop, включить NLA, создать пользователя с правом удалённого входа. Ограничить доступ firewall доверенной сетью/шлюзом Guacamole.
- Для многопользовательских учебных сессий использовать соответствующую серверную роль RDS и лицензии. Обычная клиентская Windows не предоставляет полноценный многопользовательский RDSH.
- Подключить `\\10.0.40.1\profiles` с учётными данными Samba, если настроена. Не отключать системную защиту ради экономии памяти.

Проверить PowerShell:

```powershell
Get-NetIPConfiguration
Get-Service TermService
Get-NetTCPConnection -LocalPort 3389 -State Listen
Test-NetConnection 10.0.40.1 -Port 445
```

На VM1 проверить `nc -zv -w2 10.0.20.12 3389`, затем зарегистрировать гостя в HAProxy и Guacamole (см. узлы 1 и 3).

## 9. Шаблоны и клонирование

После настройки базовой ВМ удалить временные данные, проверить права и корректность будущей генерации уникальных hostname/IP. Не переносить один SSH host key/секрет на все клоны. Windows обобщать согласно процедуре Sysprep, если это нужно для клонирования.

```bash
qm shutdown 201
# Использовать отдельный подготовленный базовый образ вместо единственного рабочего VDI:
qm template 201
qm clone 201 211 --name linux-vdi-student --full 1 --storage local-lvm
```

Шаблон нельзя запустить как обычную ВМ; создавать его только из специально выделенного образа. Клону назначить уникальный IP, затем добавить подключение Guacamole и при необходимости backend HAProxy. Linked clone экономит место, но зависит от базового storage.

## 10. Бэкапы Proxmox

Datacenter → Backup → Add: выбрать узел, конкретные VM IDs, NFS storage `nfs-backups`, режим Snapshot, расписание и retention. Для разовой проверки:

```bash
qm list
vzdump 201 --storage nfs-backups --mode snapshot --compress zstd
pvesm list nfs-backups --content backup
```

Для восстановления через GUI выбрать архив и Restore → новый свободный VM ID; не перезаписывать рабочую ВМ. При первом запуске восстановленной ВМ отключить сеть либо изменить IP, чтобы не создать конфликт. Проверить данные и работу приложений. Расписание бэкапов раз в сутки — цель задания. Снапшоты ZFS дополняют, но не заменяют бэкап.

## 11. Мониторинг и отказоустойчивость

```bash
systemctl enable --now prometheus-node-exporter
curl -fsS http://127.0.0.1:9100/metrics | head
qm list
pvesm status
```

VM3 опрашивает `10.0.10.2:9100`. Node Exporter показывает состояние ОС Proxmox, но для показателей отдельных ВМ требуется дополнительный Proxmox exporter/API с ограниченным read-only токеном; его установка не подтверждена.

`qm set 201 --onboot 1` включает старт гостя при загрузке Proxmox, но не обеспечивает полноценный автоматический HA restart после любой ошибки. Для кластера с HA нужны соответствующие узлы, quorum, storage и HA Manager; четыре ВМ на одном физическом хосте не дают аппаратной отказоустойчивости. Проверку переключения выполнять с двумя однотипными рабочими backend, не считать Linux и Windows равноценными.

## 12. Устранение ошибок

| Симптом | Действия |
|---|---|
| Нет ping до VM1 | Проверить cloudclass-lan, bridge-ports, кабель/виртуальный NIC, IP и ARP |
| `Cannot allocate memory` | Проверить `free -h` на внешнем хосте и VM2, выключить лишних гостей, снизить RAM; не превышать выделенный бюджет |
| Зависание ISO / чёрный экран | Standard VGA, SeaBIOS при совместимости, проверить ISO; при необходимости `nomodeset` на этапе установки |
| `can't lock file ... lock-100.conf` | Проверить активную задачу, backup, миграцию и процессы. Дождаться окончания; `qm unlock 100` только при уверенности, что lock устарел |
| `Connection refused` | Проверить службу XRDP/RDP, IP, порт и firewall внутри гостя |
| XRDP синий экран после пароля | Проверить xorgxrdp, ~/.xsession пользователя, sesman log, ~/.xorgxrdp.*.log, конфликт локальной сессии, свободную память |
| NFS не подключается | См. раздел 5 и документацию узла 1 |
| GUI не открывается при working curl | Проверить GET вместо HEAD, HTTPS, сертификат и браузер |

## 13. Демонстрация

Показать Proxmox GUI, настройки vmbr0, список гостей (`qm list`), NFS storage (`pvesm status`), подключение Linux VDI из Guacamole, шаблон и резервную копию. Windows, нагрузку нескольких сессий, восстановление и автоматическое создание ВМ демонстрировать только после фактической проверки. Terraform — отдельное бонусное расширение, не часть подтверждённого результата.
