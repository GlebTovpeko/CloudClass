# Узел №3 — Docker / Guacamole / мониторинг


## 1. Назначение

VM3 (`debian3`) предоставляет веб-портал удалённых рабочих столов, управление контейнерами, сбор и визуализацию метрик. В исходном задании использовалась Ubuntu Server 22.04; в последнем варианте виртуального стенда — Debian 12. Docker Compose обеспечивает воспроизводимое развёртывание нескольких сервисов на одном узле. Guacamole преобразует веб-подключение в удалённый протокол через guacd; рабочий стол исполняется на VDI, не в самом контейнере Guacamole.

## 2. Сеть и установка

IP: 10.0.10.3/24; gateway: 10.0.10.1; один NIC в `cloudclass-lan`. Пример `/etc/network/interfaces` (имя `ens18` заменить фактическим):

```ini
auto lo
iface lo inet loopback

auto ens18
iface ens18 inet static
    address 10.0.10.3/24
    gateway 10.0.10.1
    dns-nameservers 77.88.8.88 77.88.8.2
```

```bash
ip -br a
ip route
ping -c 2 10.0.10.1
ping -c 2 10.0.10.2
ping -c 2 1.1.1.1
getent hosts deb.debian.org
```

В Ubuntu с Netplan вместо ifupdown используется YAML в `/etc/netplan/` и `netplan try`; не применять обе схемы одновременно. В виртуальной версии проверить, что NIC подключён к cloudclass-lan, а не к default.

Установить Docker Engine и Compose v2 для Debian 12 из официального репозитория Docker. Ниже вариант установки после подключения официального APT-репозитория (не смешивать `docker.io` и `docker-ce`):

```bash
sudo apt update
sudo apt install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
sudo systemctl enable --now docker
sudo docker version
sudo docker compose version
```

Для настройки официального источника: https://docs.docker.com/engine/install/debian/. В переписке использовался установочный скрипт `get.docker.com`; пакетная установка предпочтительнее для контроля версий. Членство в группе `docker` эквивалентно высокому уровню доступа к хосту, выдавать только администраторам. Команды далее выполняются пользователем с разрешением на Docker либо через sudo.

## 3. Структура конфигурации

```text
~/cloudclass/
├── docker-compose.yml
├── .env                  # локальные секреты и версии образов
├── .env.example
├── .gitignore
├── guacamole/
│   ├── guacamole.properties
│   ├── user-mapping.xml  # локальный файл с паролями
│   └── user-mapping.example.xml
└── prometheus/
    └── prometheus.yml
```

```bash
mkdir -p ~/cloudclass/{guacamole,prometheus}
cd ~/cloudclass
```

В Git добавлять только шаблоны, обезличенные конфиги и README. `.gitignore`:

```gitignore
.env
*.key
guacamole/user-mapping.xml
*.db
*.log
```

## 4. Docker Compose

Состав соответствует поздней инструкции: guacd, Guacamole, Portainer, Prometheus, Grafana, Node Exporter. В исходном задании также указаны code-server и DinD; их подтверждённая работа на финальном стенде не зафиксирована. Следующий compose — адаптированный пример: без фиксированных публичных паролей, с постоянными томами, ограничением ресурсов и привязкой веб-портов к LAN-IP. Версии образов можно закрепить после проверки (`docker image ls`, `docker inspect`); `latest` здесь означает только начальный пример, а не зафиксированную сборку.

`.env.example`:

```dotenv
GRAFANA_ADMIN_PASSWORD=
GUAC_VERSION=latest
PORTAINER_VERSION=latest
PROMETHEUS_VERSION=latest
GRAFANA_VERSION=latest
NODE_EXPORTER_VERSION=latest
```

Скопировать в `.env`, задать уникальный пароль Grafana и совместимую одинаковую версию Guacamole/guacd. Не использовать реальные пароли в коммитах.

`docker-compose.yml`:

