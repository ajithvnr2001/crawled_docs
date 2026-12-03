---
url: https://docs.comfy.org/ru/development/comfy-router/discover-models/
title: \u041d\u0430\u0439\u0442\u0438 \u043c\u043e\u0434\u0435\u043b\u0438 Comfy Router - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-03T08:48:28.172631+00:00
---

# Найти модели Comfy Router - ComfyUI

> Source: https://docs.comfy.org/ru/development/comfy-router/discover-models/

## На этой странице

Наверх

  * Просмотреть каталог
    * Пагинация
  * Прочитать модель
  * Далее



Router API

# Найти модели Comfy Router

Копировать страницуКопировать страницу

Получите каталог Comfy Router через GET /v2/models, листайте его с помощью курсоров и находите запись модели по её ID.

Копировать страницуКопировать страницу

Каждая модель Router адресуется по ID вида `{provider}/{model}`. Используйте каталог, чтобы найти этот ID, а затем вызовите `POST /v2/models/{provider}/{model}`.

## Просмотреть каталог

Перечислите модели с тем же API-ключом, который используется для генерации:
    
    
    curl -H "X-API-Key: $COMFY_API_KEY" \
      "https://api.comfy.org/v2/models?limit=50"
    

Сокращённый ответ каталога:
    
    
    {
      "data": [
        {
          "id": "bfl/flux-2-pro",
          "provider": "bfl",
          "model": "flux-2-pro",
          "billing": { "charges_on_policy_rejection": "no" }
        }
      ],
      "has_more": true,
      "next_cursor": "example-cursor",
      "limit": 50
    }
    

Используйте `id` в пути вызова. Объект `billing` содержит факты о выставлении счетов, а не цену. Прочитайте [выставление счетов при отказе по политике](https://docs.comfy.org/ru/development/comfy-router/billing#%D1%81%D0%B2%D0%B5%D0%B4%D0%B5%D0%BD%D0%B8%D1%8F-%D0%BE-%D1%81%D0%BF%D0%B8%D1%81%D0%B0%D0%BD%D0%B8%D0%B8-%D1%81%D1%80%D0%B5%D0%B4%D1%81%D1%82%D0%B2-%D0%B7%D0%B0-%D0%BC%D0%BE%D0%B4%D0%B5%D0%BB%D0%B8), прежде чем полагаться на него.

### Пагинация

  * Когда `has_more` равно `true`, передайте полученный `next_cursor` как `cursor`. Остановитесь, когда `has_more` равно `false`, даже если ранее полученная страница была короче запрошенной.
  * Считайте курсоры непрозрачными. Кодируйте значение для URL, например в cURL `--get --data-urlencode "cursor=$NEXT_CURSOR"`; не вычисляйте смещения и не изменяйте курсор.
  * `limit` по умолчанию равен 20 и ограничен сверху значением 100. Значения выше предела обрезаются; ноль и отрицательные значения выбирают значение по умолчанию. В ответе указывается фактически использованный лимит.
  * Недействительный курсор возвращает `400` / `invalid_input`. Список при этом не перезапускается незаметно.
  * Курсор может оставаться действительным при обновлениях каталога, но обход не является снимком состояния: модель, добавленная до вашей текущей позиции, может не появиться в этом обходе.

`503` / `service_unavailable` является временной ошибкой. Повторите попытку с задержкой; не считайте это пустым каталогом. Методы запуска SDK вызывают выбранную модель напрямую.

## Прочитать модель

Получите запись каталога напрямую, если знаете ID модели:
    
    
    curl -H "X-API-Key: $COMFY_API_KEY" \
      https://api.comfy.org/v2/models/bfl/flux-2-pro
    

Эндпоинт сведений о модели позволяет не обходить весь каталог. Полный набор полей записи описан в [справочнике API](https://docs.comfy.org/ru/development/comfy-router/reference).

## Далее

  * [Схемы и результаты](https://docs.comfy.org/ru/development/comfy-router/schemas): прочитайте схему входов и выходов модели перед её вызовом.
  * [Все модели](https://docs.comfy.org/ru/development/comfy-router/models): просмотрите каталог с рабочим запросом для каждой модели.



Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/development/comfy-router/discover-models.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/development/comfy-router/discover-models)

[Обзор](https://docs.comfy.org/ru/development/comfy-router/api)[Схемы и результаты](https://docs.comfy.org/ru/development/comfy-router/schemas)
