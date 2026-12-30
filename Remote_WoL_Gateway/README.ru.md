# Remote WoL Gateway

[English](README.md) · **Русский** · [DSN Tools](../README.ru.md)

Remote WoL Gateway позволяет проверить доступность одного компьютера и разбудить его через HTTP API. Шлюз отправляет пакет Wake-on-LAN из своей сети или через отдельный узел по SSH.

## Функции

Шлюз проверяет доступность по ICMP или TCP. Если компьютер уже отвечает, повторный пакет не отправляется. Пока идет пробуждение, можно запрашивать состояние, но второе пробуждение будет отклонено.

## Системные требования

- Linux, Python 3.10 или новее и systemd. Целевой компьютер должен поддерживать Wake-on-LAN.
- Для локальной отправки нужен доступ к широковещательному адресу IPv4, для ICMP — `/usr/bin/ping`.
- Для SSH нужны `/usr/bin/ssh`, выделенный ключ, проверенный `known_hosts` и [скрипт отправки](remote-wol-sender) в сети цели.

## Установка

Команды для первой установки выполняются из `Remote_WoL_Gateway`. При обновлении нужно сохранить существующий файл настроек.

```sh
sudo useradd --system --home-dir /nonexistent --shell /usr/sbin/nologin remote-wol-gateway
sudo install -m 0755 remote-wol-gateway /usr/local/sbin/remote-wol-gateway
sudo install -d -o remote-wol-gateway -g remote-wol-gateway -m 0700 /etc/remote-wol-gateway
sudo install -m 0600 remote-wol-gateway.env.example /etc/remote-wol-gateway/remote-wol-gateway.env
sudo install -m 0644 remote-wol-gateway.service /etc/systemd/system/remote-wol-gateway.service
```

## Развертывание

В `/etc/remote-wol-gateway/remote-wol-gateway.env` задать уникальный `WOL_TOKEN` из 32 или более печатных символов ASCII без пробелов, `WOL_TARGET_IP` и `WOL_TARGET_MAC`. Для генерации токена подойдет `openssl rand -hex 32`. По умолчанию шлюз слушает `127.0.0.1:18080` и проверяет цель через ping. Должен быть включен хотя бы один способ проверки.

> [!WARNING]
> Шлюз принимает Bearer-токен по обычному HTTP. Для удаленного доступа нужен доверенный туннель или HTTPS-прокси. Для самого шлюза используйте петлевой адрес `127.0.0.1`.

<details>
<summary>Параметры шлюза и проверки доступности</summary>

[Шаблон конфигурации](remote-wol-gateway.env.example)

| Переменная | Обязательна | По умолчанию | Назначение |
|---|---:|---|---|
| `WOL_TOKEN` | да | — | Случайный токен из 32 или более символов ASCII |
| `WOL_TARGET_IP` | да | — | IPv4-адрес цели для проверок |
| `WOL_TARGET_MAC` | да | — | MAC-адрес цели |
| `WOL_TARGET_NAME` | нет | `target` | Имя в ответах API |
| `WOL_BIND` / `WOL_PORT` | нет | `127.0.0.1` / `18080` | IPv4-адрес и порт |
| `WOL_WAIT_SECONDS` | нет | `60` | Максимальное ожидание подтверждения после отправки |
| `WOL_PROBE_INTERVAL_SECONDS` | нет | `2` | Задержка между проверками |
| `WOL_CHECK_PING` | нет | `true` | Включить ICMP-проверку |
| `WOL_CHECK_PORTS` | нет | пусто | TCP-порты через запятую |
| `WOL_SEND_MODE` | нет | `local` | `local` или `ssh` |
| `WOL_BROADCAST_IP` / `WOL_BROADCAST_PORT` | нет | `255.255.255.255` / `9` | Получатель локального UDP |
| `WOL_SSH_HOST`, `WOL_SSH_USER` | SSH | — | Адрес и учетная запись узла отправки |
| `WOL_SSH_KEY`, `WOL_SSH_KNOWN_HOSTS` | SSH | — | Пути к закрытому ключу и файлу ключей узла |
| `WOL_SSH_INTERFACE` | SSH | — | Интерфейс на отправляющем хосте |
| `WOL_SSH_EXECUTABLE` | нет | `/usr/local/sbin/remote-wol-sender` | Путь к скрипту на узле отправки |

</details>

<details>
<summary>Отправка через SSH</summary>

Для `WOL_SEND_MODE=ssh` разместить закрытый ключ и `known_hosts` в `/etc/remote-wol-gateway` с доступом только для сервисной учетной записи. На отправляющем узле установить скрипт.

```sh
sudo install -m 0755 remote-wol-sender /usr/local/sbin/remote-wol-sender
```

В `authorized_keys` ограничить выделенный публичный ключ этой командой. Вместо заполнителя нужен фактический открытый ключ.

```text
restrict,command="/usr/local/sbin/remote-wol-sender" ssh-ed25519 AAAA...
```

Учетной записи нужны `/usr/sbin/ip` и право запускать `/usr/sbin/ether-wake` на выбранном интерфейсе. Вызов `remote-wol-sender --check <interface>` через тот же SSH-ключ проверяет доступность скрипта, утилиты и интерфейса без отправки пакета.

</details>

После настройки запустить службу и проверить ответ `GET /status`.

```sh
sudo systemctl daemon-reload
sudo systemctl enable --now remote-wol-gateway.service
sudo journalctl -u remote-wol-gateway.service
```

## Данные

Сервис возвращает JSON и не ведет постоянную базу запросов. Заголовок авторизации и токен не записываются в журнал шлюза.

### Обмен данными

| Запрос | Результат |
|---|---|
| `GET /status` | `200` с результатами проверок. Доступность цели показывает `online` |
| `POST /wol` | `200` — цель отвечает, `202` — пакет отправлен, ответа пока нет, `409` — пробуждение уже идет, `502` — ошибка отправки |

Для обоих запросов требуется `Authorization: Bearer <token>`. Ошибка авторизации возвращает `401`, неизвестный путь — `404`, неподходящий метод — `405`.

## Использование

### Примеры

Проверка состояния в Bash с вводом токена без отображения на экране.

```bash
read -rsp 'WoL token: ' WOL_TOKEN
echo
printf 'Authorization: Bearer %s\n' "$WOL_TOKEN" | curl -H @- http://127.0.0.1:18080/status
```

Для пробуждения в той же оболочке выполнить отдельный запрос. Если нужна только проверка, очистить переменную командой `unset WOL_TOKEN`.

```bash
printf 'Authorization: Bearer %s\n' "$WOL_TOKEN" | curl -X POST -H @- http://127.0.0.1:18080/wol
unset WOL_TOKEN
```

### Обновление и удаление

Перед удалением отключить и остановить службу, затем удалить ее файл systemd, исполняемый файл, каталог настроек и привязку ключа на отправляющем узле.

### Устранение неполадок

Ответ `202` означает, что время ожидания истекло. Стоит повторить `GET /status`. Если ICMP заблокирован, задать в `WOL_CHECK_PORTS` доступный TCP-порт. Даже успешная проверка не гарантирует готовности всех служб компьютера.

## Разработка

### Проверка

```sh
python3 -m unittest discover -s tests -v
```