```yaml
services:
  guacd:
    image: guacamole/guacd:${GUAC_VERSION:-latest}
    container_name: guacd
    restart: unless-stopped
    mem_limit: 512m

  guacamole:
    image: guacamole/guacamole:${GUAC_VERSION:-latest}
    container_name: guacamole
    restart: unless-stopped
    depends_on:
      - guacd
    environment:
      GUACD_HOSTNAME: guacd
      GUACD_PORT: 4822
      GUACAMOLE_HOME: /etc/guacamole
    volumes:
      - ./guacamole:/etc/guacamole:ro
    ports:
      - '10.0.10.3:8080:8080'
    mem_limit: 768m

  portainer:
    image: portainer/portainer-ce:${PORTAINER_VERSION:-latest}
    container_name: portainer
    restart: unless-stopped
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock
      - portainer_data:/data
    ports:
      - '10.0.10.3:9000:9000'
      - '10.0.10.3:9443:9443'
    mem_limit: 256m

  prometheus:
    image: prom/prometheus:${PROMETHEUS_VERSION:-latest}
    container_name: prometheus
    restart: unless-stopped
    volumes:
      - ./prometheus/prometheus.yml:/etc/prometheus/prometheus.yml:ro
      - prometheus_data:/prometheus
    command:
      - '--config.file=/etc/prometheus/prometheus.yml'
      - '--storage.tsdb.path=/prometheus'
      - '--storage.tsdb.retention.time=7d'
    ports:
      - '10.0.10.3:9090:9090'
    mem_limit: 512m

  grafana:
    image: grafana/grafana:${GRAFANA_VERSION:-latest}
    container_name: grafana
    restart: unless-stopped
    depends_on:
      - prometheus
    environment:
      GF_SECURITY_ADMIN_USER: admin
      GF_SECURITY_ADMIN_PASSWORD: ${GRAFANA_ADMIN_PASSWORD:?Set a local password in .env}
    volumes:
      - grafana_data:/var/lib/grafana
    ports:
      - '10.0.10.3:3000:3000'
    mem_limit: 512m

  node-exporter:
    image: prom/node-exporter:${NODE_EXPORTER_VERSION:-latest}
    container_name: node-exporter
    restart: unless-stopped
    pid: host
    network_mode: host
    volumes:
      - /:/host:ro,rslave
    command:
      - '--path.rootfs=/host'
      - '--web.listen-address=10.0.10.3:9100'
    mem_limit: 128m

volumes:
  portainer_data:
  prometheus_data:
  grafana_data:
```

Лимиты памяти — стартовые параметры, не измеренные значения. Если Java/Guacamole завершается OOM, проверить `docker inspect` и увеличить память при наличии запаса. Выделить ресурсы ОС и Docker. Если уже установлен системный `prometheus-node-exporter`, использовать либо его, либо контейнер (не оба на 9100). При использовании системного exporter удалить соответствующий сервис Compose.

Portainer получает доступ к Docker socket, фактически предоставляющий административные возможности. Не давать этот интерфейс студентам. Ограничить firewall/доступ к управляющим портам; Docker самостоятельно создаёт правила NAT и может обходить простые входные правила UFW. В production использовать TLS и отдельную политику DOCKER-USER/поддерживаемого firewall backend.

## 5. Guacamole

### 5.1. Архитектура

```text
Браузер → Guacamole (8080) → guacd (4822, Docker network)
                              ├─ 10.0.20.11:3389 Linux XRDP
                              ├─ 10.0.20.12:3389 Windows RDP (если создан)
                              └─ 10.0.20.1:3389 HAProxy
```

У пользователя два разных вида учётных данных: для портала и для удалённой ОС. Вход в Guacamole не заменяет вход в Linux/Windows. Guacamole не поддерживает X2Go непосредственно как протокол; для этого проекта выбран XRDP.

### 5.2. Файловая аутентификация

В переписке использовались `guacamole.properties` и `user-mapping.xml`, без отдельной БД. Настройки должны соответствовать версии образа. `guacamole/guacamole.properties`:

```properties
guacd-hostname: guacd
guacd-port: 4822
basic-user-mapping: /etc/guacamole/user-mapping.xml
```

В современных версиях Guacamole конкретный путь конфигурации/расширений и переменные окружения могут отличаться; проверять логи запуска. Старый параметр `auth-provider` из переписки не переносится вслепую между версиями. Для используемого образа необходимо убедиться, что файловая аутентификация реально загружена.

Шаблон `guacamole/user-mapping.example.xml`:

```xml
<user-mapping>
    <authorize username="student" password="REPLACE_WITH_UNIQUE_LOCAL_PASSWORD">
        <connection name="[Linux] Debian XFCE">
            <protocol>rdp</protocol>
            <param name="hostname">10.0.20.11</param>
            <param name="port">3389</param>
        </connection>
        <connection name="[Windows] Windows VDI">
            <protocol>rdp</protocol>
            <param name="hostname">10.0.20.12</param>
            <param name="port">3389</param>
            <param name="security">nla</param>
        </connection>
        <connection name="[Balancer] CloudClass RDP">
            <protocol>rdp</protocol>
            <param name="hostname">10.0.20.1</param>
            <param name="port">3389</param>
        </connection>
    </authorize>
    <authorize username="admin" password="REPLACE_WITH_ANOTHER_LOCAL_PASSWORD">
        <connection name="[Admin] Linux VDI">
            <protocol>rdp</protocol>
            <param name="hostname">10.0.20.11</param>
            <param name="port">3389</param>
        </connection>
    </authorize>
</user-mapping>
```

```bash
cp guacamole/user-mapping.example.xml guacamole/user-mapping.xml
# Задать реальные локальные пароли, проверить XML-экранирование спецсимволов.
```

