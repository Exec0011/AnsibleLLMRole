# GPU-сервер с LLM на Ansible

Playbook делает из чистого сервера с Ubuntu и видеокартой NVIDIA LLM-сервис
с API, совместимым с OpenAI. Он ставит драйвер, Docker и NVIDIA Container
Toolkit, запускает модель через llama.cpp и закрывает
её nginx'ом с HTTPS и токеном. В конце playbook сам задаёт модели вопрос
и проверяет, что она ответила.

![Архитектура](docs/architecture.svg)

## Что нужно

На машине, откуда запускаем:
- Ansible (ansible-core 2.15 или новее)
- коллекция community.docker -- ставится из requirements.yml

На сервере:
- Ubuntu 22.04 или 24.04
- видеокарта NVIDIA (без неё всё тоже работает, но модель крутится на процессоре).
  Подходит и WSL2 на Windows с видеокартой: тогда драйвер даёт Windows
- доступ по SSH и sudo
- место на диске: около 31 ГБ под модель плюс образ llama.cpp
- для Qwen 4 — видеокарта от 16 ГБ и от 16 ГБ оперативной памяти

## Запуск

```bash
ansible-galaxy collection install -r requirements.yml

cp inventory/hosts.yml.example inventory/hosts.yml           # адрес сервера
cp group_vars/all/vault.yml.example group_vars/all/vault.yml
openssl rand -hex 32                                          # токен — вписать в vault.yml
ansible-vault encrypt group_vars/all/vault.yml                # придумать пароль

ansible-playbook site.yml --ask-vault-pass
```

Playbook можно запускать сколько угодно раз: если на сервере уже всё
как надо, он ничего не трогает (`changed=0`).

Можно запускать по частям:

```bash
ansible-playbook site.yml --tags gpu --ask-vault-pass      # только драйвер и toolkit
ansible-playbook site.yml --tags llm --ask-vault-pass      # только стек: llama.cpp + nginx
ansible-playbook site.yml --tags smoke --ask-vault-pass    # только проверка API
```

Модель меняется в `group_vars/all/main.yml`: `llm_model_repo` — репозиторий
GGUF на Hugging Face и квант, `llm_model` — имя модели в API. Сейчас там
Qwen4-35B-A3B в кванте `UD-Q3_K_XL`, рассчитанном на видеокарту с 16 ГБ.
Часть модели, которая не поместилась в видеопамять, работает на процессоре.

При первом запуске качается около 31 ГБ. Ход скачивания видно так:

```bash
docker logs -f llm-backend
```

После 10 минут без запросов модель выгружается из памяти, а следующий запрос
загружает её снова, поэтому первый ответ приходит с задержкой. Время задаёт
`llm_idle_unload_seconds` (`-1` — не выгружать). Остальные настройки лежат в
`roles/llm/defaults/main.yml`.

## Что делает каждая роль

| Роль | Что делает |
|---|---|
| `preflight` | Проверяет, что это Ubuntu 22.04/24.04, и ищет видеокарту NVIDIA: на шине PCI, а в WSL — по `nvidia-smi` от драйвера Windows. От результата зависит, ставить ли драйвер |
| `base` | Ставит базовые пакеты: curl, jq, htop и т.д. |
| `nvidia_driver` | Ставит серверный драйвер через `ubuntu-drivers`, перезагружает сервер, проверяет `nvidia-smi`. Запрещает ночным автообновлениям трогать драйвер. Только если есть GPU и это не WSL |
| `nvidia_container_toolkit` | Ставит toolkit, через который контейнеры получают доступ к GPU. Только если есть GPU |
| `docker` | Ставит Docker из официального репозитория. Настраивает зеркало для образов, ротацию логов и `live-restore`, а при GPU ещё runtime nvidia |
| `llm` | Поднимает в Docker Compose два контейнера: llama.cpp с моделью и nginx перед ним. Ждёт, пока модель скачается и загрузится |
| `smoke_test` | Проверяет API как клиент: без токена должно быть 401, с токеном модель должна ответить |

Наружу открыт только nginx на 443. llama.cpp слушает `127.0.0.1:8080`:
из сети к нему не попасть. На самой машине он доступен без токена, там же
открывается встроенный веб-чат: http://localhost:8080.

## Пример запроса к API

API такой же, как у OpenAI, поэтому подходит любой OpenAI-клиент.

```bash
curl -sk https://АДРЕС_СЕРВЕРА/v1/chat/completions \
  -H "Authorization: Bearer ТОКЕН_ИЗ_VAULT" \
  -H "Content-Type: application/json" \
  -d '{"model": "qwen4", "messages": [{"role": "user", "content": "Что такое Docker? Ответь одним предложением."}]}'
```

Ответ (сокращённо):

```json
{
  "model": "qwen4",
  "choices": [
    {
      "message": { "role": "assistant", "content": "Docker - это ..." },
      "finish_reason": "stop"
    }
  ],
  "usage": { "prompt_tokens": 42, "completion_tokens": 30, "total_tokens": 72 }
}
```

Qwen 4 сначала размышляет, а потом отвечает. Чтобы получить ответ сразу, добавь в
запрос `"chat_template_kwargs": {"enable_thinking": false}`.

Текст ответа лежит в `choices[0].message.content`. Чтобы получить только его:

```bash
curl -sk ... | jq -r '.choices[0].message.content'
```

Флаг `-k` нужен, потому что сертификат self-signed: playbook генерирует его
сам, и curl ему не доверяет. С нормальным сертификатом `-k` не нужен.

Список моделей:

```bash
curl -sk https://АДРЕС_СЕРВЕРА/v1/models -H "Authorization: Bearer ТОКЕН_ИЗ_VAULT"
```

## Как проверить, что всё работает

