---
url: https://docs.comfy.org/ru/tutorials/partner-nodes/google/gemini-helium/
title: Gemini Helium \u0432 ComfyUI: \u0410\u043d\u0430\u043b\u0438\u0437 \u0432\u0438\u0434\u0435\u043e \u0438 \u0430\u0443\u0434\u0438\u043e - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-24T14:43:48.034364+00:00
---

# Gemini Helium в ComfyUI: Анализ видео и аудио - ComfyUI

> Source: https://docs.comfy.org/ru/tutorials/partner-nodes/google/gemini-helium/

## На этой странице

Наверх

  * В чём Gemini Helium хорош
  * Анализ видео и аудио Gemini Helium
  * Настройки узла, влияющие на вывод
  * Примечания



LLM

# Gemini Helium в ComfyUI: Анализ видео и аудио

Копировать страницуКопировать страницу

Анализируйте видео и аудио в узле Gemini Helium от Google Gemini: логи раскадровки с таймкодами, уровни размышления и режимы обработки длинных видео.

Копировать страницуКопировать страницу

Gemini Helium является новейшей текстовой моделью в партнёрском узле `Google Gemini`. Она принимает текст, изображения, аудиоклип, видеоклип и файлы, а возвращает текст. Официальный шаблон использует её для составления журнала сцен по видео и извлечённому из него аудио, сопоставляя видимые действия и звуки на одной временной шкале.

## В чём Gemini Helium хорош

  * **Анализ видео и аудио** : промпт шаблона формирует журнал планов с таймкодами, где описаны кадрирование и видимое действие, а также отмечено, когда возникают отдельные звуки
  * **Длинные записи** : `video_processing` добавляет `auto`, который читает короткие клипы как выборочные кадры и переключается на агентный путь для длинных видео
  * **Управление размышлениями** : пять значений `thinking_level` от `MINIMAL` до `XHIGH`; более высокие уровни требуют больше токенов на размышления и занимают больше времени
  * **Мультимодальный контекст** : до 16 изображений, один аудиоклип, один видеоклип и файлы из `Gemini Input Files`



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

## Анализ видео и аудио Gemini Helium

Загрузите видео, разделите изображение и звук и отправьте оба потока в узел `Google Gemini` с выбранной моделью Gemini Helium. Промпт по умолчанию запрашивает краткий журнал сцен с таймкодами. ![Рабочий процесс Gemini Helium считывает видео и формирует журнал сцен](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_google_gemini-1.webp)

## Запустить в Comfy Cloud

Открыть в Comfy Cloud

## Скачать рабочий процесс

Скачать JSON или найдите «Gemini Helium: Video and Audio Analysis» в Библиотеке шаблонов

**Входной материал**

## llm_pottery.mp4

Загрузите в узел `LoadVideo`

  1. Загрузите клип в `LoadVideo`. `GetVideoComponents` выделяет его аудио, а шаблон подключает видео к `video_1`, а аудио к `audio_1`
  2. Оставьте или отредактируйте промпт в `Google Gemini`, выберите `thinking_level` и `video_processing`, затем запустите рабочий процесс
  3. `Save Text` записывает текстовый файл с именем `Gemini_shot_log.txt` в папку `ComfyUI/output/Text/` с ответом модели
  4. Только для аудио отключите оба входа и подключите узел `Load Audio` к первому аудиовходу



## Настройки узла, влияющие на вывод

Параметр| Что делает  
---|---  
`model`| Выберите **Gemini Helium**. В этом же выпадающем списке также доступны Gemini 4 Neon, Hydrogen, Argon и Carbon, Gemini 3.8 Flash и более старые текстовые модели Gemini  
`thinking_level`| `MINIMAL`, `LOW`, `MEDIUM`, `HIGH` или `XHIGH`. По умолчанию узел использует `HIGH`; шаблон задаёт `MEDIUM`  
`video_processing`| `auto` использует `static` примерно до 5 минут и `agentic` для более длинных видео. `static` выбирает кадры с фиксированной частотой; `agentic` позволяет модели самостоятельно перемещаться по временной шкале  
`max_output_tokens`| Ограничение на сгенерированные токены, включая размышления. Gemini Helium принимает до 65536; шаблон задаёт 4096  
`images`, `audio`, `video`| Дополнительный мультимодальный контекст. До 16 изображений, одного аудиоклипа и одного видеоклипа на запрос  
`system_prompt`| Постоянные инструкции для модели, полезны, когда вы повторно используете один промпт для нескольких клипов  
`files`| Дополнительный файловый контекст из узла `Gemini Input Files`. Сначала загрузите файлы в `ComfyUI/input/`  
  
У Gemini Helium нет виджетов `temperature` и `top_p`. Вариативность вывода зависит от промпта, уровня размышлений и seed, а детерминированный вывод не гарантируется.

## Примечания

Для шаблона Gemini Helium требуется ComfyUI 0.50.0 или новее.

  * Этот рабочий процесс выполняется в вашей учётной записи Comfy и оплачивается теми же кредитами, что и другие партнёрские узлы. Тарифы по моделям см. в разделе [Кредиты партнёрских узлов](https://docs.comfy.org/ru/tutorials/partner-nodes/pricing), а сведения о количестве одновременных запросов см. в разделе [Лимиты одновременных запросов](https://docs.comfy.org/ru/tutorials/partner-nodes/concurrency-limits).
  * [Вызов Gemini Helium из кода](https://docs.comfy.org/ru/development/comfy-router/models/google/gemini-helium/code) через Comfy Router с примерами на Python, TypeScript, Swift и cURL.



Последнее изменение 24 декабря 2026 г.

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/tutorials/partner-nodes/google/gemini-helium.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/tutorials/partner-nodes/google/gemini-helium)

[Hunyuan3D-2](https://docs.comfy.org/ru/tutorials/3d/hunyuan3D-2)[Gemini 4 Hydrogen](https://docs.comfy.org/ru/tutorials/partner-nodes/google/gemini-4-hydrogen)
