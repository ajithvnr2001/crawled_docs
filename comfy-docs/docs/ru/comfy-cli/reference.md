---
url: https://docs.comfy.org/ru/comfy-cli/reference/
title: \u0421\u043f\u0440\u0430\u0432\u043e\u0447\u043d\u0438\u043a \u043a\u043e\u043c\u0430\u043d\u0434 Comfy CLI - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-03T08:48:23.871366+00:00
---

# Справочник команд Comfy CLI - ComfyUI

> Source: https://docs.comfy.org/ru/comfy-cli/reference/

## На этой странице

Наверх

  * CLI
  * Generate (партнёрские узлы): БЕТА
    * list
    * schema
    * refresh
    * upload
    * resume
    * Псевдонимы моделей (выбранные)
  * Узлы
    * deps-in-workflow
    * disable
    * enable
    * fix
    * install
    * install-deps
    * reinstall
    * restore-dependencies
    * restore-snapshot
    * save-snapshot
    * show
    * simple-show
    * uninstall
    * update
  * Модели
    * download
    * list
    * remove



Comfy CLI

# Справочник команд Comfy CLI

Копировать страницуКопировать страницу

Полный справочник по Comfy CLI: команды установки, управление узлами и загрузка моделей для работы с ComfyUI в терминале.

Копировать страницуКопировать страницу

# CLI

## Generate (партнёрские узлы): БЕТА

