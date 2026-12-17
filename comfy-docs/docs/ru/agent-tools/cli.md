---
url: https://docs.comfy.org/ru/agent-tools/cli/
title: Comfy CLI: \u0437\u0430\u043f\u0443\u0441\u043a ComfyUI \u0438\u0437 \u0442\u0435\u0440\u043c\u0438\u043d\u0430\u043b\u0430 - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-17T14:02:06.672043+00:00
---

# Comfy CLI: запуск ComfyUI из терминала - ComfyUI

> Source: https://docs.comfy.org/ru/agent-tools/cli/

## На этой странице

Наверх

  * Как это сочетается с MCP
  * Что делает CLI
  * Установка и настройка
  * Предварительные требования для comfy generate
  * Ваша первая генерация
  * Доступные модели
  * Примеры использования
    * Текст в изображение
    * Редактирование изображения (референс)
    * Текст в видео
    * Скрипты с JSON
  * За пределами comfy generate
  * Навыки агента
  * Связанные ресурсы
  * Обратная связь



# Comfy CLI: запуск ComfyUI из терминала

Копировать страницуКопировать страницу

Управляйте Comfy из терминала: локальный ComfyUI, вызовы generate у партнёров и рабочие процессы в Comfy Cloud. Дополняет MCP для скриптов, CI и автоматизации.

Копировать страницуКопировать страницу