Не сохранять пароли гостевых ОС в шаблоне. Файловая схема с открытыми паролями — лабораторный упрощённый вариант: защитить локальный файл правами доступа, обеспечить чтение только контейнеру/администратору. Для постоянной эксплуатации выбрать поддерживаемую аутентификацию с БД/LDAP, HTTPS и индивидуальные учётные записи. Для самоподписанного RDP-сертификата в лаборатории может потребоваться `ignore-cert=true`; это ослабляет проверку сервера, поэтому предпочтительно установить доверенный сертификат. Удалить неготовые подключения из меню. Guacamole не является HTTP-прокси для Portainer; не добавлять `<protocol>http</protocol>` в mapping.

В переписке после добавления `<connection-group>` появился Invalid login; переход к плоскому списку `<connection>` с префиксами `[Linux]`, `[Windows]`, `[Admin]` использовался как обход проблемы. Возможности настоящих групп и управления ими зависят от выбранного расширения аутентификации. Для сложной группировки использовать поддерживаемую БД, а не произвольные XML-теги.

### 5.3. Запуск и проверка

```bash
cd ~/cloudclass
docker compose config --quiet
docker compose pull
docker compose up -d
docker compose ps
docker logs --tail 50 guacamole
docker logs --tail 50 guacd
curl -sS -L -o /dev/null -w '%{http_code}\n' http://10.0.10.3:8080/guacamole/
```

Адрес портала: `http://10.0.10.3:8080/guacamole/`. В журнале HTTP 302 с Location `/guacamole/` подтверждал доступность веб-сервиса, но не успешное RDP-подключение. Проверить логин, выбрать доступное окружение, ввести учётные данные гостя.

Диагностика с VM3:

```bash
nc -zv -w2 10.0.20.1 3389
nc -zv -w2 10.0.20.11 3389
ip route get 10.0.20.11
```

Для проверки именно из сети контейнеров использовать временный диагностический контейнер в той же Compose-сети (с доверенным образом) или доступные сетевые утилиты внутри guacd. Проверка только с хоста VM3 не гарантирует, что контейнер тоже имеет маршрут.

## 6. Portainer

Назначение — администрирование Docker: контейнеры, образы, сети, volumes и stacks. Открыть `https://10.0.10.3:9443` (предпочтительно, проверить сертификат) либо лабораторный `http://10.0.10.3:9000` при поддержке выбранной версией. При первом запуске создать администратора и выбрать локальное окружение Docker.

Учётные данные хранятся внутри постоянного `portainer_data`, не в обычном текстовом конфиге. Проверить том:

```bash
docker inspect portainer --format '{{json .Mounts}}'
docker volume ls
```

При забытом пароле предпочтительно использовать официальный механизм восстановления Portainer для установленной версии. Не удалять том только ради сброса пароля: это удалит настройки и данные. Если разрешён полный сброс тестового экземпляра, сначала сделать копию тома, затем остановить и удалить только контейнер (`docker compose stop portainer`, `docker compose rm -f portainer`); удалять том только при осознанном согласии на потерю данных. `docker compose stop` сам по себе не освобождает ссылку контейнера на том. Не использовать `down -v` для всего стека.

## 7. Prometheus

Prometheus опрашивает HTTP endpoint `/metrics` у Node Exporter. Каждый узел публикует свои метрики; Grafana их не собирает самостоятельно. Конфигурация `prometheus/prometheus.yml`:

```yaml
global:
  scrape_interval: 15s
  evaluation_interval: 15s

scrape_configs:
  - job_name: prometheus
    static_configs:
      - targets: ['localhost:9090']
  - job_name: vm1-router
    static_configs:
      - targets: ['10.0.10.1:9100']
        labels:
          role: gateway
  - job_name: vm2-proxmox
    static_configs:
      - targets: ['10.0.10.2:9100']
        labels:
          role: hypervisor
  - job_name: vm3-docker
    static_configs:
      - targets: ['10.0.10.3:9100']
        labels:
          role: portal
  - job_name: vm4-reserve
    static_configs:
      - targets: ['10.0.10.4:9100']
        labels:
          role: backup
```

```bash
docker compose exec prometheus promtool check config /etc/prometheus/prometheus.yml
docker compose restart prometheus
```

Открыть `http://10.0.10.3:9090/targets`. Для каждой цели ожидается UP. Если DOWN, проверить `curl http://10.0.10.X:9100/metrics`, service status на узле и разрешённые порты. Трафик между VM3 и другими узлами подсети 10.0.10.0/24 обычно идёт напрямую по L2, а не через VM1.

Примеры PromQL:

