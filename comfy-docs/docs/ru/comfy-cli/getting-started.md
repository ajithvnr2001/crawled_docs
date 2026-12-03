---
url: https://docs.comfy.org/ru/comfy-cli/getting-started/
title: \u041d\u0430\u0447\u0430\u0442\u044c \u0440\u0430\u0431\u043e\u0442\u0443 \u0441 Comfy CLI - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-03T08:48:23.509133+00:00
---

# Начать работу с Comfy CLI - ComfyUI

> Source: https://docs.comfy.org/ru/comfy-cli/getting-started/

## На этой странице

Наверх

  * Обзор
  * Установить CLI
  * Быстрая настройка (рекомендуется)
  * Установить ComfyUI (локально)
  * Запуск ComfyUI (локально)
  * Comfy Cloud
  * Генерировать с помощью партнёрских узлов
    * Предварительные требования
    * Первая генерация
    * Распространённые модели
    * Поиск моделей
    * Редактирование изображений с референсами
    * Генерация видео (асинхронные задания)
    * Вывод JSON для скриптов
  * Запустить рабочие процессы
  * Начать с шаблона
  * Редактирование рабочих процессов на месте
  * Поиск узлов и моделей
  * Загрузить и скачать файлы
  * Управлять пользовательскими узлами
  * Управление моделями (локально)
  * JSON-вывод для скриптов и агентов
  * Навыки агента
  * Внести вклад
  * Аналитика



Comfy CLI

# Начать работу с Comfy CLI

Копировать страницуКопировать страницу

Установите comfy-cli, настройте локальную или облачную маршрутизацию, генерируйте с партнёрскими узлами и запускайте рабочие процессы из терминала.

Копировать страницуКопировать страницу

## Обзор

