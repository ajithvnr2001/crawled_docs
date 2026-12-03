---
url: https://docs.comfy.org/ru/tutorials/partner-nodes/topaz/video-enhance-starlight-precise-2-5/
title: Topaz Starlight Precise 2.5 - \u0423\u0432\u0435\u043b\u0438\u0447\u0435\u043d\u0438\u0435 \u0440\u0430\u0437\u0440\u0435\u0448\u0435\u043d\u0438\u044f \u0432\u0438\u0434\u0435\u043e \u0441 \u043f\u043e\u043c\u043e\u0449\u044c\u044e \u0418\u0418 - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-03T08:49:40.034487+00:00
---

# Topaz Starlight Precise 2.5 - Увеличение разрешения видео с помощью ИИ - ComfyUI

> Source: https://docs.comfy.org/ru/tutorials/partner-nodes/topaz/video-enhance-starlight-precise-2-5/

## На этой странице

Наверх

  * Для чего подходит Topaz Starlight Precise 2.5
  * Примеры результатов
  * Topaz Starlight Precise 2.5
    * Обзор рабочего процесса
    * Как запустить
  * Начать



Topaz

# Topaz Starlight Precise 2.5 - Увеличение разрешения видео с помощью ИИ

Копировать страницуКопировать страницу

Увеличение разрешения видео с Topaz Starlight Precise 2.5 в ComfyUI: более чёткий результат 4K и меньше артефактов для игрового видео

Копировать страницуКопировать страницу

Topaz Starlight Precise 2.5: это модель увеличения разрешения видео, доступная в ComfyUI через партнёрские узлы Topaz. Она увеличивает разрешение MP4-видео до 4K, обеспечивая более чёткий результат и меньше артефактов.

## Для чего подходит Topaz Starlight Precise 2.5

  * **Увеличение разрешения до 4K** : увеличивает разрешение MP4-видео до 4K
  * **Более чёткий результат** : более чёткое изображение с меньшим числом артефактов
  * **Игровое видео (live-action)** : уменьшенное число артефактов делает модель хорошим выбором для live-action-видео
  * **Варианты разрешения** : вывод в FullHD (1080p) или 4K (2160p)



## Примеры результатов

Увеличение разрешения видео с помощью модели Starlight Precise 2.5: показан более чёткий улучшенный результат.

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

## Topaz Starlight Precise 2.5

Увеличьте разрешение видео и получите более чёткий результат с моделью Starlight Precise 2.5. Этот рабочий процесс увеличивает разрешение MP4-видео до 4K, обеспечивая более чёткое изображение и меньше артефактов.

## Запустить в Comfy Cloud

Открыть в Comfy Cloud

## Скачать рабочий процесс

Скачайте JSON или найдите «Topaz Starlight Precise 2.5» в библиотеке шаблонов

### Обзор рабочего процесса

В этом рабочем процессе используются три узла:

  * **LoadVideo** : передаёт исходное видео
  * **TopazVideoEnhanceV2** : основной узел, настроенный на модель увеличения разрешения `Starlight Precise 2.5`
  * **SaveVideo** : сохраняет улучшенное видео



### Как запустить

  1. **Загрузите видео** : подключите ваше MP4-видео к узлу **LoadVideo**
  2. **Выберите модель увеличения разрешения** : оставьте `Starlight Precise 2.5` на узле **TopazVideoEnhanceV2**
  3. **Задайте разрешение** : `FullHD (1080p)` или `4K (2160p)`
  4. **Нажмите Queue** : нажмите `Ctrl+Enter`, чтобы сгенерировать



## Начать

  1. Обновите ComfyUI до последней версии
  2. Перейдите в библиотеку шаблонов и найдите `Topaz Starlight Precise 2.5`



Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/tutorials/partner-nodes/topaz/video-enhance-starlight-precise-2-5.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/tutorials/partner-nodes/topaz/video-enhance-starlight-precise-2-5)

[Topaz Labs](https://docs.comfy.org/ru/tutorials/partner-nodes/topaz/overview)[Video Enhance Astra](https://docs.comfy.org/ru/tutorials/partner-nodes/topaz/video-enhance-astra)
