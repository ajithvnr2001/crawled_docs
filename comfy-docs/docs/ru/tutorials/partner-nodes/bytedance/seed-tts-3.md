---
url: https://docs.comfy.org/ru/tutorials/partner-nodes/bytedance/seed-tts-3/
title: ByteDance Seed TTS 3.0 \u0432 ComfyUI: \u0442\u0435\u043a\u0441\u0442 \u0432 \u0440\u0435\u0447\u044c - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-12T00:16:23.536262+00:00
---

# ByteDance Seed TTS 3.0 в ComfyUI: текст в речь - ComfyUI

> Source: https://docs.comfy.org/ru/tutorials/partner-nodes/bytedance/seed-tts-3/

## На этой странице

Наверх

  * Текст в речь
  * Что важно знать



ByteDance

# ByteDance Seed TTS 3.0 в ComfyUI: текст в речь

Копировать страницуКопировать страницу

Превратите сценарий в готовый голос с Seed TTS 3.0 в ComfyUI: 538 голосов, 119 языков, аудиотеги и SRT-субтитры из одного узла.

Копировать страницуКопировать страницу

Seed TTS 3.0 превращает сценарий в готовый голос. Каждый из 538 голосов может говорить на любом из 119 поддерживаемых языков и диалектов: `language` задаёт акцент, но не переводит текст. Аудиотеги задают подачу: тег эмоции или подачи вроде `[excited]` или `[whispering]` влияет на следующие за ним слова, а вокальный тег вроде `[laughs]` или `[sighs]` вставляет звук в этом месте. Всё в квадратных скобках никогда не произносится, а сами теги остаются на английском независимо от языка сценария.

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

## Текст в речь

Введите сценарий в **ByteDance Seed TTS 3.0** и запустите рабочий процесс. Запуск сохраняет MP3 и субтитры; шаблон записывает SRT через `SaveText` в файл `.txt`, поэтому перед загрузкой в плеер или редактор смените расширение на `.srt`. ![Превью рабочего процесса текст в речь Seed TTS 3.0](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_bytedance_seed_tts3-1.webp)

## Запустить в Comfy Cloud

Открыть в Comfy Cloud

## Скачать рабочий процесс

Скачайте JSON или найдите «Seed TTS 3.0: Text to Speech» в библиотеке шаблонов

## Что важно знать

  * До 10 000 символов за запуск. Длинные сценарии разбивайте на части.
  * `markdown_filter` включён по умолчанию, поэтому `#` и `**` удаляются, а не читаются вслух.
  * `subtitles` остаётся пустым для языков без поддержки таймингов. Длинный текст тоже возвращается без субтитров, если хвост без таймингов превышает пять секунд.
  * Полный список 82 тегов есть в [руководстве ByteDance по Seed TTS 3.0](https://docs.byteplus.com/en/docs/byteplusvoice/seed-tts-3).



Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/tutorials/partner-nodes/bytedance/seed-tts-3.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/tutorials/partner-nodes/bytedance/seed-tts-3)

[Руководство по промптам](https://docs.comfy.org/ru/tutorials/partner-nodes/fishaudio/prompt-guide)[Seed Audio 1.5](https://docs.comfy.org/ru/tutorials/partner-nodes/bytedance/seed-audio-1-5)
