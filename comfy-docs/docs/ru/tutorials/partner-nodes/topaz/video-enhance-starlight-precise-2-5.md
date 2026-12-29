---
url: https://docs.comfy.org/ru/tutorials/partner-nodes/topaz/video-enhance-starlight-precise-2-5/
title: Topaz Starlight Precise 2.5 \u0432 ComfyUI: \u0443\u0432\u0435\u043b\u0438\u0447\u0435\u043d\u0438\u0435 \u0440\u0430\u0437\u0440\u0435\u0448\u0435\u043d\u0438\u044f \u0432\u0438\u0434\u0435\u043e \u0441 \u043f\u043e\u043c\u043e\u0449\u044c\u044e \u0418\u0418 - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-29T15:41:03.058774+00:00
---

# Topaz Starlight Precise 2.5 в ComfyUI: увеличение разрешения видео с помощью ИИ - ComfyUI

> Source: https://docs.comfy.org/ru/tutorials/partner-nodes/topaz/video-enhance-starlight-precise-2-5/

## На этой странице

Наверх

  * Для чего подходит Topaz Starlight Precise 2.5
  * Примеры результатов
  * Запустить Starlight Precise 2.5
    * Как запустить
  * Начать



Topaz

# Topaz Starlight Precise 2.5 в ComfyUI: увеличение разрешения видео с помощью ИИ

Копировать страницуКопировать страницу

Увеличение разрешения видео с Topaz Starlight Precise 2.5 на классическом узле Topaz Video Enhance: чёткий 4K, меньше артефактов, подходит для live-action

Копировать страницуКопировать страницу

Topaz Starlight Precise 2.5 является моделью увеличения разрешения видео, доступной в ComfyUI через партнёрские узлы Topaz. Она увеличивает разрешение видео до 4K, обеспечивая более чёткий результат и меньше артефактов.

Starlight Precise 2.5 теперь работает только на классическом узле **Topaz Video Enhance (Legacy)**. Шаблон, который раньше поставлялся с этой моделью, `api_topaz_starlight_precise25`, был перенацелен и теперь использует Starlight 2.7 в пресете действия. Для актуальных рабочих процессов см. [Topaz Starlight 2.7](https://docs.comfy.org/ru/tutorials/partner-nodes/topaz/video-enhance-starlight-2-7) и [Topaz Starlight Fast 3](https://docs.comfy.org/ru/tutorials/partner-nodes/topaz/video-enhance-starlight-fast-3).

## Для чего подходит Topaz Starlight Precise 2.5

  * **Увеличение разрешения до 4K** : увеличивает разрешение видео до 4K
  * **Более чёткий результат** : более чёткое изображение с меньшим числом артефактов
  * **Игровое видео (live-action)** : уменьшенное число артефактов делает модель хорошим выбором для live-action-видео
  * **Варианты разрешения** : вывод в FullHD (1080p) или 4K (2160p)



## Примеры результатов

Увеличение разрешения видео с помощью модели Starlight Precise 2.5: показан более чёткий улучшенный результат:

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

## Запустить Starlight Precise 2.5

Добавьте узел **Topaz Video Enhance (Legacy)** из библиотеки нод, разместите перед ним узел загрузки клипа и выберите `Starlight Precise 2.5` в раскрывающемся списке `upscaler_model`. В том же раскрывающемся списке также доступны `Astra 2`, `Starlight (Astra) Fast`, `Starlight (Astra) Creative` и `Disabled`. Более новые модели Starlight 2.7 и Starlight Fast 3 относятся к текущему узлу **Topaz Video Enhance**.

### Как запустить

  1. **Загрузите видео** : загрузите или выберите ваш клип в узле **LoadVideo**
  2. **Выберите модель увеличения разрешения** : установите для `upscaler_model` значение `Starlight Precise 2.5` на узле **Topaz Video Enhance (Legacy)** (`TopazVideoEnhanceV2`)
  3. **Задайте разрешение** : `FullHD (1080p)` или `4K (2160p)`
  4. **Нажмите Queue** : нажмите `Ctrl+Enter`, чтобы запустить



## Начать

  1. Обновите ComfyUI до последней версии
  2. Добавьте **Topaz Video Enhance (Legacy)** из библиотеки нод и установите для `upscaler_model` значение `Starlight Precise 2.5`



Последнее изменение 29 декабря 2026 г.

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/tutorials/partner-nodes/topaz/video-enhance-starlight-precise-2-5.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/tutorials/partner-nodes/topaz/video-enhance-starlight-precise-2-5)

[Starlight 2.7](https://docs.comfy.org/ru/tutorials/partner-nodes/topaz/video-enhance-starlight-2-7)[Video Enhance Astra](https://docs.comfy.org/ru/tutorials/partner-nodes/topaz/video-enhance-astra)
