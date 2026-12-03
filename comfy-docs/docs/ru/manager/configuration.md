---
url: https://docs.comfy.org/ru/manager/configuration/
title: \u041d\u0430\u0441\u0442\u0440\u043e\u0439\u043a\u0430 ComfyUI-Manager - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-03T08:49:12.533754+00:00
---

# Настройка ComfyUI-Manager - ComfyUI

> Source: https://docs.comfy.org/ru/manager/configuration/

## На этой странице

Наверх

  * Пути конфигурации
    * Файлы конфигурации
  * Параметры Config.ini
    * Режимы сети
    * Уровни безопасности
    * Уровни риска функций
  * Переменные окружения
    * Примеры
  * Расширенная конфигурация
    * Предотвратить понижение версии отдельных пакетов
    * Пользовательское сопоставление пакетов pip
    * Предотвратить установку отдельных pip-пакетов
    * Автоматически восстанавливать установку pip
    * Использовать aria2 в качестве загрузчика
  * Конфигурация extra_model_paths.yaml
  * Инструменты CLI



ComfyUI-Manager

# Настройка ComfyUI-Manager

Копировать страницуКопировать страницу

Справочник по настройке ComfyUI-Manager: пути и параметры config.ini, уровни безопасности и защищённый системный путь из V3.38.

Копировать страницуКопировать страницу

## Пути конфигурации

Начиная с V3.38, Менеджер использует защищённый системный путь для повышения безопасности.

Версия ComfyUI| Путь Менеджера  
---|---  
v0.3.76+ (с System User API)| `<USER_DIRECTORY>/__manager/`  
Более старые версии| `<USER_DIRECTORY>/default/ComfyUI-Manager/`  
  
Если запустить без параметров, путь `<USER_DIRECTORY>` по умолчанию равен `ComfyUI/user`. Его можно задать с помощью `--user-directory <USER_DIRECTORY>`.

### Файлы конфигурации

Файл| Описание  
---|---  
`config.ini`| Базовая конфигурация  
`channels.list`| Настраиваемые списки каналов  
`pip_overrides.json`| Пользовательские сопоставления пакетов pip  
`pip_blacklist.list`| Пакеты, установку которых нужно блокировать  
`pip_auto_fix.list`| Пакеты для автоматического восстановления  
`snapshots/`| Сохранённые файлы снимков  
`startup-scripts/`| Файлы скриптов запуска  
`components/`| Файлы компонентов  
  
## Параметры Config.ini

Измените файл `config.ini`, чтобы применить настройки. Путь отображается в сообщениях журнала при запуске.
    
    
    [default]
    git_exe = <path to git executable>
    use_uv = <True/False - use uv instead of pip>
    default_cache_as_channel_url = <True/False - retrieve DB designated as channel_url at startup>
    bypass_ssl = <True/False - disable SSL if errors occur>
    file_logging = <True/False - create log file>
    windows_selector_event_loop_policy = <True/False - fix event loop errors on Windows>
    model_download_by_agent = <True/False - use agent for model downloads>
    downgrade_blacklist = <comma-separated list of packages to prevent downgrades>
    security_level = <strong|normal|normal-|weak>
    always_lazy_install = <True/False - perform dependency installation on restart>
    network_mode = <public|private|offline>
    

### Режимы сети

Режим| Описание  
---|---  
`public`| Стандартная публичная сетевая среда  
`private`| Закрытая сеть с частной базой данных узлов, заданной через `channel_url` (используется кэш, если он доступен)  
`offline`| Нет внешних подключений (используется кэш, если он доступен)  
  
### Уровни безопасности

Уровень| Описание  
---|---  
`strong`| Не допускает использования функций высокого и среднего уровня риска  
`normal`| Не допускает функций высокого уровня риска; функции среднего уровня доступны  
`normal-`| Не допускает функций высокого уровня риска, если указан `--listen` и его значение не начинается с `127.`; функции среднего уровня доступны  
`weak`| Все функции доступны  
  
#### Уровни риска функций

Уровень риска| Функции  
---|---  
**Высокий**|  Установка по URL git, pip install, установка пользовательских узлов не из канала по умолчанию, исправление пользовательских узлов  
**Средний**|  Удаление/обновление, установка пользовательских узлов из канала по умолчанию, восстановление/удаление снимка, перезапуск  
**Низкий**|  Обновить ComfyUI  
  
## Переменные окружения

Переменная| Описание  
---|---  
`COMFYUI_PATH`| Путь установки ComfyUI  
`GITHUB_ENDPOINT`| Обратный прокси для доступа к GitHub  
`HF_ENDPOINT`| Обратный прокси для доступа к Hugging Face  
  
### Примеры

Перенаправление запросов к GitHub через прокси:
    
    
    GITHUB_ENDPOINT=https://mirror.ghproxy.com/https://github.com
    

Изменение адреса Hugging Face:
    
    
    HF_ENDPOINT=https://some-hf-mirror.com
    

## Расширенная конфигурация

### Предотвратить понижение версии отдельных пакетов

Перечислите имена пакетов в разделе `downgrade_blacklist` файла `config.ini` через запятую:
    
    
    downgrade_blacklist = diffusers, kornia
    

### Пользовательское сопоставление пакетов pip

Создайте файл `pip_overrides.json`, чтобы заменить установку отдельных pip-пакетов на пользовательские варианты установки. Формат описан в `pip_overrides.json.template`.

### Предотвратить установку отдельных pip-пакетов

Перечислите имена пакетов по одному в строке в файле `pip_blacklist.list`.

### Автоматически восстанавливать установку pip

Перечислите требования pip в файле `pip_auto_fix.list` (аналогично `requirements.txt`). Указанные версии будут автоматически восстановлены при запуске ComfyUI или при их несовпадении во время установки пользовательских узлов. Можно использовать `--index-url`.

### Использовать aria2 в качестве загрузчика

Для более быстрой загрузки можно настроить ComfyUI-Manager на использование aria2. См. [руководство по настройке aria2](https://github.com/Comfy-Org/ComfyUI-Manager/blob/main/docs/en/use_aria2.md).

## Конфигурация extra_model_paths.yaml

Следующие настройки применяются на основе раздела, отмеченного как `is_default`:

  * `custom_nodes`: путь для установки пользовательских узлов
  * `download_model_base`: путь для загрузки моделей



## Инструменты CLI

ComfyUI-Manager предоставляет `cm-cli`: инструмент командной строки, который позволяет использовать возможности Менеджера без запуска ComfyUI. Это удобно для автоматизации установки пользовательских узлов и управления установками в headless-средах. Подробная документация по cm-cli приведена в [официальном руководстве по cm-cli](https://github.com/Comfy-Org/ComfyUI-Manager/blob/main/docs/en/cm-cli.md). Для более широких возможностей работы с CLI можно использовать [comfy-cli](https://docs.comfy.org/ru/comfy-cli/getting-started).

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/manager/configuration.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/manager/configuration)

[классический интерфейс](https://docs.comfy.org/ru/manager/legacy-ui)[Устранение неполадок](https://docs.comfy.org/ru/manager/troubleshooting)
