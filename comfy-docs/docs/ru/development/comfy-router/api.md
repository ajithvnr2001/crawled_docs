---
url: https://docs.comfy.org/ru/development/comfy-router/api/
title: \u041e\u0431\u0437\u043e\u0440 API Comfy Router - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-03T08:48:27.878010+00:00
---

# Обзор API Comfy Router - ComfyUI

> Source: https://docs.comfy.org/ru/development/comfy-router/api/

## На этой странице

Наверх

  * Руководства
  * Примеры для отдельных моделей
  * Далее



Router API

# Обзор API Comfy Router

Копировать страницуКопировать страницу

Как работает API Comfy Router: один маршрут на каждый ID модели, а также руководства по моделям, схемам, очереди, ошибкам и счетам.

Копировать страницуКопировать страницу

Выберите модель, изучите её схему и вызовите `POST /v2/models/{provider}/{model}`. Маршрут и аутентификация одинаковы для всех моделей. Каждая модель принимает собственное нативное тело запроса и возвращает собственный нативный результат.

## Руководства

## Поиск моделей

Выведите каталог, пролистайте его и прочитайте запись одной модели.

## Схемы и результаты

Получите входную и выходную схему модели и прочитайте её результат.

## Запросы в очереди

Отправьте запуск сейчас, а затем опрашивайте, забирайте результат или отменяйте его позже.

## Ошибки и повторные попытки

Читайте ответы с ошибками и повторяйте запрос без повторного списания средств.

## Выставление счетов

За что списываются средства, оплата при отказе по политике и сверка использования.

## Примеры для отдельных моделей

  * [Google Gemini](https://docs.comfy.org/ru/development/comfy-router/models/google/gemini/code)
  * [Nano Banana 2](https://docs.comfy.org/ru/development/comfy-router/models/google/nano-banana-2/code)
  * [Nano Banana 2 Lite](https://docs.comfy.org/ru/development/comfy-router/models/google/nano-banana-2-lite/code)
  * [Nano Banana Pro](https://docs.comfy.org/ru/development/comfy-router/models/google/nano-banana-pro/code)
  * [FLUX 1.1 Pro Ultra](https://docs.comfy.org/ru/development/comfy-router/models/black-forest-labs/flux-1-1-pro-ultra-image/code)
  * [FLUX Kontext](https://docs.comfy.org/ru/development/comfy-router/models/black-forest-labs/flux-1-kontext/code)
  * [FLUX Video Upscale](https://docs.comfy.org/ru/development/comfy-router/models/black-forest-labs/flux-video-upscale/code)
  * [FLUX 3 Video](https://docs.comfy.org/ru/development/comfy-router/models/black-forest-labs/flux-3-video/code)
  * [Ideogram 4](https://docs.comfy.org/ru/development/comfy-router/models/ideogram/ideogram-v4/code)



## Далее

  * [Быстрый старт](https://docs.comfy.org/ru/development/comfy-router/quickstart): установка, вызов и сохранение изображения.
  * [Модели](https://docs.comfy.org/ru/development/comfy-router/models): просмотрите каталог и изучите примеры запросов для конкретных моделей.
  * [Заголовки](https://docs.comfy.org/ru/development/comfy-router/headers): аутентификация, идемпотентность, идентификаторы запросов и темп повторных попыток.
  * [Справочник API](https://docs.comfy.org/ru/development/comfy-router/reference): параметры эндпоинтов, схемы и коды ответов.
  * [Голос в реальном времени](https://docs.comfy.org/ru/development/comfy-router/realtime): откройте сессию Grok Voice через WebSocket с оплатой по секундам.



Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/development/comfy-router/api.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/development/comfy-router/api)

[Быстрый старт](https://docs.comfy.org/ru/development/comfy-router/quickstart)[Поиск моделей](https://docs.comfy.org/ru/development/comfy-router/discover-models)