`comfy-cli` — это [инструмент командной строки](https://github.com/Comfy-Org/comfy-cli), который упрощает установку Comfy и управление ею, а также даёт вам скриптовый доступ ко всей экосистеме ComfyUI одной командой, локально или в облаке. Он выполняет три основные функции:

  1. **Управлять локальной установкой ComfyUI** : устанавливать, запускать, обновлять, создавать снимки и выполнять бисекцию ComfyUI и пользовательских узлов.
  2. **Получать доступ к размещённым партнёрским узлам** : генерировать изображения, видео, аудио и 3D от таких провайдеров, как Seedance, Nano Banana (Gemini), Grok, Flux, Ideogram, DALL·E, Recraft, Stability, Kling, Luma, Runway, Pika, Vidu, Hailuo, Moonvalley и других, одной командой.
  3. **Запускать полные рабочие процессы в Comfy Cloud** : отправлять графы рабочих процессов, просматривать галерею отобранных шаблонов, редактировать рабочие процессы по слотам и отслеживать задания до завершения без локального GPU.



**Две среды, один CLI.** Каждая команда автоматически определяет, где выполняться. Если вход в Comfy Cloud выполнен, команды направляются в **облако** ; в противном случае они выполняются на вашем **локальном** сервере. Переопределить для отдельного вызова можно с помощью `--where local|cloud`, переменной окружения `COMFY_WHERE` или закрепить выбор с помощью `comfy set-default --where cloud`.

## Установить CLI

pip

homebrew
    
    
    pip install comfy-cli
    
    
    
    brew tap Comfy-Org/comfy-cli
    brew install comfy-org/comfy-cli/comfy-cli
    

Чтобы получить подсказки автодополнения оболочки:
    
    
    comfy --install-completion
    

## Быстрая настройка (рекомендуется)

Новое в последних версиях: единый интерактивный мастер, который за один шаг настраивает маршрутизацию, авторизацию и навыки агента.
    
    
    comfy setup
    

Он проведёт вас через выбор цели маршрутизации (локальной или облачной), **вход через браузер (OAuth)** , выбор каталога проекта и, при желании, установку навыков агента. Это рекомендуемый способ. Вход в браузере открывается автоматически, копировать ключи не нужно.
    
    
    comfy setup --where cloud
    

**Неинтерактивный режим (только для CI).** Для OAuth через браузер требуется интерактивная сессия. Для CI, devcontainer-ов и установки скриптами, где браузер недоступен, передайте вместо этого API-ключ:
    
    
    comfy setup --where cloud --api-key comfyui-... --non-interactive
    

Флаг| Назначение  
---|---  
`--where local|cloud`| Цель маршрутизации; пропускает запрос  
`--project-dir`| Каталог для рабочих процессов, входов и выходов  
`--api-key`|  _(Необязательно)_ API-ключ Comfy Cloud для headless/CI; подразумевает `--where cloud`  
`-y, --non-interactive`| Без запросов. Всё задаётся флагами  
`--skip-skills`| Не устанавливать навыки агента  
`--skip-verify`| Пропустить проверку подключения  
  
## Установить ComfyUI (локально)

Создайте виртуальную среду с Python 3.10 или новее.

conda

venv
    
    
    conda create -n comfy-env python=3.11
    conda activate comfy-env
    
    
    
    python3 -m venv comfy-env
    source comfy-env/bin/activate
    

Установить ComfyUI
    
    
    comfy install
    

`comfy install` спрашивает, какой у вас GPU, и устанавливает подходящую сборку PyTorch. Ответьте на запрос или передайте флаг GPU для установки без участия пользователя:

Платформа| Что устанавливает `comfy install`| Что ещё потребуется  
---|---|---  
NVIDIA| PyTorch со средой выполнения CUDA (pip-пакет)| Актуальный драйвер GPU (не полный CUDA Toolkit)  
AMD Linux| PyTorch-пакеты ROCm| Драйвер или стек AMD GPU с поддержкой ROCm для этих пакетов  
AMD Windows| `torch-directml`| ComfyUI больше не поддерживает DirectML. Установите вместо этого сборку PyTorch с ROCm; для неё нужен AMD GPU RDNA 2 или новее (см. [системные требования](https://docs.comfy.org/ru/installation/system_requirements))  
Apple silicon| Ночные сборки PyTorch (индекс CPU; Metal/MPS)| macOS на Apple silicon  
Intel Arc| PyTorch-пакеты XPU| Совместимый Intel Arc GPU или стек XPU  
CPU| PyTorch-пакеты для CPU| Дискретная видеокарта не требуется  
  
## Запуск ComfyUI (локально)
    
    
    comfy launch
    

Запуск в фоне с последующей остановкой:
    
    
    comfy launch --background
    comfy stop
    

Проверьте, какое рабочее пространство выбрано и что установлено:
    
    
    comfy which
    comfy env
    

## Comfy Cloud

Запускайте рабочие процессы и партнёрские узлы на хостинговых GPU Comfy. Локальная установка не требуется.
    
    
    comfy cloud login          # вход через браузер (OAuth + PKCE)
    comfy cloud whoami         # показать статус входа, метод аутентификации, базовый URL
    comfy cloud logout         # очистить локальную сессию
    

После входа команды автоматически направляются в облако. **РЕКОМЕНДУЕТСЯ вход через браузер (OAuth).** Ключами управлять не нужно, а CLI сам обновляет токены за вас. Чтобы указать пользовательское окружение (например, предпросмотр PR) до входа:
    
    
    comfy cloud set-base-url https://my-preview.comfy.org
    

**API-ключ необязателен.** API-ключ нужен только для headless- или CI-использования, где вход через браузер невозможен. Это запасной вариант, а не вариант по умолчанию:
    
    
    export COMFY_API_KEY=comfyui-...   # или передайте --api-key при каждом вызове
    

**Время жизни сессии.** Токены облачной сессии недолговечны (~1 ч). CLI обновляет их по требованию автоматически. Если команда сообщает `cloud_unauthorized`, выполните `comfy cloud login` снова.

## Генерировать с помощью партнёрских узлов

**`comfy generate` находится в статусе БЕТА.** Названия флагов, псевдонимы моделей и форматы вывода могут измениться. Лежащие в основе партнёрские эндпоинты стабильны. Оставляйте обратную связь в [репозитории comfy-cli на GitHub](https://github.com/Comfy-Org/comfy-cli/issues).

Самый быстрый способ вызвать [партнёрские узлы](https://docs.comfy.org/ru/tutorials/partner-nodes/overview) Comfy из терминала или скрипта. Он обращается к тем же размещённым эндпоинтам, что и рабочие процессы ComfyUI, но в виде отдельных вызовов CLI. Идеально подходит для пакетных заданий, быстрых экспериментов и автоматизации, где полный граф ComfyUI не нужен.

### Предварительные требования

  * Активная сессия Comfy Cloud через `comfy cloud login` (браузерный OAuth), **или** [Comfy API-ключ](https://docs.comfy.org/ru/development/api-development/getting-an-api-key) (`--api-key` / `COMFY_API_KEY`) для работы без графического интерфейса или в CI
  * [Кредиты](https://docs.comfy.org/ru/interface/credits) на вашем аккаунте
  * _Необязательно:_ [Просмотреть партнёрские узлы и цены за вызов](https://docs.comfy.org/ru/tutorials/partner-nodes/pricing)



### Первая генерация
    
    
    comfy generate flux-pro \
        --prompt "a cat on the moon, cinematic lighting" \
        --width 1024 --height 1024 \
        --download cat.png
    

CLI загружает локальные файлы, отправляет задачу, опрашивает статус до её завершения и сохраняет результаты.

Сначала узнайте реальные параметры модели. Имена флагов различаются для каждой модели (например, `flux-ultra` принимает `--width`/`--height`; `seedance` принимает `--ratio`/`--resolution`/`--duration`). Всегда проверяйте перед написанием скрипта:
    
    
    comfy generate schema flux-ultra
    

### Распространённые модели

**Nano Banana (Google Gemini): текст в изображение и редактирование:**
    
    
    comfy generate nano-banana \
        --prompt "a watercolor of a sleeping fox" \
        --download fox.png
    
    # Редактирование изображения:
    comfy generate nano-banana \
        --prompt "add a top hat" \
        --image ./cat.png \
        --download edited.png
    
    # Указать вариант модели:
    comfy generate nano-banana \
        --prompt "neon city skyline" \
        --model gemini-3-pro-image-preview \
        --download city.png
    

**FLUX 1.1 Pro Ultra: изображение высокого разрешения по тексту:**
    
    
    comfy generate flux-ultra \
        --prompt "a purple Victorian house in San Francisco, golden hour" \
        --width 896 --height 1152 --seed 11 \
        --download house.png
    

**Seedance (ByteDance): текст в видео и изображение в видео, до 1080p / 12 с:**
    
    
    # Текст в видео:
    comfy generate seedance \
        --prompt "a hummingbird hovering over a flower" \
        --resolution 1080p --duration 5 \
        --download hummingbird.mp4
    
    # Изображение в видео (анимация локального изображения, загружается автоматически):
    comfy generate seedance \
        --model seedance-1-0-pro-250528 \
        --image ./painting.png \
        --ratio 3:4 --resolution 1080p --duration 5 \
        --prompt "the painting gently comes alive, a soft breeze stirs the trees" \
        --download animated.mp4
    

**Grok (xAI): изображения и видео:**
    
    
    comfy generate grok --prompt "a cyberpunk street market at night" --download street.png
    comfy generate grok-edit --prompt "swap the umbrella for a parasol" --image ./photo.jpg --download out.png
    comfy generate grok-video --prompt "a paper plane gliding through a cathedral" --download flight.mp4
    

### Поиск моделей
    
    
    comfy generate list                            # все модели
    comfy generate list --category text-to-video   # фильтровать по категории
    comfy generate list --partner kling            # фильтровать по партнёру
    comfy generate schema flux-kontext             # посмотреть параметры модели
    

### Редактирование изображений с референсами

Передайте пути к локальным файлам. CLI загружает их через хранилище Comfy или при необходимости кодирует в base64:
    
    
    comfy generate nano-banana \
        --prompt "add a top hat" \
        --image ./cat.png \
        --download edited.png
    
    comfy generate flux-kontext \
        --prompt "add a top hat and a monocle" \
        --input_image ./photo.jpg \
        --download out.png
    
    comfy generate ideogram-edit \
        --image cat.png --mask mask.png \
        --prompt "add sunglasses" \
        --rendering_speed TURBO \
        --download edited.png
    

Чтобы загрузить файл один раз и использовать его в нескольких вызовах:
    
    
    comfy generate upload ./photo.jpg     # выводит подписанный URL
    

Загруженные референсные ассеты автоматически удаляются через **24 часа**. Они хранятся в GCS под управлением Comfy с подписанными URL. Для длительных pipeline повторно загружайте их перед каждой задачей. Детали см. в [ссылке](https://docs.comfy.org/ru/comfy-cli/reference).

### Генерация видео (асинхронные задания)

Видеозадачи выполняются асинхронно. По умолчанию CLI блокируется и опрашивает статус:
    
    
    comfy generate seedance \
        --prompt "a hummingbird hovering over a flower" \
        --resolution 1080p --duration 5 \
        --download hummingbird.mp4
    
    comfy generate kling \
        --prompt "a paper boat drifting on a river at dusk" \
        --duration 5 \
        --download boat.mp4
    

Немедленно вернуть управление с `--async`, а затем продолжить позже:
    
    
    comfy generate luma --prompt "neon koi swimming through clouds" --aspect_ratio 16:9 --async
    # выводит идентификатор задачи; продолжить с помощью:
    comfy generate resume luma <job_id> --download out.mp4
    

### Вывод JSON для скриптов

Выводите необработанные ответы API для интеграции в pipeline:
    
    
    comfy generate dalle --prompt "a watercolor whale" --json | jq '.data[0].url'
    

Полный список команд, флагов и псевдонимов моделей см. в [справочнике](https://docs.comfy.org/ru/comfy-cli/reference).

## Запустить рабочие процессы

Помимо одиночных вызовов партнёрских узлов, `comfy run` отправляет полный граф рабочего процесса ComfyUI. Команда принимает JSON как в формате API, так и в экспортированном UI-формате (UI-рабочие процессы преобразуются в формат API на стороне клиента), и, как и любая другая команда, направляет запрос локально или в облако. По умолчанию она работает **асинхронно** : возвращает `prompt_id` за миллисекунды, а фоновый наблюдатель отслеживает прогресс. Передайте `--wait`, чтобы вместо этого дождаться завершения.
    
    
    # Отправить; сразу возвращает prompt_id
    RES=$(comfy --json run --workflow my_workflow.json)
    PROMPT_ID=$(echo "$RES" | jq -r .data.prompt_id)
    
    # Отслеживать до конечного состояния, затем собрать выходы
    comfy --json jobs watch "$PROMPT_ID" | comfy download
    

Нужен один блокирующий вызов? Используйте `--wait`:
    
    
    comfy run --workflow my_workflow.json --wait | comfy download
    

Отслеживание заданий и управление ими:
    
    
    comfy jobs ls                 # локальные асинхронные отправки + очередь и история сервера
    comfy jobs status <prompt_id> # одна задача
    comfy jobs wait <id1> <id2>   # блокироваться, пока ВСЕ не достигнут конечного состояния
    comfy jobs cancel <prompt_id> # идемпотентно
    

Проверяйте перед отправкой. Отлавливайте неизвестные узлы, отсутствующие модели и ошибки в соединениях между узлами до того, как потратите облачные ресурсы:
    
    
    comfy validate --workflow my_workflow.json
    

## Начать с шаблона

Подобранная галерея `Comfy-Org/workflow_templates` — самый быстрый способ получить проверенный рабочий процесс для конкретной задачи. Строить с нуля не нужно.
    
    
    comfy templates ls --type image --tag "Text to Image"   # просмотреть
    comfy templates show <name>                              # полные метаданные
    comfy templates fetch <name> --out my.json               # получить JSON рабочего процесса
    

Скачанный JSON имеет формат интерфейса. `comfy run --where cloud` автоматически преобразует его в формат API при отправке.

## Редактирование рабочих процессов на месте

`comfy workflow` открывает доступ к слотам, которые может менять агент, в любом рабочем процессе фронтенд-формата и позволяет переопределять их. Без ручной правки JSON.
    
    
    comfy workflow slots my.json                 # список адресуемых слотов
    comfy workflow set-slot my.json 6.text="a fox in the snow"
    comfy workflow vary my.json \
        --slot positive.text='["a cat","a dog","a fox"]' \
        --out-dir ./variants                     # разветвить на N вариантов
    

Сохранённые рабочие процессы в Comfy Cloud:
    
    
    comfy workflow list                          # ваши сохранённые рабочие процессы
    comfy workflow get <id> --out my.json
    comfy workflow save my.json --name "My Flow"
    comfy workflow delete <id>
    

Для сложных многошаговых конвейеров собирайте небольшие переиспользуемые фрагменты в один граф:
    
    
    comfy workflow compose blueprints/my_pipeline.yaml -o workflows/my_pipeline.json
    comfy workflow decompose my.json             # обратная операция: спроецировать рабочий процесс в фрагмент
    

## Поиск узлов и моделей

Просматривайте всё, что доступно на выбранном бэкенде. **Узлы:**
    
    
    comfy nodes search "checkpoint"              # нечёткий поиск
    comfy nodes show KSampler                    # полная схема: входы, выходы, значения по умолчанию
    comfy nodes ls --produces IMAGE --limit 10   # фильтр по типу выхода
    comfy nodes ls --api-only                    # только узлы партнёрского API
    

**Модели:**
    
    
    comfy models list-folders                    # все папки моделей
    comfy models search --text "wan2.2" --type lora
    comfy models show wan2.2_vae.safetensors     # полные метаданные
    

## Загрузить и скачать файлы
    
    
    comfy upload photo.png video.mp4             # → входной каталог сервера
    comfy download <prompt_id>                   # → ./outputs/
    

**Идиоматический конвейер:**
    
    
     comfy run --workflow flux.json --wait | comfy download
    

`comfy download` автоматически читает prompt_id и URL-адреса выходов из stdin конвейера. Извлекать ключи вручную не нужно, `jq` тоже не понадобится.

## Управлять пользовательскими узлами
    
    
    comfy node install <NODE_NAME>
    

Инструмент использует `cm-cli` для установки пользовательских узлов. Подробности см. в [документации ComfyUI Manager по cm-cli](https://github.com/Comfy-Org/ComfyUI-Manager/blob/main/docs/en/cm-cli.md).

## Управление моделями (локально)

Скачивать модели просто:
    
    
    comfy model download --url <url> --relative-path models/checkpoints
    

## JSON-вывод для скриптов и агентов

Каждая команда принимает `--json` и возвращает конверт одинаковой формы, поэтому CLI полностью пригоден для скриптов и агентов:
    
    
    {
      "ok": true,
      "command": "...",
      "version": "1.11.1",
      "where": "local | cloud | null",
      "data": { },
      "error": null
    }
    

Если присутствует `error`, прочитайте `hint` и действуйте по нему:
    
    
    comfy --json run --workflow my.json | jq '.error.hint'
    

Интерфейс для агентов полностью самоописываемый. Выгрузите всё дерево команд, схемы вывода и коды ошибок:
    
    
    comfy --json discover
    

## Навыки агента

Установите встроенные навыки агента Comfy в Claude Code, Cursor и любой инструмент, поддерживающий AGENTS.md, чтобы ваш агент программирования мог напрямую управлять CLI:
    
    
    comfy skills install
    comfy skills list      # comfy, comfy-fragments, comfy-debug, comfy-relay, comfy-director
    comfy skills status    # что установлено и где
    

Это **встроенные навыки CLI** , устанавливаемые командой `comfy skills install`. Они отличаются от репозитория [Comfy Skills](https://github.com/Comfy-Org/comfy-skills/), в котором размещён плагин **comfy-cloud** для Claude Code для [Comfy Cloud MCP](https://docs.comfy.org/ru/agent-tools/mcp).

## Внести вклад

Мы приветствуем ваш вклад. Открывайте проблемы или отправляйте пул-реквесты в [репозитории comfy-cli на GitHub](https://github.com/Comfy-Org/comfy-cli/issues). Дополнительные детали см. в [руководстве для разработчиков](https://github.com/Comfy-Org/comfy-cli/blob/main/CONTRIBUTING.md).

## Аналитика

Отслеживание использования помогает улучшать CLI. Отключить его можно так:
    
    
    comfy tracking disable
    

Снова включить отслеживание:
    
    
    comfy tracking enable
    

Также можно полностью отказаться от отслеживания с помощью переменных окружения `DO_NOT_TRACK` или `COMFY_NO_TELEMETRY`.

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/comfy-cli/getting-started.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/comfy-cli/getting-started)

[Get workspace usage over time](https://docs.comfy.org/ru/api-reference/cloud/billing/get-workspace-usage-over-time)[Справочник команд](https://docs.comfy.org/ru/comfy-cli/reference)
