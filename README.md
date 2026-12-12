# MPanel

**MPanel** — панель управления Minecraft-серверами с современным веб-интерфейсом, централизованным управлением и автоматизацией серверной инфраструктуры.

Проект предназначен для удобного создания, запуска, настройки и обслуживания Minecraft-серверов через единый веб-интерфейс.

## Технологии

| Компонент | Технология |
|---|---|
| Backend | Kotlin (JAR) |
| Frontend | Vite + React |
| Runtime Frontend | Node.js / NPM |
| Контейнеризация | Docker |
| Reverse Proxy | Caddy |
| Серверная платформа | Linux |

## Возможности

- Создание и удаление Minecraft-серверов.
- Запуск, остановка и перезапуск серверов.
- Управление консолью через RCON.
- Управление файлами серверов.
- Мониторинг CPU, RAM и дискового пространства.
- Поддержка различных Minecraft-ядер.
- Управление версиями Java.
- Docker-контейнеризация серверов.
- Централизованное управление инфраструктурой.
- Веб-интерфейс для администрирования.

## Установка

### Требования

- Linux-система.
- Доменное имя, направленное на IP-адрес сервера.
- Доступ к интернету.
- Права root или sudo.

### Автоматическая установка

Для установки MPanel выполните одну команду:

```bash
curl -fsSL https://api.github.com/repos/nldever/mpanel/releases -o /tmp/mpanel-releases.json && python3 -c 'import json; r=json.load(open("/tmp/mpanel-releases.json")); r=[x for x in r if not x["draft"]]; r.sort(key=lambda x:x["published_at"] or "",reverse=True); a=next((a for x in r for a in x["assets"] if a["name"].endswith(".tar.gz") and "linux" in a["name"].lower()),None); print(a["browser_download_url"] if a else exit(1))' | xargs -r curl -fL -o /tmp/mpanel.tar.gz && mkdir -p /opt/mpanel && tar -xzf /tmp/mpanel.tar.gz -C /opt/mpanel --strip-components=1 && cd /opt/mpanel && chmod +x install.sh && ./install.sh
```


## Домен и доступ

Во время установки необходимо указать доменное имя, направленное на IP-адрес сервера.

Caddy автоматически настраивает обратное проксирование и HTTPS-сертификат через Let's Encrypt (при условии доступности домена и необходимых сетевых портов).

После завершения установки панель будет доступна через указанный домен.

## Обновление

Актуальные версии MPanel публикуются в GitHub Releases.

Перед обновлением рекомендуется создать резервную копию конфигурации, базы данных и данных Minecraft-серверов.

## Репозиторий

- **GitHub:** https://github.com/nldever/mpanel
- **Releases:** https://github.com/nldever/mpanel/releases
