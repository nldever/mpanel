# ServerPanel
 
Веб-панель для управления Minecraft-серверами: создание и запуск серверов в Docker, консоль в реальном времени, файловый менеджер, резервные копии, ресурспаки, плагины и моды, игроки, SFTP, права доступа и удалённые Linux-ноды через Node Agent.
 
[![Последний релиз](https://img.shields.io/github/v/release/nldever/mpanel?label=release)](https://github.com/nldever/mpanel/releases/latest)
![Платформа](https://img.shields.io/badge/platform-Linux%20%7C%20Windows-0f172a)
![Java](https://img.shields.io/badge/Java-21%2B-e76f00?logo=openjdk&logoColor=white)
![Docker](https://img.shields.io/badge/Docker_Engine-required-2496ED?logo=docker&logoColor=white)
 
## Возможности
 
- **Серверы Minecraft.** Поддерживаются Paper, Purpur, Spigot, CraftBukkit, Pufferfish, Mohist, Banner, Magma, Youer, Silkard, Fabric и Vanilla. Панель скачивает ядро, создаёт `server.properties`, принимает EULA и подбирает подходящую Java.
- **Только Docker.** Один сервер — один контейнер `eclipse-temurin:{java}` с bind mount каталога сервера, лимитами CPU/RAM/PIDs, read-only rootfs, `CapDrop: ALL` и `no-new-privileges`.
- **Управление и мониторинг.** Запуск, остановка, перезапуск, принудительное завершение; восстановление управления работающими контейнерами после перезапуска панели. Метрики CPU/RAM/диска/аптайма, статистика контейнера, Minecraft Query, консоль через WebSocket и живые обновления интерфейса.
- **Диагностика TPS/MSPT.** Для Bukkit/Spigot/Paper автоматически устанавливается служебный плагин `ServerPanelAgent`, записывающий TPS, MSPT и пинг игроков.
- **Файлы и редактор.** Навигация, загрузка/скачивание, создание, переименование и удаление файлов; редактор с подсветкой и проверкой синтаксиса. Доступ ограничен каталогом конкретного сервера.
- **Резервные копии.** ZIP-архивы всего каталога сервера: создание, скачивание, восстановление, удаление, расписание и хранение с исключениями.
- **Ресурспаки.** Загрузка ZIP до 200 МБ, публичная ссылка `/resourcepacks/{serverId}/{sha1}.zip`, автоматическая запись параметров в `server.properties`; поддерживается внешний URL.
- **Игроки.** Онлайн-статус, белый список, операторы, баны, кик и другие действия; профиль и история входов по логам сервера.
- **Плагины, моды и датапаки.** Поиск в Modrinth с учётом ядра и версии Minecraft, установка с зависимостями, список установленного и удаление.
- **SFTP.** Встроенный сервер (Apache MINA SSHD) с аутентификацией по паролю панели или публичным SSH-ключам; права чтения/записи определяются правами панели, выход за каталог сервера запрещён.
- **Права и аудит.** Роли `ADMIN`/`USER`, глобальные права, права на серверы и точечные доступы, пресеты, защита от самоблокировки и удаления последнего администратора; журнал действий.
- **Брендинг и интерфейс.** Название панели, логотип, аватары серверов, тёмная адаптивная тема, русский интерфейс.
- **Обновления.** Проверка GitHub Releases и запуск обновления из панели.
- **Удалённые ноды (Node Agent).** Linux-машины с Docker и службой `serverpanel-agent` подключаются к панели исходящим `wss://`-соединением. Нода передаёт метрики хоста, управляет контейнерами, файлами, логами, RCON, SFTP, резервными копиями и ресурспаками серверов. В разделе «Ноды» доступны статус, метрики, создание, редактирование, ротация токена, удаление и обновление агента.
- **Переадресация портов ноды.** При включённом флаге панель слушает порты серверов ноды у себя и проксирует TCP/UDP на адрес ноды с тем же портом: `panel.example.com:25566` → `<адрес ноды>:25566`.
 
## Платформы и требования
 
| Компонент | Требования |
| --- | --- |
| Панель | Linux с systemd (основной вариант) или Windows 10/11; Java 21+, Node.js 20+, Docker Engine |
| Docker | На Linux — `/var/run/docker.sock`; на Windows — TCP `tcp://127.0.0.1:2375` без TLS |
| HTTPS | Caddy (необязателен, используется для автоматического TLS на Linux) или внешний reverse proxy |
| Удалённая нода | Linux с systemd, Java 21+, Docker Engine; исходящий доступ к панели по `wss://` |
 
Требования для автоматической установки на Linux:
 
| Компонент | Требование |
| --- | --- |
| ОС | Linux с systemd |
| Архитектура | `x86_64` или `ARM64` |
| Пакетный менеджер | `apt`, `dnf`, `yum`, `pacman`, `zypper` или `apk` |
| Java | JDK/JRE 21 или новее |
| Node.js | 20 или новее, вместе с npm — нужен для веб-интерфейса |
| Docker | Docker Engine с доступом к `/var/run/docker.sock` |
| Caddy | Не обязателен, но нужен для автоматического HTTPS |
| Сеть | Интернет для загрузки зависимостей и ядер |
| Для HTTPS | Домен с A/AAAA-записью на сервер и открытые порты `80/tcp` и `443/tcp` |
 
Установщик проверит зависимости и при согласии поставит отсутствующие Java, Node.js, Docker и Caddy. Docker обязателен для запуска Minecraft-серверов: локальный запуск игры обычным Java-процессом не используется.
 
## Установка
 
Установщик `install.sh` рассчитан на Linux. Он ставит панель в изолированные каталоги, создаёт службы `systemd`, при необходимости настраивает HTTPS через Caddy и добавляет консольную команду `mpanel` для обслуживания.
 
### Быстрая установка
 
Выполните на сервере от имени `root`:
 
```bash
curl -fL https://github.com/nldever/mpanel/releases/latest/download/ServerPanel-linux.tar.gz -o /tmp/mpanel.tar.gz && mkdir -p /opt/mpanel && tar -xzf /tmp/mpanel.tar.gz -C /opt/mpanel --strip-components=1 && cd /opt/mpanel && chmod +x install.sh && ./install.sh
```
 
Команда скачивает последний релиз, распаковывает его в `/opt/mpanel` и запускает установщик. Каталог `/opt/mpanel` — только источник файлов: приложение будет установлено в `/opt/serverpanel`, данные — в `/var/lib/serverpanel`.
 
Установщик интерактивно спросит:
 
1. логин и пароль владельца панели;
2. домен для HTTPS (можно пропустить);
3. разрешение на установку недостающих зависимостей.
 
Если терминал недоступен, используйте неинтерактивный режим:
 
```bash
sudo ./install.sh --yes --domain panel.example.com --admin-user admin
```
 
При первой установке с `--yes` пароль генерируется автоматически и сохраняется в:
 
```text
/etc/serverpanel/initial-admin-password
```
 
Прочитайте его, войдите в панель и сразу смените пароль. После этого файл можно удалить.
 
### Ручная установка
 
1. Скачайте `ServerPanel-linux.tar.gz` со [страницы релизов](https://github.com/nldever/mpanel/releases/latest).
2. При необходимости скачайте `SHA256SUMS` из релиза и проверьте контрольную сумму:
 
   ```bash
   sha256sum -c SHA256SUMS
   ```
 
3. Распакуйте архив и запустите установщик:
 
   ```bash
   tar -xzf ServerPanel-linux.tar.gz
   cd ServerPanel-linux
   sudo ./install.sh
   ```
 
   Если права на запуск не сохранились:
 
   ```bash
   sudo bash install.sh
   ```
 
Внутри архива:
 
| Файл | Назначение |
| --- | --- |
| `install.sh` | Установка, обновление и удаление |
| `mpanel` | Консольная утилита управления |
| `payload/ServerPanel-all.jar` | Приложение панели |
| `payload/frontend/` | Исходники веб-интерфейса; зависимости устанавливаются при установке |
| `payload/VERSION` | Версия сборки |
 
Архив нужно распаковывать целиком: `install.sh` работает только рядом с каталогом `payload/`.
 
### Параметры установки
 
| Параметр | Назначение |
| --- | --- |
| `--yes`, `-y` | Без вопросов; пароль генерируется автоматически |
| `--port <порт>` | Порт backend (API), по умолчанию `8080` |
| `--frontend-port <порт>` | Внутренний порт интерфейса, по умолчанию `5173` |
| `--host <адрес>` | Адрес прослушивания backend, по умолчанию `0.0.0.0` |
| `--domain <домен>` | Домен панели без `https://`; включает Caddy и TLS |
| `--api-domain <домен>` | Отдельный домен для `/api` (необязательно) |
| `--no-caddy` | Не устанавливать и не настраивать Caddy |
| `--admin-user <логин>` | Логин владельца при первой установке |
| `--app-dir <путь>` | Каталог приложения, по умолчанию `/opt/serverpanel` |
| `--data-dir <путь>` | Каталог данных, по умолчанию `/var/lib/serverpanel` |
| `--no-docker` | Не проверять и не устанавливать Docker |
| `--update` | Обновить, сохранив данные |
| `--uninstall` | Удалить панель |
| `--menu` | Интерактивное меню |
 
### Что делает установщик
 
- Проверяет ОС, `systemd`, Java, Node.js, Docker и Caddy.
- Создаёт системного пользователя `serverpanel` и отдельные каталоги для приложения, данных и журналов.
- Копирует приложение и веб-интерфейс, устанавливает зависимости интерфейса через npm.
- Создаёт две службы `systemd`: `serverpanel` для API и `serverpanel-frontend` для интерфейса.
- Включает встроенный SFTP-сервер на порту `2022` (входит в backend, отдельный контейнер не нужен); вход выполняется по учётным записям панели.
- При указании домена настраивает Caddy: HTTPS-сертификат, reverse proxy и WebSocket.
- Открывает необходимые порты в активном файрволе.
- Записывает конфигурацию и запускает службы.
 
| Путь | Назначение |
| --- | --- |
| `/opt/serverpanel` | Приложение и веб-интерфейс |
| `/var/lib/serverpanel` | База данных, серверы, резервные копии и журналы |
| `/etc/serverpanel/serverpanel.env` | Переменные окружения панели |
| `/etc/serverpanel/serverpanel.conf` | Пути и параметры для `mpanel` |
| `/etc/systemd/system/serverpanel.service` | Служба API |
| `/etc/systemd/system/serverpanel-frontend.service` | Служба веб-интерфейса |
| `/usr/local/bin/mpanel` | Консольная утилита управления |
| `/etc/caddy/Caddyfile` | Блок сайта ServerPanel, если настроен домен |
| `/var/log/serverpanel` | Каталог журналов |
 
Backend работает от системного пользователя `serverpanel`, а не от `root`.
 
### Первый вход
 
После установки установщик покажет адрес панели:
 
- **С доменом:** `https://panel.example.com`
- **Без домена, но с Caddy:** `http://<IP-сервера>:80`
- **Без Caddy:** `http://127.0.0.1:5173` — только с самого сервера.
 
Войдите под логином владельца и паролем, указанным при установке. При первом входе панель потребует сменить временный пароль — до этого остальные действия будут заблокированы.
 
Проверка API:
 
```bash
curl -fsS https://panel.example.com/api/health
```
 
### Домен и HTTPS
 
Для HTTPS нужны:
 
1. A/AAAA-запись домена, указывающая на сервер;
2. открытые порты `80/tcp` и `443/tcp`;
3. домен, переданный установщику.
 
При интерактивной установке достаточно ввести домен. Позже его можно добавить или изменить:
 
```bash
sudo ./install.sh --update --domain panel.example.com
```
 
Caddy автоматически получит сертификат Let's Encrypt и настроит проксирование интерфейса, API и WebSocket. Установщик изменяет только собственный блок между маркерами `# BEGIN ServerPanel` и `# END ServerPanel` и не затрагивает другие сайты Caddy.
 
Если API нужен на отдельном домене:
 
```bash
sudo ./install.sh --update --domain panel.example.com --api-domain api.example.com
```
 
### Управление панелью
 
На Linux все команды выполняются через `sudo`:
 
| Команда | Действие |
| --- | --- |
| `mpanel status` | Общий статус: backend, API, интерфейс, Docker и SFTP |
| `mpanel status backend` | Состояние backend, файлы, база данных и ошибки |
| `mpanel status frontend` | Состояние интерфейса и его связь с API |
| `mpanel start` / `mpanel stop` / `mpanel restart` | Управление backend |
| `mpanel start frontend` | Запуск интерфейса |
| `mpanel stop frontend` | Остановка интерфейса |
| `mpanel restart frontend` | Перезапуск интерфейса |
| `mpanel logs` | Журнал backend |
| `mpanel logs frontend` | Журнал интерфейса |
| `mpanel logs -f` | Следить за журналом в реальном времени |
| `mpanel doctor` | Полная диагностика системы и панели |
| `mpanel reset-owner` | Сбросить логин и пароль владельца |
| `mpanel update <пакет>` | Обновить из `.tar.gz`, сохранив данные |
| `mpanel uninstall` | Удалить панель |
| `mpanel version` | Показать версию |
| `mpanel help` | Показать справку |
 
### Обновление
 
Обновление из скачанного пакета:
 
```bash
sudo mpanel update /path/ServerPanel-linux.tar.gz
```
 
Или через установщик из каталога распакованного пакета:
 
```bash
sudo ./install.sh --update
```
 
Перед обновлением автоматически создаётся резервная копия базы данных, конфигурации и приложения в `/var/lib/serverpanel/backups/update-<время>`. Аккаунты, настройки, серверы и миры сохраняются. Если новая версия не запускается, установщик откатывает приложение и базу данных.
 
Обновление также доступно из интерфейса: раздел **«История версий»** → **«Обновить»**. Панель скачает последний релиз с GitHub и запустит установку без ввода в терминале.
 
### Удаление
 
```bash
sudo mpanel uninstall
```
 
Установщик предложит три уровня:
 
1. **Только приложение** — данные, серверы и конфигурация остаются.
2. **Приложение и конфигурация** — данные, серверы и миры остаются.
3. **Всё** — база данных, аккаунты, серверы, миры и резервные копии. Для подтверждения нужно ввести `DELETE`.
 
Java, Node.js, Docker и Caddy при удалении панели не удаляются. Из `Caddyfile` удаляется только блок ServerPanel.
 
### Конфигурация
 
Основные параметры хранятся в `/etc/serverpanel/serverpanel.env`:
 
| Переменная | По умолчанию | Назначение |
| --- | --- | --- |
| `PORT` | `8080` | Порт HTTP-сервера |
| `PANEL_HOST` | `0.0.0.0` | Адрес прослушивания backend |
| `PANEL_DATA_DIR` | `/var/lib/serverpanel` | Каталог данных панели |
| `PANEL_SERVERS_DIR` | `<data>/servers` | Каталог файлов Minecraft-серверов |
| `PANEL_DATABASE_PATH` | `<data>/panel.db` | Путь к базе SQLite |
| `PANEL_ADMIN_USERNAME` | `admin` | Логин первого администратора |
| `PANEL_ADMIN_PASSWORD` | `admin` | Пароль первого администратора |
| `PANEL_SESSION_DAYS` | `14` | Срок жизни сессии, 1–365 дней |
| `PANEL_SECURE_COOKIES` | `false` | Флаг `Secure` у cookie; включайте за HTTPS |
| `PANEL_ALLOW_REGISTRATION` | `true` | Самостоятельная регистрация пользователей |
| `PANEL_MAX_SERVERS_PER_USER` | `10` | Лимит серверов на пользователя |
| `PANEL_MAX_UPLOAD_MB` | `512` | Максимальный размер одного файла, 1–4096 МБ |
| `PANEL_PUBLIC_URL` | — | Публичный адрес панели для ссылок и SFTP |
| `PANEL_DOCKER_CPUS` | `2.0` | Лимит CPU на контейнер |
| `PANEL_DOCKER_PIDS_LIMIT` | `512` | Лимит процессов в контейнере |
| `PANEL_SFTP_ENABLED` | `true` | Глобальное включение SFTP |
| `PANEL_SFTP_HOST` | `0.0.0.0` | Адрес прослушивания встроенного SFTP |
| `PANEL_SFTP_PORT` | `2022` | Порт SFTP для клиентов |
| `PANEL_CADDY` | `caddy` | Команда или путь к Caddy |
 
Пример:
 
```dotenv
PANEL_PUBLIC_URL=https://panel.example.com
PANEL_SECURE_COOKIES=true
PANEL_ALLOW_REGISTRATION=false
```
 
После изменения конфигурации перезапустите backend:
 
```bash
sudo mpanel restart
```
 
### Безопасность
 
- Не открывайте панель в интернет без HTTPS. За reverse proxy включайте `PANEL_SECURE_COOKIES=true`.
- Смените пароль администратора сразу после первого входа.
- Отключите регистрацию через `PANEL_ALLOW_REGISTRATION=false`, если она не нужна.
- Доступ к Docker-сокету эквивалентен root-доступу к хосту. Не публикуйте Docker API наружу.
- Не выставляйте порт backend напрямую: наружу должен смотреть только Caddy.
- Файловые операции ограничены каталогом конкретного сервера: проверяются нормализованные пути и символические ссылки.
- Сессии хранятся в базе в виде хешей токенов, cookie имеет флаг `HttpOnly`.
- Регулярно копируйте каталог данных или используйте встроенные резервные копии.
 
### Диагностика
 
```bash
sudo mpanel status
sudo mpanel doctor
sudo mpanel logs -f
```
 
`mpanel doctor` проверяет Java, Node.js, службы, конфигурацию, базу данных, HTTP-доступность, Docker, SFTP, свободное место и последние ошибки журналов.
 
Полезные команды:
 
```bash
curl -fsS http://127.0.0.1:8080/api/health
sudo journalctl -u serverpanel -n 100 --no-pager
sudo journalctl -u serverpanel-frontend -n 100 --no-pager
sudo journalctl -u caddy -n 50 --no-pager
```
 
### Решение проблем
 
**Java не найдена.** Установите JDK/JRE 21+ и повторите `sudo mpanel doctor`.
 
**Docker установлен, но демон не отвечает.**
 
```bash
sudo systemctl status docker
sudo systemctl enable --now docker
```
 
Проверьте доступ к `/var/run/docker.sock` и членство пользователя `serverpanel` в группе `docker`.
 
**Порт занят.** Повторите установку с другим `--port` или освободите порт.
 
**Панель открывается, но API не отвечает.** Проверьте журналы:
 
```bash
sudo mpanel logs backend -n 200
sudo mpanel logs frontend -n 200
sudo mpanel doctor
```
 
**Интерфейс не запускается.** Проверьте `sudo mpanel status frontend` и `sudo mpanel logs frontend -n 200`, а также наличие Node.js 20+ и каталога `node_modules` в каталоге интерфейса.
 
**HTTPS не работает.** Убедитесь, что домен указывает на сервер, порты `80/tcp` и `443/tcp` открыты, а Caddy активен:
 
```bash
sudo systemctl status caddy
sudo journalctl -u caddy -n 50 --no-pager
```
 
**SFTP недоступен.** Встроенный SFTP запускается вместе с backend. Проверьте статус и журнал:
 
```bash
sudo mpanel status
sudo journalctl -u serverpanel -n 100 --no-pager | grep -i sftp
```
 
Убедитесь, что SFTP включён в «Настройки → SFTP», а порт `2022` не занят другим процессом.
 
**Забыт пароль владельца.**
 
```bash
sudo mpanel reset-owner
```
 
Команда изменит пароль существующего администратора, создаст резервную копию базы данных и завершит его активные сессии. Серверы, миры и пользователи останутся на месте.
 
## Установка удалённой ноды
 
Нода — отдельная Linux-машина с Docker Engine и службой `serverpanel-agent`. Панель не подключается к ноде сама: агент устанавливает исходящее `wss://`-соединение с панелью. Входящие порты для управления открывать не нужно, достаточно исходящего доступа к панели (обычно TCP 443) и открытых игровых портов серверов).
 
### Требования к ноде
 
| Компонент | Требование |
| --- | --- |
| ОС | Linux с systemd, права `root`/`sudo` |
| Java | 21+ для самого агента (для игровых серверов Java берётся из Docker-образа) |
| Docker | Docker Engine с доступным `/var/run/docker.sock`, запускается при старте системы |
| Сеть | Исходящий доступ к панели по `wss://`; интернет для загрузки ядер и Docker-образов |
| Панель | Доступна с ноды по HTTPS с валидным сертификатом; reverse proxy проксирует WebSocket на `/api/agent/ws` |
 
`install-node.sh` сам установит недостающие Java 21, Docker Engine и Caddy (отключается флагами `--skip-deps` и `--skip-caddy`).
 
### Порты
 
| Направление | Порт | Назначение |
| --- | --- | --- |
| Нода → панель | TCP 443 | Исходящее `wss://.../api/agent/ws` |
| Нода → интернет | TCP 443 | Загрузка ядер, плагинов и Docker-образов |
| Игроки → нода | порты серверов (по умолчанию 25565 TCP) | Подключение к Minecraft-серверам; UDP — для Query, Bedrock/Geyser |
| Клиенты → нода | TCP 2222 | Встроенный SFTP агента (`sftpPort`) |
| Игроки → нода | TCP 80 и 443 | Только если задан `--domain` (сертификат Caddy и страница `/health`) |
 
Агент не настраивает файрвол на ноде: игровые порты нужно открыть самостоятельно.
 
### Шаги
 
1. **Создайте ноду в панели.** Войдите администратором, откройте «Ноды» → «Создать ноду». Укажите название (2–64 символа), при необходимости домен или IP, переадресацию и описание.
2. **Сохраните данные подключения.** Панель один раз покажет ID ноды (UUID), токен `spn_...` и готовую команду установки. Токен восстановить нельзя; при потере выполните ротацию.
3. **Запустите установку на ноде** от `root`:
 
   ```bash
   tmp=$(mktemp -d) && curl -fsSL 'https://github.com/nldever/mpanel_node/releases/latest/download/ServerPanel-node-linux.tar.gz' | tar -xz -C "$tmp" && sudo bash "$tmp/ServerPanel-node-linux/install-node.sh" --panel-url 'wss://panel.example.com' --node-id '<UUID ноды из панели>' --token '<токен из панели>' && rm -rf "$tmp"
   ```
 
   Токен заключайте в одинарные кавычки. Если задан домен ноды, добавьте `--domain node1.example.com`.
4. **Проверьте подключение.** Через несколько секунд нода в разделе «Ноды» должна получить статус «В сети». На самой ноде:
 
   ```bash
   systemctl status serverpanel-agent --no-pager
   journalctl -u serverpanel-agent -n 100 --no-pager
   sudo java -jar /opt/serverpanel-agent/ServerPanelAgent-all.jar check --config /etc/serverpanel-agent/agent.json
   ```
 
5. **Создайте сервер на ноде.** В форме создания сервера выберите подключённую ноду в поле «Где разместить сервер» и укажите порт, свободный на ноде.
 
Статусы ноды: `ONLINE` («В сети»), `OFFLINE` («Не в сети»), `NEVER_CONNECTED` («Не подключалась»).
 
### Параметры `install-node.sh`
 
| Параметр | Назначение |
| --- | --- |
| `--panel-url URL` | Адрес панели `wss://panel.example.com` или полный `wss://.../api/agent/ws` |
| `--node-id UUID` | UUID ноды, выданный панелью |
| `--token TOKEN` | Токен ноды (`spn_...`) |
| `--jar PATH` / `--jar-url URL` | Путь или URL к `ServerPanelAgent-all.jar` (по умолчанию берётся из архива релиза) |
| `--data-dir PATH` | Каталог данных агента, по умолчанию `/var/lib/serverpanel-agent` |
| `--domain DOMAIN` | Публичный домен ноды: Caddy, автоматический HTTPS и страница `/health` |
| `--skip-caddy` | Не устанавливать Caddy |
| `--skip-deps` | Не устанавливать Java и Docker автоматически |
| `--tls-ca-cert PATH` | PEM-сертификат CA панели (для частного или самоподписанного сертификата) |
| `--tls-trust-store PATH`, `--tls-trust-store-password PASS` | JKS/PKCS12 truststore панели |
| `--force-config` | Перезаписать существующий `agent.json` (старый сохраняется в `agent.json.bak`) |
| `--no-start` | Установить службу, но не запускать |
| `--yes`, `-y`, `--non-interactive` | Без вопросов |
 
Если Java 21 и Docker уже установлены, можно использовать классический `install.sh` из каталога `installer/`: он не ставит зависимости и не принимает TLS-параметры.
 
### Файлы на ноде
 
| Путь | Назначение |
| --- | --- |
| `/opt/serverpanel-agent/ServerPanelAgent-all.jar` | Исполняемый JAR агента |
| `/etc/serverpanel-agent/agent.json` | Конфигурация (права `0600`) |
| `/var/lib/serverpanel-agent/` | Данные агента: `servers/<uuid>/data`, метаданные, `audit.log` |
| `/etc/systemd/system/serverpanel-agent.service` | Unit systemd |
 
### Основные поля `agent.json`
 
После изменения файла выполните `sudo systemctl restart serverpanel-agent`.
 
| Поле | По умолчанию | Назначение |
| --- | --- | --- |
| `panelUrl` | — | Адрес панели по `wss://` |
| `nodeId` | — | UUID ноды |
| `token` | — | Токен ноды |
| `dataDir` | `/var/lib/serverpanel-agent` | Каталог данных агента |
| `dockerHost` | `unix:///var/run/docker.sock` | Unix-сокет или локальный `tcp://127.0.0.1:...` |
| `javaImageTemplate` | `eclipse-temurin:{java}` | Шаблон Docker-образа Java |
| `maxServers` | `100` | Максимум серверов на ноде (1–1000) |
| `maxUploadBytes` | `8000000` | Лимит загрузки файла |
| `maxFileReadBytes` / `maxFileWriteBytes` | `2000000` | Лимиты чтения и записи файлов через API |
| `sftpEnabled` / `sftpHost` / `sftpPort` | `true` / `0.0.0.0` / `2222` | Встроенный SFTP агента |
| `tlsCaCert` / `tlsTrustStore` / `tlsTrustStorePassword` | `null` | Доверенные сертификаты для частного CA |
| `allowInsecure` | `false` | `ws://` только для loopback, только для отладки |
 
Если заданы `tlsCaCert` или `tlsTrustStore`, агент доверяет только сертификатам из этих источников; системное хранилище JVM не используется. Остальные поля и диапазоны значений — в [docs/NODES.md](docs/NODES.md).
 
### Обновление, ротация токена и удаление
 
- **Обновление из панели.** В разделе «Ноды» нажмите «Обновить» на карточке ноды или «Обновить агенты» для всех нод. Панель сверит версию с последним релизом `nldever/mpanel_node`, агент скачает его, заменит JAR и перезапустится. Конфигурация и данные серверов не затрагиваются, прежний JAR сохраняется как `ServerPanelAgent-all.jar.previous`. Для нод, установленных старым пакетом, один раз запустите `install-node.sh` из нового релиза.
- **Ручное обновление.** `sudo ./update.sh --jar /path/ServerPanelAgent-all.jar`. Откат версии: скопируйте `.previous` поверх рабочего JAR и перезапустите службу.
- **Ротация токена.** «Ноды» → «Подключить» → «Новый токен». Старый токен отзывается сразу, нода уходит в «Не в сети». Впишите новый токен в `/etc/serverpanel-agent/agent.json` (сохранив права `0600`) и выполните `sudo systemctl restart serverpanel-agent`.
- **Удаление агента.** `sudo ./uninstall.sh` удаляет службу и JAR, конфигурацию и данные оставляет. `--purge` дополнительно необратимо удаляет данные всех серверов на ноде. Запись ноды в панели при этом не удаляется, а удалить ноду в панели можно только после удаления или переноса её серверов.
 
### Важно знать
 
- С одним `nodeId` работает одно соединение. Не копируйте конфигурацию агента на другие машины, иначе старое соединение закроется с кодом `4001`.
- Токен ноды даёт контроль над Docker-хостом: храните его как секрет и используйте только `wss://`.
- Если нода не в сети, её серверы остаются в списке, но операции с ними возвращают `502 upstream`.
- Резервные копии серверов нод хранятся на самой ноде, в `servers/<id>/backups`. Каталог `dataDir` ноды стоит копировать средствами хоста.
- Если порт сервера уже занят на ноде, создание завершится ошибкой `409 port_conflict`; при превышении `maxServers` — `409 limit_exceeded`.
 
Частые проблемы (TLS, коды закрытия WebSocket, Docker, лимиты) разобраны в разделе 10 [docs/NODES.md](docs/NODES.md).
 
## Принципы работы
 
- Backend обслуживает REST API `/api/*`, WebSocket `/api/live`, `/api/servers/{id}/console`, `/api/agent/ws` и публичные файлы `/branding/logo`, `/avatars/{serverId}`, `/resourcepacks/{serverId}/{fileName}`. Интерфейс работает с backend через Vite-прокси на одном origin.
- Данные панели хранятся в SQLite `panel.db`; файлы серверов, резервные копии, журналы и запросы обновления — в каталоге данных `PANEL_DATA_DIR`.
- Агент подключается к панели по `wss://`, авторизуется `nodeId` и одноразовым токеном (в базе хранится только SHA-256), отправляет `hello`/`heartbeat` и выполняет allowlist-команды. Для доступа к Docker агенту нужен Unix-сокет или локальный loopback TCP.
- Порт переадресации берётся из адреса ноды: сначала «Домен», затем «IP», затем IP последнего подключения агента. Изменения портов применяются автоматически в течение ~10 секунд.
 
## Технологии
 
- **Backend:** Kotlin 21, Ktor 3.6.1, Exposed 1.6.1, SQLite, kotlinx.serialization, bcrypt, Apache MINA SSHD 2.14.0, WebSocket.
- **Frontend:** HTML/CSS/JS без фреймворка, Vite, встроенные иконки Lucide, собственный модуль подсветки и проверки синтаксиса.
- **Инфраструктура:** Docker Engine API (Unix-сокет на Linux, TCP на Windows), Docker Stats, Modrinth API, Minecraft Query, Management API Minecraft 1.21.9+, GitHub Releases API.
- **Node Agent:** отдельная Kotlin/JVM-служба с systemd на Linux, исходящий WebSocket `wss://`, Docker Engine, встроенный SFTP.
 
## Ограничения и особенности
 
- Без Docker запуск Minecraft-серверов невозможен.
- На Windows Docker Desktop должен принимать подключения по `127.0.0.1:2375`: backend не работает с named pipe. Не публикуйте Docker API и порт backend в сеть.
- Для серверов на удалённой ноде не поддерживаются раздел «Игроки», Docker-инспекция, изменение ядра/версии Minecraft/порта/Java после создания и каталог плагинов Modrinth (плагины и моды устанавливаются через файлы или SFTP).
- Операции с серверами недоступной ноды возвращают ошибку `502 upstream`; серверы остаются в списке панели.
- Лимиты удалённой ноды: до `maxServers` серверов (по умолчанию 100), загрузка файлов через WebSocket — не более 8 МБ, чтение/запись файлов по API — по `maxFileReadBytes`/`maxFileWriteBytes` (по умолчанию 2 000 000 байт).
- Переадресация портов не шифрует трафик и не заменяет DNS: домен панели должен указывать на хост панели, порты серверов должны быть открыты в его файрволе, а для UDP — и на ноде.
 
## Примеры использования
 
Создание сервера в интерфейсе:
 
1. Выберите ядро, версию, Java, ОЗУ, CPU и порт; при необходимости укажите подключённую ноду.
2. Нажмите «Создать и установить» — панель загрузит ядро и запустит контейнер.
3. Подключайтесь к `panel.example.com:<порт>` (с включённой переадресацией ноды) или к `<адрес ноды>:<порт>`.
 
Проверка API:
 
```bash
curl -fsS https://panel.example.com/api/health
```
 
Подключение к удалённому серверу с переадресацией:
 
```text
Панель: panel.example.com
Нода:   game1.example.com
Порт сервера на ноде: 25566
Игроки подключаются к: panel.example.com:25566
Трафик проксируется на: game1.example.com:25566 (TCP/UDP)
```
 
## Документация
 
- [HTTP- и WebSocket-API](docs/API.md)
- [Удалённые ноды и Node Agent](docs/NODES.md)
- [Описание агента и протокола](agent/README.md)
- [GitHub Releases](https://github.com/nldever/mpanel/releases)
- [Issues](https://github.com/nldever/mpanel/issues)
 