**`comfy generate` находится в бете.** Названия флагов, псевдонимы моделей и форматы вывода могут измениться. Базовые партнёрские эндпоинты стабильны, а интерфейс CLI всё ещё развивается. Оставить обратную связь можно в [репозитории comfy-cli на GitHub](https://github.com/Comfy-Org/comfy-cli/issues).

**Использование** :
    
    
    $ comfy generate [OPTIONS] <MODEL_OR_ACTION> [--<param> value]...
    

`<MODEL_OR_ACTION>` может быть одним из следующих:

  * **Псевдоним модели** (например, `flux-pro`, `ideogram-edit`, `kling`, `dalle`): прямой вызов этой модели партнёра.
  * **Зарезервированное действие** : `list`, `schema`, `refresh`, `upload`, `resume`.

Всё, что не входит в зарезервированный набор, трактуется как псевдоним модели, и запрос отправляется на соответствующий эндпоинт партнёра. **Аутентификация** : Задайте переменную окружения `COMFY_API_KEY` или передавайте `--api-key <KEY>` при каждом вызове. Ключ можно получить на [platform.comfy.org](https://platform.comfy.org). **Флаги уровня запуска** (работают с любой моделью):

  * `--download PATH`: сохранить изображение или видео результата в `PATH`.
  * `--async`: отправить задачу и сразу вернуть ID задачи, не дожидаясь завершения. Позже можно возобновить её с помощью `comfy generate resume <model> <job_id>`.
  * `--json`: вывести необработанный ответ API в формате JSON (удобно для скриптов).
  * `--timeout SECONDS`: переопределить тайм-аут опроса по умолчанию (300 с).
  * `--api-key KEY`: API-ключ прямо в вызове (переопределяет `COMFY_API_KEY`).

**Примеры** :
    
    
    comfy generate flux-pro --prompt "a cat on the moon" --width 1024 --height 1024 --download cat.png
    comfy generate ideogram-edit --image cat.png --mask m.png --prompt "add sunglasses" --rendering_speed TURBO
    comfy generate kling --prompt "a paper boat drifting at dusk" --duration 5 --download boat.mp4
    

### `list`

Перечислить доступные модели партнёров и их короткие псевдонимы. **Использование** :
    
    
    $ comfy generate list [OPTIONS]
    

**Параметры** :

  * `--partner TEXT` / `-p TEXT`: фильтровать по партнёру (например, `bfl`, `kling`, `ideogram`, `openai`).
  * `--category TEXT` / `--style TEXT` / `-c TEXT`: фильтровать по категории (например, `text-to-image`, `image-edit`, `inpaint`, `upscale`, `text-to-video`, `image-to-video`).
  * `--query TEXT` / `-q TEXT`: совпадение подстроки с id или описанием модели.



### `schema`

Показать параметры конкретной модели: обязательные и необязательные флаги, типы, значения по умолчанию и пример вызова. **Использование** :
    
    
    $ comfy generate schema <MODEL>
    

**Пример** :
    
    
    comfy generate schema flux-pro
    comfy generate schema kling-i2v
    

### `refresh`

Обновить локальный кешированный каталог моделей из облачной спецификации OpenAPI. Полезно, когда добавляются новые модели партнёров. **Использование** :
    
    
    $ comfy generate refresh
    

### `upload`

Загрузить локальный файл (или переразместить удалённый URL) в хранилище Comfy и вывести подписанный URL. Большинство моделей принимают локальные пути к файлам напрямую; этот вариант нужен, когда вы хотите явно получить URL (например, чтобы использовать один и тот же ассет в нескольких вызовах). **Использование** :
    
    
    $ comfy generate upload <FILE_OR_URL> [--json]
    

**Пример** :
    
    
    comfy generate upload ./photo.jpg
    comfy generate upload ./photo.jpg --json
    

**Референсные ассеты автоматически удаляются через 24 часа.** Загруженные файлы (как через `comfy generate upload`, так и неявно, когда вы передаёте модели локальный путь) хранятся в управляемом Comfy бакете GCS (`api-nodes-prod`) и доступны только по подписанному URL. Объекты автоматически удаляются **через 1 день после загрузки** согласно правилу жизненного цикла бакета. Если ассет должен сохраняться между длительными асинхронными задачами, загружайте его заново перед каждой задачей или разместите его самостоятельно и передавайте URL напрямую.

### `resume`

Возобновить ранее отправленную асинхронную задачу (обычно видеозадачу, отправленную с `--async`). Опрос продолжается до готовности результата, после чего его можно скачать. **Использование** :
    
    
    $ comfy generate resume <MODEL> <JOB_ID> [--download PATH] [--json]
    

**Пример** :
    
    
    comfy generate resume luma 7c3f9e2a --download out.mp4
    

### Псевдонимы моделей (выбранные)

Следующие короткие псевдонимы принимаются как `<MODEL>`. Чтобы получить полный актуальный каталог, выполните `comfy generate list`. **Популярные** :

Псевдоним| Партнёр| Категория  
---|---|---  
`nano-banana`| Google (Gemini Flash Image)| текст в изображение / редактирование изображения  
`seedance`| ByteDance| текст в видео / изображение в видео (асинхронно)  
`grok`, `grok-edit`| xAI| текст в изображение / редактирование изображения  
`grok-video`| xAI| текст в видео (асинхронно)  
  
**Остальные** :

Псевдоним| Партнёр| Категория  
---|---|---  
`flux-pro`, `flux-ultra`, `flux-2`| BFL| текст в изображение (асинхронно)  
`flux-kontext`, `flux-kontext-max`| BFL| редактирование изображения (асинхронно)  
`flux-fill`, `flux-expand`, `flux-canny`, `flux-depth`| BFL| inpainting / outpainting / ControlNet  
`ideogram`, `ideogram-edit`, `ideogram-remix`, `ideogram-reframe`, `ideogram-bg`| Ideogram| текст в изображение / редактирование изображения  
`dalle`, `dalle-edit`| OpenAI| текст в изображение / редактирование изображения  
`stability-ultra`, `stability-sd3`, `stability-upscale`, `stability-upscale-creative`, `stability-upscale-fast`| Stability| текст в изображение / upscale  
`recraft`, `recraft-vectorize`, `recraft-rmbg`, `recraft-replace-bg`, `recraft-i2i`, `recraft-inpaint`, `recraft-upscale`, `recraft-upscale-creative`| Recraft| текст в изображение / редактирование изображения  
`reve`, `reve-edit`| Reve| текст в изображение / редактирование изображения  
`runway`| Runway| текст в изображение  
`kling`, `kling-i2v`, `kling-extend`, `kling-lipsync`| Kling| текст в видео / изображение в видео / продление видео / lipsync (асинхронно)  
`luma`, `luma-i2v`| Luma| текст в видео / изображение в видео (асинхронно)  
`hailuo`| MiniMax| текст в видео (асинхронно)  
`runway-i2v`| Runway| изображение в видео (асинхронно)  
`moonvalley-t2v`, `moonvalley-i2v`| Moonvalley| текст в видео / изображение в видео (асинхронно)  
`pika`, `pika-i2v`| Pika| текст в видео / изображение в видео (асинхронно)  
`vidu`, `vidu-i2v`, `vidu-extend`| Vidu| текст в видео / изображение в видео / продление видео (асинхронно)  
  
## Узлы

**Использование** :
    
    
    $ comfy node [OPTIONS] COMMAND [ARGS]...
    

**Опции** :

  * `--install-completion`: Установить автодополнение для текущей оболочки.
  * `--show-completion`: Показать автодополнение для текущей оболочки, чтобы скопировать его или настроить установку.
  * `--help`: Показать это сообщение и выйти.

**Команды** :

  * `deps-in-workflow`
  * `disable`
  * `enable`
  * `fix`
  * `install`
  * `install-deps`
  * `reinstall`
  * `restore-dependencies`
  * `restore-snapshot`
  * `save-snapshot`: Сохранить снимок текущего окружения ComfyUI…
  * `show`
  * `simple-show`
  * `uninstall`
  * `update`



### `deps-in-workflow`

**Использование** :
    
    
    $ deps-in-workflow [OPTIONS]
    

**Опции** :

  * `--workflow TEXT`: Файл рабочего процесса (.json/.png) [обязательно]
  * `--output TEXT`: Файл рабочего процесса (.json/.png) [обязательно]
  * `--channel TEXT`: Указать режим работы
  * `--mode TEXT`: [remote|local|cache]
  * `--help`: Показать это сообщение и выйти.



### `disable`

**Использование** :
    
    
    $ disable [OPTIONS] ARGS...
    

**Аргументы** :

  * `ARGS...`: отключить пользовательские узлы [обязательно]

**Опции** :

  * `--channel TEXT`: Указать режим работы
  * `--mode TEXT`: [remote|local|cache]
  * `--help`: Показать это сообщение и выйти.



### `enable`

**Использование** :
    
    
    $ enable [OPTIONS] ARGS...
    

**Аргументы** :

  * `ARGS...`: включить пользовательские узлы [обязательно]

**Опции** :

  * `--channel TEXT`: Указать режим работы
  * `--mode TEXT`: [remote|local|cache]
  * `--help`: Показать это сообщение и выйти.



### `fix`

**Использование** :
    
    
    $ fix [OPTIONS] ARGS...
    

**Аргументы** :

  * `ARGS...`: исправить зависимости для указанных пользовательских узлов [обязательно]

**Опции** :

  * `--channel TEXT`: Указать режим работы
  * `--mode TEXT`: [remote|local|cache]
  * `--help`: Показать это сообщение и выйти.



### `install`

**Использование** :
    
    
    $ install [OPTIONS] ARGS...
    

**Аргументы** :

  * `ARGS...`: установить пользовательские узлы [обязательно]

**Опции** :

  * `--channel TEXT`: Указать режим работы
  * `--mode TEXT`: [remote|local|cache]
  * `--help`: Показать это сообщение и выйти.



### `install-deps`

**Использование** :
    
    
    $ install-deps [OPTIONS]
    

**Опции** :

  * `--deps TEXT`: Файл спецификации зависимостей (.json)
  * `--workflow TEXT`: Файл рабочего процесса (.json/.png)
  * `--channel TEXT`: Указать режим работы
  * `--mode TEXT`: [remote|local|cache]
  * `--help`: Показать это сообщение и выйти.



### `reinstall`

**Использование** :
    
    
    $ reinstall [OPTIONS] ARGS...
    

**Аргументы** :

  * `ARGS...`: переустановить пользовательские узлы [обязательно]

**Опции** :

  * `--channel TEXT`: Указать режим работы
  * `--mode TEXT`: [remote|local|cache]
  * `--help`: Показать это сообщение и выйти.



### `restore-dependencies`

**Использование** :
    
    
    $ restore-dependencies [OPTIONS]
    

**Опции** :

  * `--help`: Показать это сообщение и выйти.



### `restore-snapshot`

**Использование** :
    
    
    $ restore-snapshot [OPTIONS] PATH
    

**Аргументы** :

  * `PATH`: [обязательно]

**Опции** :

  * `--help`: Показать это сообщение и выйти.



### `save-snapshot`

Сохранить снимок текущего окружения ComfyUI **Использование** :
    
    
    $ save-snapshot [OPTIONS]
    

**Опции** :

  * `--output TEXT`: Указать путь к выходному файлу. (.json/.yaml)
  * `--help`: Показать это сообщение и выйти.



### `show`

**Использование** :
    
    
    $ show [OPTIONS] ARGS...
    

**Аргументы** :

  * `ARGS...`: [installed|enabled|not-installed|disabled|all|snapshot|snapshot-list] [обязательно]

**Опции** :

  * `--channel TEXT`: Указать режим работы
  * `--mode TEXT`: [remote|local|cache]
  * `--help`: Показать это сообщение и выйти.



### `simple-show`

**Использование** :
    
    
    $ simple-show [OPTIONS] ARGS...
    

**Аргументы** :

  * `ARGS...`: [installed|enabled|not-installed|disabled|all|snapshot|snapshot-list] [обязательно]

**Опции** :

  * `--channel TEXT`: Указать режим работы
  * `--mode TEXT`: [remote|local|cache]
  * `--help`: Показать это сообщение и выйти.



### `uninstall`

**Использование** :
    
    
    $ uninstall [OPTIONS] ARGS...
    

**Аргументы** :

  * `ARGS...`: удалить пользовательские узлы [обязательно]

**Опции** :

  * `--channel TEXT`: Указать режим работы
  * `--mode TEXT`: [remote|local|cache]
  * `--help`: Показать это сообщение и выйти.



### `update`

**Использование** :
    
    
    $ update [OPTIONS] ARGS...
    

**Аргументы** :

  * `ARGS...`: обновить пользовательские узлы [обязательно]

**Опции** :

  * `--channel TEXT`: Указать режим работы
  * `--mode TEXT`: [remote|local|cache]
  * `--help`: Показать это сообщение и выйти.



## Модели

**Использование** :
    
    
    $ comfy model [OPTIONS] COMMAND [ARGS]...
    

**Опции** :

  * `--install-completion`: Установить автодополнение для текущей оболочки.
  * `--show-completion`: Показать автодополнение для текущей оболочки, чтобы скопировать его или настроить установку.
  * `--help`: Показать это сообщение и выйти.

**Команды** :

  * `download`: Скачать модель в указанный относительный…
  * `list`: Показать список всех моделей, которые сейчас…
  * `remove`: Удалить одну или несколько скачанных моделей,…



### `download`

Скачать модель в указанный относительный путь, если она ещё не скачана. **Использование** :
    
    
    $ download [OPTIONS]
    

**Опции** :

  * `--url TEXT`: URL, с которого нужно скачать модель [обязательно]
  * `--relative-path TEXT`: Относительный путь от текущего рабочего пространства, по которому установить модель. [default: models/checkpoints]
  * `--help`: Показать это сообщение и выйти.



### `list`

Показать список всех моделей, которые сейчас скачаны, в виде таблицы. **Использование** :
    
    
    $ list [OPTIONS]
    

**Опции** :

  * `--relative-path TEXT`: Относительный путь от текущего рабочего пространства, где хранятся модели. [default: models/checkpoints]
  * `--help`: Показать это сообщение и выйти.



### `remove`

Удалить одну или несколько скачанных моделей: либо указав их напрямую, либо выбрав в интерактивном режиме. **Использование** :
    
    
    $ remove [OPTIONS]
    

**Опции** :

  * `--relative-path TEXT`: Относительный путь от текущего рабочего пространства, где хранятся модели. [default: models/checkpoints]
  * `--model-names TEXT`: Список имён файлов моделей для удаления, разделённых пробелами
  * `--help`: Показать это сообщение и выйти.



Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/comfy-cli/reference.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/comfy-cli/reference)

[Начать](https://docs.comfy.org/ru/comfy-cli/getting-started)[Устранение неполадок](https://docs.comfy.org/ru/comfy-cli/troubleshooting)
