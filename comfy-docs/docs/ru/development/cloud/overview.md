---
url: https://docs.comfy.org/ru/development/cloud/overview/
title: \u041e\u0431\u0437\u043e\u0440 v1 Cloud API - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-03T08:48:28.848046+00:00
---

# Обзор v1 Cloud API - ComfyUI

> Source: https://docs.comfy.org/ru/development/cloud/overview/

## На этой странице

Наверх

  * Базовый URL
  * Аутентификация
  * Что пока не покрывают SDK
  * Доступные эндпоинты
  * Обработка ошибок
  * Дальнейшие шаги



v1 Cloud API (устарело)

# Обзор v1 Cloud API

Копировать страницуКопировать страницу

Устаревшая поверхность v1 Cloud API: аутентификация и эндпоинты Cloud, которых нет в Comfy API v2

Копировать страницуКопировать страницу

**Устаревший:** Cloud API v1 объявлен устаревшим в пользу [Comfy API v2](https://docs.comfy.org/ru/api-reference/v2/overview). Он остаётся доступным для существующих интеграций и для возможностей Cloud, которые v2 пока не предоставляет, но эндпоинты и поведение могут измениться без предупреждения.

Cloud API v1 предоставляет программный доступ к [Comfy Cloud](https://docs.comfy.org/ru/development/deploy/cloud), управляемому сервису Comfy для запуска рабочих процессов в облачной инфраструктуре. Comfy Cloud является приложением с сохранением состояния. С вашим аккаунтом связано состояние, которое сохраняется между задачами: кредиты и уровень подписки, загруженные ассеты и сгенерированные выходы, очередь заданий, а также набор установленных моделей и узлов. API v1 является интерфейсом всего приложения целиком, поэтому он содержит функциональность, не поддерживаемую в портативном [Comfy API v2](https://docs.comfy.org/ru/api-reference/v2/overview), например, управление очередью, просмотр моделей, определения узлов и эндпоинты аккаунта. Используйте v2 (или SDK, которые его оборачивают), чтобы отправлять рабочие процессы и получать результаты способом, который также работает с развёртываниями Comfy API и самостоятельно размещённым ComfyUI. Используйте v1 для специфичных для Cloud возможностей, связанных с этой средой. Чтобы запускать рабочие процессы, начните с [развёртывания в Comfy Cloud](https://docs.comfy.org/ru/development/deploy/cloud) и [Comfy SDK](https://docs.comfy.org/ru/development/api-development/sdks). Кредиты и ограничения параллелизма описаны в разделе [Использование и лимиты](https://docs.comfy.org/ru/development/deploy/cloud-usage); готовые к запуску примеры v1 приведены в [Справочнике Cloud API](https://docs.comfy.org/ru/development/cloud/api-reference). Эта страница описывает функциональность, специфичную для v1: аутентификацию и эндпоинты, которые не предоставляет v2.

**Требуется подписка:** доступ к API требует платной подписки Comfy Cloud; бесплатный тариф его не включает. См. [тарифные планы](https://www.comfy.org/cloud/pricing?utm_source=docs&utm_campaign=cloud-api).

## Базовый URL
    
    
    https://cloud.comfy.org
    

## Аутентификация

Все запросы версии v1 требуют API-ключ, передаваемый в заголовке `X-API-Key`:
    
    
    curl -X GET "https://cloud.comfy.org/api/user" \
      -H "X-API-Key: $COMFY_CLOUD_API_KEY"
    

Инструкции по созданию ключей и управлению ими приведены в разделе [Получение API-ключа](https://docs.comfy.org/ru/development/api-development/getting-an-api-key). При неверном или отсутствующем ключе возвращается `401`. При ключе, привязанном к неактивной подписке, возвращается `429`. Тот же ключ используется для [Партнёрских узлов](https://docs.comfy.org/ru/tutorials/partner-nodes/overview). При работе по HTTP вы передаёте его ещё раз в `extra_data.api_key_comfy_org`; примеры см. в разделе [Использование партнёрских узлов](https://docs.comfy.org/ru/development/cloud/api-reference#%D0%B8%D1%81%D0%BF%D0%BE%D0%BB%D1%8C%D0%B7%D0%BE%D0%B2%D0%B0%D0%BD%D0%B8%D0%B5-%D0%BF%D0%B0%D1%80%D1%82%D0%BD%D1%91%D1%80%D1%81%D0%BA%D0%B8%D1%85-%D1%83%D0%B7%D0%BB%D0%BE%D0%B2).

## Что пока не покрывают SDK

SDK покрывают запуск рабочего процесса, получение результатов и отмену задачи. Остальная часть функционала Cloud доступна только по HTTP, поэтому вызывайте эти эндпоинты напрямую, даже если используете SDK для выполнения.

Возможность| Эндпоинт| Ссылка  
---|---|---  
Статус очереди, выполняемые и ожидающие задания| `GET /api/queue`| [Управление очередью](https://docs.comfy.org/ru/development/cloud/api-reference#%D1%83%D0%BF%D1%80%D0%B0%D0%B2%D0%BB%D0%B5%D0%BD%D0%B8%D0%B5-%D0%BE%D1%87%D0%B5%D1%80%D0%B5%D0%B4%D1%8C%D1%8E)  
Прервать текущее выполнение| `POST /api/interrupt`| [Управление очередью](https://docs.comfy.org/ru/development/cloud/api-reference#%D1%83%D0%BF%D1%80%D0%B0%D0%B2%D0%BB%D0%B5%D0%BD%D0%B8%D0%B5-%D0%BE%D1%87%D0%B5%D1%80%D0%B5%D0%B4%D1%8C%D1%8E)  
Определения узлов и спецификации входов| `GET /api/object_info`| [Информация об объектах](https://docs.comfy.org/ru/development/cloud/api-reference#%D0%B8%D0%BD%D1%84%D0%BE%D1%80%D0%BC%D0%B0%D1%86%D0%B8%D1%8F-%D0%BE%D0%B1-%D0%BE%D0%B1%D1%8A%D0%B5%D0%BA%D1%82%D0%B0%D1%85)  
Просмотреть доступные модели| Эндпоинты моделей| [Спецификация OpenAPI](https://docs.comfy.org/ru/development/cloud/openapi)  
Информация об аккаунте и пользователе| `GET /api/user`| [Спецификация OpenAPI](https://docs.comfy.org/ru/development/cloud/openapi)  
Загрузка масок, ссылающихся на существующее изображение| `POST /api/upload/mask`| [Загрузка входов](https://docs.comfy.org/ru/development/cloud/api-reference#%D0%B7%D0%B0%D0%B3%D1%80%D1%83%D0%B7%D0%BA%D0%B0-%D0%B2%D1%85%D0%BE%D0%B4%D0%BE%D0%B2)  
  
Отмена задачи поддерживается обоими способами: SDK отменяют задачу, для которой у вас есть дескриптор, а `POST /api/queue` отменяет по ID.

## Доступные эндпоинты

Категория| Описание  
---|---  
[Рабочие процессы](https://docs.comfy.org/ru/development/cloud/api-reference#%D0%B7%D0%B0%D0%BF%D1%83%D1%81%D0%BA-%D1%80%D0%B0%D0%B1%D0%BE%D1%87%D0%B8%D1%85-%D0%BF%D1%80%D0%BE%D1%86%D0%B5%D1%81%D1%81%D0%BE%D0%B2)| Отправка рабочих процессов, проверка статуса  
[Задания](https://docs.comfy.org/ru/development/cloud/api-reference#%D0%BF%D1%80%D0%BE%D0%B2%D0%B5%D1%80%D0%BA%D0%B0-%D1%81%D1%82%D0%B0%D1%82%D1%83%D1%81%D0%B0-%D0%B7%D0%B0%D0%B4%D0%B0%D1%87%D0%B8)| Отслеживание статуса задачи и очереди  
[Входы](https://docs.comfy.org/ru/development/cloud/api-reference#%D0%B7%D0%B0%D0%B3%D1%80%D1%83%D0%B7%D0%BA%D0%B0-%D0%B2%D1%85%D0%BE%D0%B4%D0%BE%D0%B2)| Загрузка изображений, масок и других входных данных  
[Выходы](https://docs.comfy.org/ru/development/cloud/api-reference#%D0%B7%D0%B0%D0%B3%D1%80%D1%83%D0%B7%D0%BA%D0%B0-%D0%B2%D1%8B%D1%85%D0%BE%D0%B4%D0%BE%D0%B2)| Загрузка сгенерированного содержимого  
[WebSocket](https://docs.comfy.org/ru/development/cloud/api-reference#websocket-%D0%B4%D0%BB%D1%8F-%D0%BF%D1%80%D0%BE%D0%B3%D1%80%D0%B5%D1%81%D1%81%D0%B0-%D0%B2-%D1%80%D0%B5%D0%B0%D0%BB%D1%8C%D0%BD%D0%BE%D0%BC-%D0%B2%D1%80%D0%B5%D0%BC%D0%B5%D0%BD%D0%B8)| Обновления прогресса в реальном времени  
[Информация об объектах](https://docs.comfy.org/ru/development/cloud/api-reference#%D0%B8%D0%BD%D1%84%D0%BE%D1%80%D0%BC%D0%B0%D1%86%D0%B8%D1%8F-%D0%BE%D0%B1-%D0%BE%D0%B1%D1%8A%D0%B5%D0%BA%D1%82%D0%B0%D1%85)| Доступные узлы и их определения  
  
## Обработка ошибок

REST-эндпоинты возвращают стандартные HTTP-коды состояния:

Статус| Описание  
---|---  
`400`| Некорректный запрос (неверный рабочий процесс, отсутствуют поля)  
`401`| Несанкционированный доступ (недействительный или отсутствующий API-ключ)  
`402`| Недостаточно кредитов  
`429`| Подписка неактивна  
`500`| Ошибка сервера  
  
Вместо этого SDK вызывают типизированные исключения, включая `Unauthorized`, `InvalidWorkflow`, `InsufficientCredits`, `QueueFull` и `JobFailed`, все они наследуются от `ComfyError`. Сбои выполнения отличаются от HTTP-ошибок. См. раздел [Обработка ошибок](https://docs.comfy.org/ru/development/cloud/api-reference#%D0%BE%D0%B1%D1%80%D0%B0%D0%B1%D0%BE%D1%82%D0%BA%D0%B0-%D0%BE%D1%88%D0%B8%D0%B1%D0%BE%D0%BA) о значениях `exception_type`, передаваемых во время выполнения.

## Дальнейшие шаги

## Развернуть в Comfy Cloud

Запускайте рабочий процесс из Python или TypeScript.

## Использование и ограничения

Ознакомьтесь с кредитами Cloud, параллелизмом и существующими интеграциями v1.

## Справочник по Cloud API

Полная документация по эндпоинтам с примерами на curl, Python и TypeScript.

## Справочник по Comfy API v2

Версионированный HTTP API, лежащий в основе обоих SDK. Используйте его из любого языка.

## Спецификация OpenAPI

Машиночитаемая спецификация API для генерации кода.

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/development/cloud/overview.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/development/cloud/overview)

[Request cancellation](https://docs.comfy.org/ru/api-reference/v2/jobs/request-cancellation)[Примеры кода](https://docs.comfy.org/ru/development/cloud/api-reference)
