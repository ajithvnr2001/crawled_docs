---
url: https://docs.comfy.org/ru/development/comfyui-server/api-proxy/
title: API-\u043f\u0440\u043e\u043a\u0441\u0438 \u0434\u043b\u044f \u0441\u043e\u0431\u0441\u0442\u0432\u0435\u043d\u043d\u043e\u0433\u043e ComfyUI - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-03T08:49:07.742033+00:00
---

# API-прокси для собственного ComfyUI - ComfyUI

> Source: https://docs.comfy.org/ru/development/comfyui-server/api-proxy/

## На этой странице

Наверх

  * Установить и запустить
  * Направить SDK на прокси
  * Аутентификация
  * Что дальше



Запуск рабочих процессов

# API-прокси для собственного ComfyUI

Копировать страницуКопировать страницу

Запустите Comfy API v2 перед своим ComfyUI, чтобы официальные SDK выполняли на нём рабочие процессы

Копировать страницуКопировать страницу

[Comfy SDK](https://docs.comfy.org/ru/development/api-development/sdks) работают с [Comfy API v2](https://docs.comfy.org/ru/api-reference/v2/overview). Собственный экземпляр ComfyUI предоставляет v2 через [comfy-api-proxy](https://github.com/Comfy-Org/comfy-api-proxy), небольшой сервис с открытым исходным кодом, который работает рядом с вашим экземпляром.

## Установить и запустить
    
    
    pip install comfy-api-proxy
    comfy-api-proxy
    

По умолчанию он проксирует ComfyUI на `127.0.0.1:8188` и обслуживает API v2 на `127.0.0.1:8189`. Используйте `--comfyui` и `--port`, чтобы изменить любой из этих параметров. Запустите его с `--comfyui-base-dir /path/to/ComfyUI`, если вы также хотите загружать файлы моделей в свою установку.

## Направить SDK на прокси

Задайте базовый URL и создайте клиент как обычно:
    
    
    export COMFY_BASE_URL="http://127.0.0.1:8189"
    

Python

TypeScript
    
    
    from comfy_sdk import Comfy
    
    client = Comfy()
    
    
    
    import { Comfy } from "@comfyorg/sdk";
    
    const client = new Comfy();
    

Всё из [руководства по SDK](https://docs.comfy.org/ru/development/api-development/sdks) работает с прокси так же, как с Comfy Cloud.

## Аутентификация

По умолчанию аутентификация не требуется. Если прокси настроен со статическим bearer-токеном, передайте этот токен как API-ключ SDK: `Comfy(api_key="...")`.

По умолчанию прокси привязан только к loopback. Если вы открываете его за пределы loopback, например перед ComfyUI на арендованном GPU, настройте bearer-токен или поставьте перед ним reverse proxy с аутентификацией.

## Что дальше

  * [Comfy SDK](https://docs.comfy.org/ru/development/api-development/sdks): руководство по клиенту
  * [Справочник по Comfy API v2](https://docs.comfy.org/ru/api-reference/v2/overview): HTTP-контракт, который предоставляет прокси
  * [Варианты самостоятельного размещения](https://docs.comfy.org/ru/development/deploy/self-hosting): где запустить ComfyUI за прокси
  * [Заметки о дизайне](https://docs.comfy.org/ru/development/api-development/sdks-design#%D0%BB%D0%BE%D0%BA%D0%B0%D0%BB%D1%8C%D0%BD%D1%8B%D0%B9-%D0%BF%D1%80%D0%BE%D0%BA%D1%81%D0%B8): зачем нужен прокси



Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/development/comfyui-server/api-proxy.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/development/comfyui-server/api-proxy)

[SDK](https://docs.comfy.org/ru/development/api-development/sdks)[Формат API рабочего процесса](https://docs.comfy.org/ru/development/api-development/workflow-api-format)
