---
url: https://docs.comfy.org/ru/development/api-development/quickstart/
title: \u0417\u0430\u043f\u0443\u0441\u0442\u0438\u0442\u044c \u043f\u0435\u0440\u0432\u044b\u0439 \u0440\u0430\u0431\u043e\u0447\u0438\u0439 \u043f\u0440\u043e\u0446\u0435\u0441\u0441 - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-03T08:48:27.274999+00:00
---

# Запустить первый рабочий процесс - ComfyUI

> Source: https://docs.comfy.org/ru/development/api-development/quickstart/

## На этой странице

Наверх

  * Перед началом работы
  * 1\. Скачать пример
  * 2\. Установить SDK и задать ключ
  * 3\. Запустить и просмотреть результат
    * Если запрос завершился ошибкой
  * 4\. Запустить собственный рабочий процесс генерации



Запуск рабочих процессов

# Запустить первый рабочий процесс

Копировать страницуКопировать страницу

Запустите пример рабочего процесса в Comfy Cloud и скачайте результат с помощью Python или TypeScript.

Копировать страницуКопировать страницу

Запустите полный рабочий процесс из кода и сохраните его результат в файл `first-result.png`. Этот пример создаёт **сплошное синее изображение 512 × 512** с помощью двух встроенных узлов. Он проверяет аутентификацию, выполнение рабочего процесса и скачивание результата, не требуя модели, входного изображения или пользовательских узлов. Чтобы сгенерировать изображение, обратившись к размещённой модели напрямую, начните с [краткого руководства Comfy Router](https://docs.comfy.org/ru/development/comfy-router/quickstart). Этот пример выполняется в Comfy Cloud. О других вариантах размещения, включая развёртывания Comfy API и самостоятельный хостинг, см. [Развёртывание ComfyUI](https://docs.comfy.org/ru/development/deploy/overview).

## Перед началом работы

  * [Comfy API-ключ](https://docs.comfy.org/ru/development/api-development/getting-an-api-key).
  * [Платная подписка Comfy Cloud](https://docs.comfy.org/ru/development/deploy/cloud). Доступ к API рабочих процессов Cloud не включён в бесплатный тариф.
  * Python 3.10 или новее, либо Node.js 22.18 или новее для примера на TypeScript.

В этом руководстве используется Comfy Cloud: цель по умолчанию для SDK. Если вы ранее задавали `COMFY_BASE_URL`, сбросьте его, чтобы использовать Cloud. Для существующего развёртывания Comfy API или самостоятельно размещённого экземпляра см. [Выбор базового URL](https://docs.comfy.org/ru/development/api-development/sdks#%D0%B2%D1%8B%D0%B1%D0%BE%D1%80-%D0%B1%D0%B0%D0%B7%D0%BE%D0%B2%D0%BE%D0%B3%D0%BE-url).

## 1\. Скачать пример

Создайте папку для примера. Скачайте в неё [workflow_api.json](https://docs.comfy.org/files/api-first-result/workflow_api.json) и скрипт для вашего языка:

  * [Python: first_workflow.py](https://docs.comfy.org/files/api-first-result/first_workflow.py)
  * [TypeScript: first_workflow.mts](https://docs.comfy.org/files/api-first-result/first_workflow.mts)

Рабочий процесс уже представлен в формате API. Узел `"1"` создаёт синее изображение, а узел `"2"` сохраняет его. Скрипты считывают выходы именно из этого узла SaveImage, поэтому искать или изменять ID узла не требуется.

## 2\. Установить SDK и задать ключ

Откройте терминал в папке, куда вы сохранили файлы.

Python

TypeScript
    
    
    python -m venv .venv
    source .venv/bin/activate
    python -m pip install comfy-sdk
    
    
    
    npm init -y
    npm install @comfyorg/sdk
    

В Windows активируйте окружение Python командой `.venv\Scripts\Activate.ps1` в PowerShell. Задайте ключ в том же терминале:

macOS / Linux

Windows PowerShell
    
    
    export COMFY_API_KEY="comfyui-your-key"
    
    
    
    $env:COMFY_API_KEY = "comfyui-your-key"
    

Храните API-ключ в окружении сервера. Не вставляйте его в код, выполняемый в браузере, и не добавляйте в систему контроля версий.

## 3\. Запустить и просмотреть результат

Python

TypeScript
    
    
    python first_workflow.py
    
    
    
    node first_workflow.mts
    

Скрипт отправляет рабочий процесс, ждёт его завершения и скачивает изображение. Когда он выведет `Saved` и путь к файлу, откройте `first-result.png` по этому пути. Вы должны увидеть сплошной синий квадрат. Повторный запуск примера заменит этот локальный файл.

Это проверка соединения рабочего процесса. Здесь не используется генеративная модель. Те же шаги отправки, ожидания и скачивания работают и с вашими собственными рабочими процессами генерации.

### Если запрос завершился ошибкой

  * **Отсутствует ключ или нет авторизации:** проверьте, что `COMFY_API_KEY` задан в терминале, где запускается скрипт, и содержит действующий ключ.
  * **Ошибка доступа или кредитов:** проверьте подписку Cloud и доступные кредиты, прежде чем повторить попытку.
  * **Файл рабочего процесса не найден:** оставьте `workflow_api.json` рядом со скачанным скриптом.
  * **Неожиданная конечная точка:** проверьте `COMFY_BASE_URL`. Для этого примера Cloud её нужно сбросить.
  * **Задача завершается ошибкой на развёртывании Comfy API:** её ошибка может содержать категорию с указанием причины. См. [Категории ошибок](https://docs.comfy.org/ru/development/api-development/sdks#%D0%BA%D0%B0%D1%82%D0%B5%D0%B3%D0%BE%D1%80%D0%B8%D0%B8-%D0%BE%D1%88%D0%B8%D0%B1%D0%BE%D0%BA).

Об обработке ошибок и о ходе выполнения задачи см. в [руководстве по SDK](https://docs.comfy.org/ru/development/api-development/sdks).

## 4\. Запустить собственный рабочий процесс генерации

Создайте или выберите рабочий процесс в редакторе ComfyUI, успешно запустите его там и [экспортируйте в формате API](https://docs.comfy.org/ru/development/api-development/workflow-api-format). Замените `workflow_api.json` на свой экспорт и обновите `get_outputs("2")` в Python или `getOutputs("2")` в TypeScript, указав ID узла SaveImage вашего рабочего процесса. Проверьте, что в целевой среде есть модели и пользовательские узлы, которые использует ваш рабочий процесс. Чтобы запускать рабочие процессы со своими моделями и пользовательскими узлами, см. раздел [Запустить рабочий процесс в пользовательской сборке](https://docs.comfy.org/ru/development/deploy/cloud#%D0%B7%D0%B0%D0%BF%D1%83%D1%81%D1%82%D0%B8%D1%82%D1%8C-%D1%80%D0%B0%D0%B1%D0%BE%D1%87%D0%B8%D0%B9-%D0%BF%D1%80%D0%BE%D1%86%D0%B5%D1%81%D1%81-%D0%BD%D0%B0-%D0%BF%D0%BE%D0%BB%D1%8C%D0%B7%D0%BE%D0%B2%D0%B0%D1%82%D0%B5%D0%BB%D1%8C%D1%81%D0%BA%D0%BE%D0%B9-%D1%81%D0%B1%D0%BE%D1%80%D0%BA%D0%B5). Чтобы изменить входы рабочего процесса, загрузить файлы или отслеживать ход выполнения, перейдите к разделу [Comfy SDK](https://docs.comfy.org/ru/development/api-development/sdks).

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/development/api-development/quickstart.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/development/api-development/quickstart)

[Обзор](https://docs.comfy.org/ru/development/run-workflows/overview)[SDK](https://docs.comfy.org/ru/development/api-development/sdks)
