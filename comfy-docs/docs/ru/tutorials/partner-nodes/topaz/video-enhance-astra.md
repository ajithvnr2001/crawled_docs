---
url: https://docs.comfy.org/ru/tutorials/partner-nodes/topaz/video-enhance-astra/
title: Topaz Astra Video Creative Upscale: \u0443\u0432\u0435\u043b\u0438\u0447\u0435\u043d\u0438\u0435 \u0440\u0430\u0437\u0440\u0435\u0448\u0435\u043d\u0438\u044f \u0432\u0438\u0434\u0435\u043e \u0441 \u043f\u043e\u043c\u043e\u0449\u044c\u044e \u0418\u0418 - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-03T08:49:40.464115+00:00
---

# Topaz Astra Video Creative Upscale: увеличение разрешения видео с помощью ИИ - ComfyUI

> Source: https://docs.comfy.org/ru/tutorials/partner-nodes/topaz/video-enhance-astra/

## На этой странице

Наверх

  * Для чего подходит Topaz Astra Video Creative Upscale
  * Topaz Astra: Video Creative Upscale
    * Обзор рабочего процесса
    * Шаги выполнения
  * Начать



Topaz

# Topaz Astra Video Creative Upscale: увеличение разрешения видео с помощью ИИ

Копировать страницуКопировать страницу

Увеличение и улучшение видео с Topaz Astra в ComfyUI: модель Starlight (Astra) Fast и необязательная интерполяция кадров apo-8

Копировать страницуКопировать страницу

Topaz Astra Video Creative Upscale доступен в ComfyUI через партнёрские узлы Topaz. Он увеличивает разрешение и улучшает видео с помощью модели Starlight (Astra) Fast, при необходимости в сочетании с интерполяцией кадров apo-8 для повышения частоты кадров. Рабочий процесс принимает на вход MP4 и выдаёт улучшенный MP4.

## Для чего подходит Topaz Astra Video Creative Upscale

  * **Творческое увеличение разрешения видео** : увеличивает разрешение и улучшает видео с помощью модели Starlight (Astra) Fast
  * **Необязательная интерполяция кадров** : переключитесь на модель интерполяции apo-8, чтобы повысить частоту кадров и сгладить движение
  * **Целевые разрешения** : вывод в FullHD (1080p) или 4K (2160p)
  * **Простой ввод и вывод** : принимает на вход MP4 и выдаёт улучшенный MP4



Чтобы использовать Партнёрские узлы, убедитесь, что вы правильно авторизованы и находитесь в разрешённой сетевой среде. Обратитесь к разделу [Обзор партнёрских узлов](https://docs.comfy.org/ru/tutorials/partner-nodes/overview) документации, чтобы узнать конкретные требования к использованию Партнёрских узлов.

  * Локальные пользователи

  * Пользователи Cloud




Убедитесь, что ваш ComfyUI обновлён.

  * [Скачать ComfyUI](https://www.comfy.org/download)
  * [Руководство по обновлению](https://docs.comfy.org/ru/installation/update_comfyui)

Рабочие процессы из этого руководства можно найти в [шаблонах рабочих процессов](https://docs.comfy.org/ru/interface/features/template). Если вы не можете найти их в шаблонах, возможно, ваш ComfyUI устарел.Если при загрузке рабочего процесса отсутствуют узлы, возможные причины:

  1. Вы используете не последнюю версию ComfyUI (ночную версию)
  2. Некоторые узлы не удалось импортировать при запуске



  * [Cloud](https://cloud.comfy.org) обновляется ПОСЛЕ выпуска стабильной версии ComfyUI.

Поэтому, если в этом документе отсутствует какой-либо встроенный узел, это может быть связано с тем, что новые встроенные узлы ещё не выпущены в последней стабильной версии. Пожалуйста, дождитесь следующего стабильного релиза.

## Topaz Astra: Video Creative Upscale

Увеличьте разрешение и улучшите видео с помощью модели Starlight (Astra) Fast, при необходимости с интерполяцией кадров apo-8 для сглаживания движения. ![Предпросмотр рабочего процесса Topaz Astra Video Creative Upscale](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_topaz_video_enhance-1.webp)

## Запустить в Comfy Cloud

Открыть в Comfy Cloud

## Скачать рабочий процесс

Скачайте JSON или найдите «Topaz Astra» в библиотеке шаблонов

### Обзор рабочего процесса

Этот рабочий процесс использует три узла:

  * **LoadVideo** : предоставляет исходное видео
  * **TopazVideoEnhanceV2** : основной узел, настроенный на модель увеличения разрешения `Starlight (Astra) Fast`
  * **SaveVideo** : сохраняет улучшенное видео



### Шаги выполнения

  1. **Загрузите видео** : подключите ваше MP4 к узлу **LoadVideo**
  2. **Выберите апскейлер** : оставьте `Starlight (Astra) Fast` на узле **TopazVideoEnhanceV2**
  3. **Задайте разрешение** : `FullHD (1080p)` или `4K (2160p)`
  4. **Необязательная интерполяция кадров** : переключите модель интерполяции на `apo-8`, чтобы повысить частоту кадров
  5. **Нажмите Queue** : нажмите `Ctrl+Enter`, чтобы сгенерировать



## Начать

  1. Обновите ComfyUI до последней версии
  2. Перейдите в библиотеке шаблонов и найдите `Topaz Astra`



Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/tutorials/partner-nodes/topaz/video-enhance-astra.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/tutorials/partner-nodes/topaz/video-enhance-astra)

[Starlight Precise 2.5](https://docs.comfy.org/ru/tutorials/partner-nodes/topaz/video-enhance-starlight-precise-2-5)[Astra 2](https://docs.comfy.org/ru/tutorials/partner-nodes/topaz/astra-2)
