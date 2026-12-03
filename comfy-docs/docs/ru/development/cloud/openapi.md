---
url: https://docs.comfy.org/ru/development/cloud/openapi/
title: \u0421\u043f\u0435\u0446\u0438\u0444\u0438\u043a\u0430\u0446\u0438\u044f OpenAPI - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-03T08:48:28.365210+00:00
---

# Спецификация OpenAPI - ComfyUI

> Source: https://docs.comfy.org/ru/development/cloud/openapi/

## На этой странице

Наверх

  * Спецификация API Comfy Cloud
  * Интерактивная справка по API
  * Использование спецификации
  * Скачать
  * Аутентификация
    * Получение API-ключа
    * Использование API-ключа
  * Базовый URL
  * WebSocket-соединение



v1 Cloud API (устарело)

# Спецификация OpenAPI

Копировать страницуКопировать страницу

Машиночитаемая спецификация OpenAPI для API Comfy Cloud

Копировать страницуКопировать страницу

**Устаревшее:** API Cloud v1 устарел в пользу [Comfy API v2](https://docs.comfy.org/ru/api-reference/v2/overview). Конечные точки, форматы запросов и ответов, а также поведение могут изменяться без предупреждения.

# Спецификация API Comfy Cloud

Эта страница содержит полную спецификацию OpenAPI 3.0 для API Comfy Cloud.

**Требуется подписка:** для запуска рабочих процессов через API требуется активная подписка Comfy Cloud. Подробности в разделе [тарифные планы](https://www.comfy.org/cloud/pricing?utm_source=docs&utm_campaign=cloud-api).

## Интерактивная справка по API

Изучите полный API с помощью интерактивной документации:

## Справочник по Cloud API

Просматривайте конечные точки, схемы и пробуйте запросы

## Использование спецификации

Спецификацию OpenAPI можно использовать для:

  * **Генерации клиентских библиотек** на любом языке с помощью инструментов вроде [OpenAPI Generator](https://openapi-generator.tech/)
  * **Импорта в API-инструменты** такие как Postman, Insomnia или Paw
  * **Генерации документации** с помощью инструментов вроде Redoc или Swagger UI
  * **Проверки запросов** в вашем приложении



## Скачать

Вы можете скачать исходный файл спецификации OpenAPI:

## openapi-cloud.yaml

Скачать спецификацию OpenAPI 3.0

## Аутентификация

Все запросы к API требуют API-ключ, передаваемый в заголовке `X-API-Key`.

### Получение API-ключа

Пошаговые инструкции со скриншотами приведены в разделе [Получение API-ключа](https://docs.comfy.org/ru/development/api-development/getting-an-api-key).

### Использование API-ключа
    
    
    X-API-Key: your-api-key
    

## Базовый URL

Среда| URL  
---|---  
Production| `https://cloud.comfy.org`  
  
## WebSocket-соединение

Для обновлений в реальном времени подключайтесь к конечной точке WebSocket:
    
    
    wss://cloud.comfy.org/ws?clientId={uuid}&token={api_key}
    

Типы сообщений и их обработка описаны в [справочнике по Cloud API](https://docs.comfy.org/ru/development/cloud/api-reference#websocket-%D0%B4%D0%BB%D1%8F-%D0%BF%D1%80%D0%BE%D0%B3%D1%80%D0%B5%D1%81%D1%81%D0%B0-%D0%B2-%D1%80%D0%B5%D0%B0%D0%BB%D1%8C%D0%BD%D0%BE%D0%BC-%D0%B2%D1%80%D0%B5%D0%BC%D0%B5%D0%BD%D0%B8).

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/development/cloud/openapi.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/development/cloud/openapi)

[Примеры кода](https://docs.comfy.org/ru/development/cloud/api-reference)[Get information about current prompt executions](https://docs.comfy.org/ru/api-reference/cloud/workflow/get-information-about-current-prompt-executions)
