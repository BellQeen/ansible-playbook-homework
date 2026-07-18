# Ansible Playbook: ClickHouse, Vector, Lighthouse

## Описание проекта

Данный проект содержит Ansible Playbook для автоматической установки и настройки стека мониторинга:

- **ClickHouse** — система управления базами данных для хранения и обработки логов;
- **Vector** — агент сбора и передачи логов;
- **Lighthouse** — веб-интерфейс для просмотра данных из ClickHouse.

В проекте используются Ansible роли:

- `clickhouse` — внешняя роль из Ansible Galaxy;
- `vector` — собственная роль для установки и настройки Vector;
- `lighthouse` — собственная роль для установки и настройки Lighthouse.

---

## Требования

Перед запуском необходимо установить:

- Ansible версии **2.10+**;
- SSH-доступ к целевым серверам;
- Ubuntu 20.04 / 22.04 / 24.04 на целевых хостах.

Проверка версии Ansible:

```bash
ansible --version
```

---

## Структура проекта

```
ansible-roles-homework/
├── inventory/
│   └── prod.yml
│
├── roles/
│   ├── clickhouse/
│   ├── vector/
│   └── lighthouse/
│
├── requirements.yml
├── site.yml
└── README.md
```

---

## Inventory

Файл инвентаризации:

```
inventory/prod.yml
```

Содержит три группы серверов:

```yaml
all:
  children:
    clickhouse:
      hosts:
        clickhouse-01:
          ansible_host: <CLICKHOUSE_IP>

    vector:
      hosts:
        vector-01:
          ansible_host: <VECTOR_IP>

    lighthouse:
      hosts:
        lighthouse-01:
          ansible_host: <LIGHTHOUSE_IP>
```

Назначение серверов:

| Группа | Назначение |
|--------|------------|
| clickhouse | Сервер ClickHouse |
| vector | Сервер Vector |
| lighthouse | Сервер Lighthouse |

---

## Установка ролей

Роли описаны в файле:

```
requirements.yml
```

Установка ролей:

```bash
ansible-galaxy install -r requirements.yml -p roles
```

Проверка установленных ролей:

```bash
ansible-galaxy role list --roles-path roles
```

Ожидаемый результат:

```
clickhouse, 1.13
vector, 1.0.0
lighthouse, 1.0.0
```

---

## Используемые роли

### ClickHouse

Источник:

```
https://github.com/AlexeySetevoi/ansible-clickhouse
```

Версия:

```
1.13
```

Назначение:

- установка ClickHouse Server;
- настройка конфигурации;
- запуск сервиса;
- создание базы данных.

---

### Vector

Источник:

```
https://github.com/BellQeen/vector-role
```

Версия:

```
1.0.0
```

Назначение:

- установка Vector;
- настройка конфигурации;
- запуск systemd-сервиса.

Основные параметры:

| Переменная | Описание |
|------------|----------|
| `vector_version` | Версия Vector |
| `vector_config_path` | Путь к конфигурации Vector |

---

### Lighthouse

Источник:

```
https://github.com/BellQeen/lighthouse-role
```

Версия:

```
1.0.0
```

Назначение:

- установка Nginx;
- загрузка Lighthouse;
- настройка виртуального хоста Nginx;
- запуск веб-интерфейса.

Основные параметры:

| Переменная | Значение по умолчанию | Описание |
|------------|----------------------|----------|
| `lighthouse_repo` | `https://github.com/VKCOM/lighthouse.git` | Репозиторий Lighthouse |
| `lighthouse_path` | `/var/www/lighthouse` | Каталог установки |
| `lighthouse_version` | `master` | Версия репозитория |

---

## Запуск Playbook

Перед первым запуском установите роли:

```bash
ansible-galaxy install -r requirements.yml -p roles
```

Запуск установки:

```bash
ansible-playbook -i inventory/prod.yml site.yml
```

---

## Проверка работы

### Проверка ClickHouse

Подключение:

```bash
clickhouse-client
```

Проверка версии:

```sql
SELECT version();
```

---

### Проверка Vector

Статус сервиса:

```bash
systemctl status vector
```

Проверка конфигурации:

```bash
sudo vector validate /etc/vector/vector.yaml
```

---

### Проверка Lighthouse

Статус Nginx:

```bash
systemctl status nginx
```

Проверка HTTP-ответа:

```bash
curl -I http://localhost
```

Ожидаемый результат:

```
HTTP/1.1 200 OK
```

---

## Идемпотентность

Playbook является идемпотентным.

При повторном запуске:

```bash
ansible-playbook -i inventory/prod.yml site.yml
```

Ansible не выполняет лишних изменений:

```
changed=0
failed=0
```

---

## Версии ролей

| Роль | Версия |
|------|--------|
| clickhouse | 1.13 |
| vector | 1.0.0 |
| lighthouse | 1.0.0 |

---

## Автор

Maksim Bulaev

## Лицензия

MIT