[comfy-cli](https://github.com/Comfy-Org/comfy-cli) это инструмент командной строки Comfy. Наряду с [MCP-серверами](https://docs.comfy.org/ru/agent-tools) он даёт агентам и разработчикам ещё один способ управлять Comfy вне интерфейса. Используйте его для **доступа из терминала или скриптов** : пакетные задания, CI-пайплайны, автоматизация рабочих процессов и работа вместе с агентами программирования через встроенные навыки CLI.

**Краткая справка для агентов.** Эта страница представляет собой сокращённый обзор: его достаточно, чтобы сориентироваться вместе с MCP и выполнить типичные вызовы `comfy generate`. Полную **документацию по CLI** (локальная установка, `comfy setup`, `comfy run`, шаблоны, редактирование рабочих процессов, поиск узлов и моделей и многое другое) см. в разделе [Начало работы с Comfy CLI](https://docs.comfy.org/ru/comfy-cli/getting-started).

**`comfy generate` находится в статусе БЕТА.** Названия флагов, псевдонимы моделей и форматы вывода могут измениться. Лежащие в основе партнёрские эндпоинты стабильны. Оставляйте обратную связь в [репозитории comfy-cli на GitHub](https://github.com/Comfy-Org/comfy-cli/issues).

## Как это сочетается с MCP

| Comfy MCP (cloud)| Comfy CLI  
---|---|---  
**Интерфейс**|  Общение с MCP-клиентом (Claude Code, Claude Desktop, …)| Команды терминала и скрипты  
**Лучше всего подходит для**|  Интерактивные рабочие процессы агента в чате| Автоматизация, пакетные запуски, CI, конвейеры командной оболочки  
**Аутентификация**|  OAuth в MCP-клиентах или API-ключ (headless)| `comfy cloud login` (OAuth) или API-ключ (CI)  
**Вывод**|  Возвращается в сеансе чата| Сохраняется на диск (`--download`) или в JSON (`--json`)  
  
Настройка MCP, установка, списки инструментов и методы аутентификации описаны в разделе [Comfy MCP](https://docs.comfy.org/ru/agent-tools/mcp).

## Что делает CLI

  1. **Локальный ComfyUI** : установка, запуск, обновление и управление пользовательскими узлами
  2. **Генерация через партнёров** : `comfy generate` для одноразовых вызовов Партнёрского API генерации изображений, видео, аудио и 3D
  3. **Облачные рабочие процессы** : `comfy run`, шаблоны, редактирование слотов и отслеживание задач в Comfy Cloud



**Две среды, один CLI.** Каждая команда автоматически определяет, где выполняться. Если вход в Comfy Cloud выполнен, команды направляются в **облако** ; в противном случае они выполняются на вашем **локальном** сервере. Переопределить для отдельного вызова можно с помощью `--where local|cloud`, переменной окружения `COMFY_WHERE` или закрепить выбор с помощью `comfy set-default --where cloud`.

## Установка и настройка

pip

homebrew
    
    
    pip install comfy-cli
    
    
    
    brew tap Comfy-Org/comfy-cli
    brew install comfy-org/comfy-cli/comfy-cli
    

Чтобы получить подсказки автодополнения оболочки:
    
    
    comfy --install-completion
    
    
    
    comfy setup
    

Передайте `-y` для неинтерактивной установки в CI или скриптах. Полная таблица флагов `comfy setup` приведена в разделе [Начало работы с Comfy CLI](https://docs.comfy.org/ru/comfy-cli/getting-started#%D0%B1%D1%8B%D1%81%D1%82%D1%80%D0%B0%D1%8F-%D0%BD%D0%B0%D1%81%D1%82%D1%80%D0%BE%D0%B9%D0%BA%D0%B0-%D1%80%D0%B5%D0%BA%D0%BE%D0%BC%D0%B5%D0%BD%D0%B4%D1%83%D0%B5%D1%82%D1%81%D1%8F). Войдите в Comfy Cloud:
    
    
    comfy cloud login
    comfy cloud whoami
    

## Предварительные требования для `comfy generate`

  * Активная сессия Comfy Cloud через `comfy cloud login` (браузерный OAuth), **или** [Comfy API-ключ](https://docs.comfy.org/ru/development/api-development/getting-an-api-key) (`--api-key` / `COMFY_API_KEY`) для работы без графического интерфейса или в CI
  * [Кредиты](https://docs.comfy.org/ru/interface/credits) на вашем аккаунте
  * _Необязательно:_ [Просмотреть партнёрские узлы и цены за вызов](https://docs.comfy.org/ru/tutorials/partner-nodes/pricing)



## Ваша первая генерация
    
    
    comfy generate flux-pro \
        --prompt "a cat on the moon, cinematic lighting" \
        --width 1024 --height 1024 \
        --download cat.png
    

CLI загружает локальные файлы, отправляет задачу, опрашивает статус до её завершения и сохраняет результаты.

## Доступные модели

`comfy generate` охватывает партнёрские модели для изображений и видео. Узнать, что доступно в вашей версии CLI:
    
    
    comfy generate list                            # все модели
    comfy generate list --category text-to-video   # фильтровать по категории
    comfy generate list --partner kling            # фильтровать по партнёру
    comfy generate schema flux-kontext             # параметры для одной модели
    

Распространённые псевдонимы:

Категория| Примеры  
---|---  
**Изображения**| `flux-pro`, `flux-ultra`, `flux-2`, `flux-kontext`, `flux-kontext-max`, `nano-banana`, `grok`, `grok-edit`, `ideogram`, `ideogram-edit`, `dalle`, `dalle-edit`, `recraft`, `runway`  
**Видео**| `seedance`, `kling`, `kling-i2v`, `kling-lipsync`, `hailuo`, `pika`, `pika-i2v`, `vidu`, `vidu-i2v`, `vidu-extend`, `grok-video`, `runway-i2v`  
  
Выполните `comfy generate list`, чтобы увидеть полный набор в вашем окружении. В версии 1.30.0 удалены `luma`, `luma-i2v` и `kling-extend`: провайдеры отключили эти модели. Теперь `comfy generate` отклоняет их с ошибкой неизвестной модели. Для `comfy generate resume` они по-прежнему разрешаются, поэтому задание, запущенное до отключения, всё ещё можно забрать. `moonvalley-t2v` и `moonvalley-i2v` тоже удалены: Moonvalley отключила свой API 2026-11-30, и каждый вызов этих маршрутов промптов отклоняется, хотя `comfy generate` всё ещё принимает псевдоним. Используйте другую модель для видео.

## Примеры использования

### Текст в изображение
    
    
    comfy generate nano-banana \
        --prompt "a watercolor of a sleeping fox" \
        --download fox.png
    

### Редактирование изображения (референс)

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

### Текст в видео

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
    

### Скрипты с JSON
    
    
    comfy generate dalle --prompt "a watercolor whale" --json | jq '.data[0].url'
    

## За пределами `comfy generate`

Всё, что описано выше, представляет собой краткую сводку для агентов. Полное руководство подробно разбирает каждую команду:

  * `comfy run`, `comfy jobs` и `comfy workflow validate` для полных рабочих процессов
  * `comfy templates` и редактирование слотов в `comfy workflow`
  * Обзор `comfy nodes` и `comfy model`
  * Конверты `--json` и `comfy --json discover` для агентов

`comfy validate` и `comfy models` — устаревшие псевдонимы `comfy workflow validate` и `comfy model`. → [Начало работы с Comfy CLI](https://docs.comfy.org/ru/comfy-cli/getting-started) (полная документация)

## Навыки агента

Установите встроенные навыки агента Comfy в Claude Code, Cursor и любой инструмент, поддерживающий AGENTS.md, чтобы ваш агент программирования мог напрямую управлять CLI:
    
    
    comfy skills install
    comfy skills list      # comfy, comfy-fragments, comfy-debug, comfy-relay, comfy-director
    comfy skills status    # что установлено и где
    

Это **встроенные навыки CLI** , устанавливаемые командой `comfy skills install`. Они отличаются от репозитория [Comfy Skills](https://github.com/Comfy-Org/comfy-skills/), в котором размещён плагин **comfy-cloud** для Claude Code для [Comfy Cloud MCP](https://docs.comfy.org/ru/agent-tools/mcp).

## Связанные ресурсы

Ресурс| Для чего  
---|---  
[Начало работы с Comfy CLI](https://docs.comfy.org/ru/comfy-cli/getting-started)| **Полное** руководство по установке и разбор команд  
[Справочник по Comfy CLI](https://docs.comfy.org/ru/comfy-cli/reference)| Команды, флаги и псевдонимы моделей  
[Comfy MCP](https://docs.comfy.org/ru/agent-tools/mcp)| Подключение агентов через MCP для генерации в режиме чата  
[comfy-cli на GitHub](https://github.com/Comfy-Org/comfy-cli)| Исходный репозиторий, проблемы и актуальное поведение  
  
## Обратная связь

  * **GitHub** : [проблемы comfy-cli](https://github.com/Comfy-Org/comfy-cli/issues)
  * **Discord** : [#comfy-mcp-and-cli](https://discord.gg/xWJn6nhE3R)



Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/agent-tools/cli.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/agent-tools/cli)

[Comfy MCP](https://docs.comfy.org/ru/agent-tools/mcp)[Обзор](https://docs.comfy.org/ru/agent-tools/in-app-agent)
