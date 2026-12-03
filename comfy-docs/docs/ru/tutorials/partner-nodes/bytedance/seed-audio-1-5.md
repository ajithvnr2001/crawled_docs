---
url: https://docs.comfy.org/ru/tutorials/partner-nodes/bytedance/seed-audio-1-5/
title: ByteDance Seed Audio 1.5 \u0432 ComfyUI: \u0440\u0435\u0447\u044c, \u0434\u0443\u0431\u043b\u044f\u0436 \u0438 \u0441\u0442\u0435\u043c\u044b - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-03T08:49:30.938025+00:00
---

# ByteDance Seed Audio 1.5 в ComfyUI: речь, дубляж и стемы - ComfyUI

> Source: https://docs.comfy.org/ru/tutorials/partner-nodes/bytedance/seed-audio-1-5/

## На этой странице

Наверх

  * Формат промпта
  * Текст в аудио
  * Текст + аудио в аудио
  * Дубляж видео
  * Перевод видео
  * Разделение на стемы
  * Что важно знать



ByteDance

# ByteDance Seed Audio 1.5 в ComfyUI: речь, дубляж и стемы

Копировать страницуКопировать страницу

Генерируйте сцены с речью, музыкой и эффектами, клонируйте голоса, дублируйте или переводите видео и разделяйте микс на стемы с Seed Audio 1.5 в ComfyUI.

Копировать страницуКопировать страницу

Seed Audio 1.5 превращает написанную сцену в готовое аудио: речь, фоновые звуки, эффекты и музыку за один проход. Эта же модель клонирует голоса, заменяет или переводит диалог в видео, а также разделяет микс на вокал, эффекты и музыку. Запуск длится до 360 секунд, промпты вмещают до 10,000 символов, а речь поддерживает 33 языка.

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

## Формат промпта

Каждая строка, которая должна быть озвучена, заключается в двойные кавычки. Текст вне кавычек является указанием, а не речью. Укажите голос и манеру подачи вне кавычек, а музыкальную подложку опишите через то, что слышно, например: `[Music: sparse upright piano, low dynamic, fades at the end]`.

## Текст в аудио

Опишите сцену, и узел вернёт микс на аудиовыходе плюс SRT в `subtitles`. В шаблоне используется предустановленный голос; переключите `reference_mode` на `voice clips`, чтобы клонировать до шести клипов, или на `character image`, чтобы голос выбирался по портрету. ![Предпросмотр рабочего процесса Seed Audio 1.5: Text to Audio](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_bytedance_seed_audio1_5_t2a-1.webp)

## Запустить в Comfy Cloud

Открыть в Comfy Cloud

## Скачать рабочий процесс

Скачать JSON или найдите «Seed Audio 1.5: Text to Audio» в Библиотеке шаблонов

## Текст + аудио в аудио

Клонируйте голоса из коротких клипов и создайте с их помощью новую сцену. Привяжите каждый голос один раз через сокет (`@Audio1 says`, `@Audio2 replies`); используются первые 30 секунд каждого клипа, максимум шесть клипов. ![Предпросмотр рабочего процесса Seed Audio 1.5: Text + Audio to Audio](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_bytedance_seed_audio1_5_ta2a-1.webp)

## Запустить в Comfy Cloud

Открыть в Comfy Cloud

## Скачать рабочий процесс

Скачайте JSON или найдите «Seed Audio 1.5: Text + Audio to Audio» в Библиотеке шаблонов

**Входные материалы**

## seed_audio_1_5_voice_ref_woman.mp3

Загрузите в голосовой вход `@Audio1`

## seed_audio_1_5_voice_ref_man.mp3

Загрузите в голосовой вход `@Audio2`

## Дубляж видео

Замените речь в клипе, сохранив фоновые звуки, эффекты и музыку. Клипы могут длиться от 4 секунд до 6 минут; всё, что превышает разрешение 1920x1080, масштабируется вниз. Рот не анимируется заново, поэтому это замена звуковой дорожки, а не синхронизация губ. `pitch_rate` сдвигает готовый голос в полутонах. ![Предпросмотр рабочего процесса Seed Audio 1.5: Video Dubbing](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_bytedance_seed_audio1_5_video_dubbing-1.webp)

## Запустить в Comfy Cloud

Открыть в Comfy Cloud

## Скачать рабочий процесс

Скачайте JSON или найдите «Seed Audio 1.5: Video Dubbing» в Библиотеке шаблонов

**Входной материал**

## seed_audio_1_5_dubbing_input.mp4

Загрузите в узел `LoadVideo`. 5-секундный клип с говорящим человеком

## Перевод видео

Переведите речь в клипе на другой язык и озвучьте её заново голосом говорящего, при этом музыка, эффекты и тайминг останутся неизменными. `target_language` выбирает один из 30 языков. `translation` со значением `auto` выполняет перевод за вас, `glossary` закрепляет имена, а `custom subtitles` принимает ваш собственный SRT. Рот по-прежнему следует за исходным языком, поэтому добавьте узел синхронизации губ, если губы должны совпадать. ![Предпросмотр рабочего процесса Seed Audio 1.5: Video Translation](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_bytedance_seed_audio1_5_video_translation-1.webp)

## Запустить в Comfy Cloud

Открыть в Comfy Cloud

## Скачать рабочий процесс

Скачайте JSON или найдите «Seed Audio 1.5: Video Translation» в библиотеке шаблонов

**Исходный материал**

## seed_audio_1_5_dubbing_input.mp4

Загрузите в узел `LoadVideo`. Пять секунд английской речи поверх музыкальной подложки

## Разделение на стемы

Разделите готовый микс на `vocals`, `effects` и `music`, каждый компонент на отдельном выходе. Отсутствующий в миксе стем возвращается пустым. Чтобы восстановить чистую речь, сюда обычно подают аудио из видео. ![Предпросмотр рабочего процесса Seed Audio 1.5: Stem Separation](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_bytedance_seed_audio1_5_stem_separation-1.webp)

## Запустить в Comfy Cloud

Открыть в Comfy Cloud

## Скачать рабочий процесс

Скачать JSON или найти «Seed Audio 1.5: Stem Separation» в библиотеке шаблонов

**Входной материал**

## seed_audio_1_5_stem_input.mp3

Загрузите в узел `LoadAudio`. Сцена в кафе длительностью 15 секунд

## Что важно знать

  * **Seed** : определяет, выполняется ли узел повторно. Результаты недетерминированы, поэтому одно и то же значение seed не воспроизводит одно и то же аудио.
  * **Субтитры** : узлы текст в аудио и дубляжа возвращают SRT в `subtitles`, который шаблоны сохраняют рядом с аудио.



Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/tutorials/partner-nodes/bytedance/seed-audio-1-5.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/tutorials/partner-nodes/bytedance/seed-audio-1-5)

[Руководство по промптам](https://docs.comfy.org/ru/tutorials/partner-nodes/fishaudio/prompt-guide)[Seed Audio 1 0](https://docs.comfy.org/ru/tutorials/partner-nodes/bytedance/seed-audio-1-0)
