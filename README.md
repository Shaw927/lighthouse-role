# lighthouse-role

Ansible role для установки и настройки [LightHouse](https://github.com/VKCOM/lighthouse) — веб-интерфейса для ClickHouse от VK.

## Requirements

- Ubuntu / Debian
- nginx (устанавливается автоматически)

## Role Variables

### defaults/main.yml (можно переопределить)

| Переменная | Значение по умолчанию | Описание |
|---|---|---|
| `lighthouse_version` | `master` | Ветка/тег LightHouse |
| `lighthouse_web_root` | `/var/www/lighthouse` | Путь к статике |
| `lighthouse_http_port` | `8080` | Порт nginx |

### vars/main.yml (внутренние)

| Переменная | Описание |
|---|---|
| `lighthouse_zip_url` | URL для скачивания архива |
| `nginx_conf_path` | Путь к конфигу nginx |
| `nginx_conf_link` | Симлинк в sites-enabled |

## Dependencies

Нет внешних зависимостей. nginx устанавливается внутри роли.

## Example Playbook

```yaml
- hosts: lighthouse
  become: true
  roles:
    - lighthouse-role
```

## Tags

| Тег | Описание |
|---|---|
| `packages` | Установка nginx и unzip |
| `download` | Скачивание и распаковка LightHouse |
| `config` | Деплой конфигурации nginx |
| `service` | Управление сервисом |

## License

MIT