Сначала автоматически: последняя роль `smoke_test` задаёт модели вопрос через
nginx с токеном и печатает ответ. Если playbook закончился с `failed=0`
и в конце есть ответ модели, всё работает.

Руками на сервере:

```bash
docker ps                      # llm-backend (healthy) и llm-gateway
docker logs llm-gateway        # access-лог nginx, токенов там нет
docker logs llm-backend        # логи llama.cpp
```

Проверка защиты:

```bash
# без токена — 401
curl -sk -o /dev/null -w "%{http_code}\n" https://АДРЕС_СЕРВЕРА/v1/models

# с неправильным токеном — 401
curl -sk -o /dev/null -w "%{http_code}\n" https://АДРЕС_СЕРВЕРА/v1/models -H "Authorization: Bearer неправильный"

# служебный API llama.cpp снаружи закрыт — 404
curl -sk -o /dev/null -w "%{http_code}\n" https://АДРЕС_СЕРВЕРА/props -H "Authorization: Bearer ТОКЕН_ИЗ_VAULT"
```

Лимит запросов: 10 в секунду на токен плюс запас 20. Если отправить
40 запросов разом, у меня 21 прошёл (200), а остальные 19 получили 429:

```bash
for i in $(seq 40); do curl -sk -o /dev/null -w "%{http_code}\n" https://АДРЕС_СЕРВЕРА/v1/models -H "Authorization: Bearer ТОКЕН_ИЗ_VAULT" & done | sort | uniq -c; wait
```

Автозапуск: у контейнеров `restart: unless-stopped`, Docker включён в
автозагрузку. Перезагрузи сервер, и стек поднимется сам.

## GPU, CPU и как я это проверял

`preflight` ищет видеокарту NVIDIA двумя способами:
- на обычном сервере через `/sys/bus/pci/devices/*/vendor` (код
  производителя NVIDIA 0x10de);
- в WSL видеокарта на PCI не видна, её отдаёт драйвер Windows. Поэтому
  отдельно проверяется, есть ли `/usr/lib/wsl/lib/nvidia-smi`.

Если видеокарты нет, роли `nvidia_driver` и `nvidia_container_toolkit`
пропускаются, а llama.cpp работает на процессоре. Остальное (Docker, nginx,
токен, проверки) работает так же. Если это WSL, пропускается только роль
драйвера: ставить Linux-драйвер в WSL нельзя, это ломает доступ к GPU.

Проверял на своём компьютере: Ubuntu 24.04 в WSL2, видеокарта RTX 5080
(16 ГБ), 32 ГБ оперативной памяти, из них WSL доступно 15 ГБ. Модель
Qwen4-35B-A3B, квант `UD-Q3_K_XL`. Что работает:

1. Playbook сам определяет режим «GPU в WSL», ставит Docker и NVIDIA
   Container Toolkit, скачивает модель и получает от неё ответ. Повторный
   запуск даёт `changed=0`.
2. Скорость ответа 55–70 токенов в секунду. Модель занимает почти всю
   видеопамять: вместе с рабочим столом Windows 15,4 ГБ из 16.
3. После 10 минут простоя модель выгружается: занятая видеопамять падает
   с 15,4 до 1,6 ГБ. Первый запрос после этого занимает около 18 секунд.
4. Без токена API отвечает 401, служебный `/props` через nginx — 404.
5. Предпросмотр изменений без применения:

   ```bash
   ansible-playbook site.yml --check --diff --tags docker,llm --ask-vault-pass
   ```

В WSL дистрибутив без активности засыпает вместе с контейнерами. Чтобы API
не пропадал, нужен файл `C:\Users\ИМЯ\.wslconfig`, а после него
`wsl --shutdown`:

```ini
[general]
instanceIdleTimeout=-1

[wsl2]
vmIdleTimeout=-1
```

Что не проверено:
- установка Linux-драйвера (роль `nvidia_driver`). В WSL она по правилам
  пропускается, а отдельного сервера с GPU у меня нет. На целевом сервере
  после первого прогона стоит посмотреть `nvidia-smi`: при запросе к модели
  видеопамять должна быть занята;
- работа Qwen 4 без видеокарты, только на процессоре.

## Что можно улучшить

- Мониторинг. Сейчас его нет. Я бы добавил dcgm-exporter (метрики GPU:
  загрузка, видеопамять, температура, ошибки XID) и node-exporter (CPU,
  память, диск) и завёл алерты в VictoriaMetrics. Нюанс: образ dcgm-exporter
  лежит в nvcr.io, а он из России отвечает 403. Из OVH или DigitalOcean
  проблемы не будет.
- Зависший контейнер. Docker перезапускает упавший контейнер, но не
  зависший: статус unhealthy ни к чему не приводит. Нужен watchdog
  (например, systemd-таймер, который перезапускает unhealthy-контейнеры)
  или переход на Swarm, где это работает из коробки.
- Нормальный сертификат вместо self-signed: свой или Cloudflare перед
  сервером. Тогда клиентам не нужен `-k`.
- Firewall. Сейчас на сервере его нет. Важная деталь: порты, которые
  публикует Docker, обходят ufw, поэтому внутренние порты в compose
  привязаны к 127.0.0.1, и так надо оставить.
- Если клиентов станет много, вместо списка токенов в nginx поставить
  LiteLLM Proxy: у каждого клиента свой ключ, лимиты и учёт токенов.
- Секреты из Infisical вместо ansible-vault, раз он уже есть в стеке.
- Под нагрузкой заменить llama.cpp на vLLM: он лучше держит много запросов
  одновременно. API у него тот же, клиентам ничего менять не придётся.
  Но Qwen4-35B-A3B в vLLM требует около 40 ГБ видеопамяти.
- Несколько GPU-серверов: тот же playbook на группу хостов и балансировщик
  перед ними.