```promql
up
100 * (1 - avg by(instance)(rate(node_cpu_seconds_total{mode="idle"}[5m])))
100 * (1 - node_memory_MemAvailable_bytes / node_memory_MemTotal_bytes)
100 * (1 - node_filesystem_avail_bytes{fstype!~"tmpfs|overlay"} / node_filesystem_size_bytes{fstype!~"tmpfs|overlay"})
rate(node_network_receive_bytes_total[5m])
```

Метрики отдельных VDI-сессий, Proxmox VM-level и ZFS snapshots требуют соответствующих экспортеров или дополнительных метрик, а не только обычного Node Exporter.

## 8. Grafana

1. Открыть `http://10.0.10.3:3000`.
2. Войти как `admin` с заданным локальным паролем. Изменение `.env` не обязательно меняет пароль уже существующей БД Grafana.
3. Connections → Data sources → Add data source → Prometheus.
4. URL: `http://prometheus:9090` (имя Compose-сервиса в Docker DNS).
5. Save & test.
6. Dashboards → Import → ID 1860 (Node Exporter Full, если доступен); выбрать Prometheus.
7. Переключать instance/host и проверить CPU, RAM, filesystem, network.

Grafana использует запросы к Prometheus. Для общего дашборда можно вывести `up`, CPU, память, объём storage и сетевые скорости. Не выдавать метрики VDI-сессий за уже реализованные, если их источник отсутствует.

## 9. Дополнительные сервисы исходного задания

Следующие расширения не входят в подтверждённый финальный compose; добавляются после проверки основного стенда.

### 9.1. code-server

Веб-редактор кода, отдельное окружение для студента. Пример дополнения Compose (переменные задать локально; отдельный том на каждого пользователя):

```yaml
services:
  code-server:
    image: codercom/code-server:latest
    restart: unless-stopped
    environment:
      PASSWORD: ${CODE_SERVER_PASSWORD:?Set local password}
    ports:
      - '10.0.10.3:8444:8080'
    volumes:
      - code_data:/home/coder/project
    mem_limit: 512m
volumes:
  code_data:
```

Не отключать авторизацию (`--auth none`) на доступном другим пользователям сервисе. Для групповой работы требуются изолированные окружения и отдельные учётные записи.

### 9.2. Docker-in-Docker

В задании предусмотрена контейнерная песочница с ограничением памяти 512 МБ. Классический DinD требует расширенных привилегий, поэтому его нельзя автоматически считать безопасной многопользовательской изоляцией. Для лабораторного теста использовать отдельную одноразовую ВМ/доверенный контейнер, не монтировать Docker socket хоста студентам, не публиковать незащищённый API Docker. Работоспособность и лимиты демонстрируются отдельно. Rootless-контейнеры или отдельные ВМ могут быть более подходящей альтернативой.

### 9.3. JupyterHub, syslog и Proxmox exporter

JupyterHub — бонусное расширение для персональных ноутбуков Python; нужен отдельный аутентификационный и spawner-механизм. Syslog — централизованный сбор журналов, требующий настроек отправки на узлах и приёма в сервисе. Proxmox exporter требует API credentials с ограниченными правами. Все три компонента описываются как дополнительные задачи, поскольку итоговое выполнение не подтверждено.

## 10. Эксплуатация и troubleshooting

```bash
cd ~/cloudclass
docker compose ps
docker stats --no-stream
docker compose logs --tail 100
docker compose restart guacamole
# Только после проверки новых образов и конфигов:
docker compose pull
docker compose up -d
```

Состояние volumes сохраняется при обычном перезапуске. До обновления создать копии конфигов и данных сервисов. Не коммитить данные volumes, пароли и токены.

| Проблема | Проверка |
|---|---|
| Invalid login в Guacamole | XML, права, конфигурация auth, версия образа, убрать неподдерживаемые теги групп; перезапустить контейнер |
| Guacamole 404/302 | Проверить путь `/guacamole/`, редирект, Tomcat/логи; 302 на путь со слешем нормален |
| Remote desktop server unreachable | Проверить сеть guacd, HAProxy, XRDP/RDP внутри VDI; порт 3389 не открыт при выключенной ВМ |
| Браузер недоступен при работающем curl | Проверить протокол HTTP/HTTPS, прокси, сертификат, расширения |
| Node Exporter DOWN | Проверить endpoint, сеть, firewall, отсутствие конфликта 9100 |
| Volume is in use | Остановить и удалить конкретный контейнер только при необходимости; не удалять данные без копии |
| Контейнер рестартует | `docker logs`, `docker inspect`, лимит RAM, конфиг и права файлов |

## 11. Демонстрация

Показать Docker Compose, работающие контейнеры, список подключений Guacamole, вход в Linux VDI (после успешной проверки), Portainer, Prometheus Targets и Grafana с метриками четырёх узлов. Зафиксировать версии образов и результаты тестирования. Неподтверждённые дополнительные сервисы не отмечать как работающие.
