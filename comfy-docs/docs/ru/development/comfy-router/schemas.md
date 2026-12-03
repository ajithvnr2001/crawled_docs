---
url: https://docs.comfy.org/ru/development/comfy-router/schemas/
title: \u0421\u0445\u0435\u043c\u044b \u0438 \u0440\u0435\u0437\u0443\u043b\u044c\u0442\u0430\u0442\u044b \u043c\u043e\u0434\u0435\u043b\u0435\u0439 Comfy Router - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-03T08:49:06.907623+00:00
---

# Схемы и результаты моделей Comfy Router - ComfyUI

> Source: https://docs.comfy.org/ru/development/comfy-router/schemas/

## На этой странице

Наверх

  * Чтение схем входа и выхода
    * Кэширование схемы
  * Валидация и резервные схемы
  * Чтение результата
  * Далее



Router API

# Схемы и результаты моделей Comfy Router

Копировать страницуКопировать страницу

Получите OpenAPI-схемы входа и выхода модели Router, кэшируйте их через ETag и узнайте нативную форму результата.

Копировать страницуКопировать страницу

Каждая модель Router принимает собственное нативное тело запроса и возвращает собственный нативный результат. Изучите схему модели, чтобы узнать и то, и другое.

## Чтение схем входа и выхода

Каждая модель предоставляет отдельный документ OpenAPI:
    
    
    curl --dump-header schema-headers.txt \
      -H "X-API-Key: $COMFY_API_KEY" \
      https://api.comfy.org/v2/models/bfl/flux-2-pro/openapi.json
    

В операции модели `requestBody` описывает вход, а ответ `200` описывает выход, если схема выхода была составлена. Валидация входа и документация выхода различаются: Router проверяет запрос по схеме входа, но не проверяет возвращённый результат провайдера по схеме выхода. Проверьте тип медиа выхода, а также его поля. У несозданного выхода может быть `*/*`, а некоторые модели возвращают двоичные данные вместо JSON.

### Кэширование схемы

Сохраните схему и её `ETag`. При следующем запросе схемы передайте этот ETag в `If-None-Match`. Ответ `304` не имеет тела; оставьте кэшированный документ. Ответ `200` предоставляет документ замены и ETag.
    
    
    curl -H "X-API-Key: $COMFY_API_KEY" \
      -H 'If-None-Match: "previous-etag-value"' \
      https://api.comfy.org/v2/models/bfl/flux-2-pro/openapi.json
    

Маршрут схемы использует `Cache-Control: private, must-revalidate`. Держите аутентифицированные ответы вне общих кэшей. Это поведение ETag/304 относится только к эндпоинту схемы.

## Валидация и резервные схемы

Составленная схема входа отклоняет недопустимые поля до вызова провайдера с кодом `422` и массивом `detail[]`. Прочитайте пути полей в `loc`; см. [ошибки валидации](https://docs.comfy.org/ru/development/comfy-router/errors#%D0%BE%D1%88%D0%B8%D0%B1%D0%BA%D0%B8-%D0%B2%D0%B0%D0%BB%D0%B8%D0%B4%D0%B0%D1%86%D0%B8%D0%B8). Некоторые схемы принимают любой объект JSON и устанавливают `x-comfy-input-schema-authored: false`. Router передаёт такие запросы без валидации для конкретной модели, поэтому провайдер всё равно может их отклонить.

## Чтение результата

Router возвращает терминальную форму результата каждой модели. Общей обёртки для изображений, видео или текста нет: вывод изображения BFL использует `result.sample`, тогда как другие модели могут возвращать списки URL или встроенные байты. Некоторые URL ассетов переразмещаются Comfy; другие остаются URL провайдера или встроенными байтами. См. [ассеты результата](https://docs.comfy.org/ru/development/comfy-router/reference#%D0%B0%D1%81%D1%81%D0%B5%D1%82%D1%8B-%D1%80%D0%B5%D0%B7%D1%83%D0%BB%D1%8C%D1%82%D0%B0%D1%82%D0%BE%D0%B2) и своевременно скачивайте ассеты с истекающим сроком. Повторные воспроизведения не продлевают URL.

## Далее

  * [Запросы в очереди](https://docs.comfy.org/ru/development/comfy-router/queue): отправьте запуск и соберите результат позже.
  * [Ошибки и повторные попытки](https://docs.comfy.org/ru/development/comfy-router/errors): обрабатывайте сбои, не платя дважды.



Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/development/comfy-router/schemas.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/development/comfy-router/schemas)

[Поиск моделей](https://docs.comfy.org/ru/development/comfy-router/discover-models)[Запросы в очереди](https://docs.comfy.org/ru/development/comfy-router/queue)
