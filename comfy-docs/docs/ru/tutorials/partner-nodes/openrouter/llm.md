---
url: https://docs.comfy.org/ru/tutorials/partner-nodes/openrouter/llm/
title: OpenRouter LLM \u0432 ComfyUI: \u043c\u043d\u043e\u0436\u0435\u0441\u0442\u0432\u043e \u043c\u043e\u0434\u0435\u043b\u0435\u0439 \u0432 \u043e\u0434\u043d\u043e\u043c \u0443\u0437\u043b\u0435 - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-03T08:49:38.001192+00:00
---

# OpenRouter LLM в ComfyUI: множество моделей в одном узле - ComfyUI

> Source: https://docs.comfy.org/ru/tutorials/partner-nodes/openrouter/llm/

## На этой странице

Наверх

  * Что умеет OpenRouter LLM
  * Поддерживаемые модели
  * Входы для конкретных моделей
    * OpenRouter LLM
    * Дополнительные примечания



OpenRouter

# OpenRouter LLM в ComfyUI: множество моделей в одном узле

Копировать страницуКопировать страницу

Партнёрский узел OpenRouter LLM в ComfyUI для чата, рассуждений, работы с изображениями и ответов с опорой на веб от многих провайдеров моделей.

Копировать страницуКопировать страницу

[OpenRouter](https://openrouter.ai): это единая платформа маршрутизации для больших языковых моделей. Она открывает доступ ко множеству провайдеров через один API, поэтому вы можете переключать модели, не меняя свою интеграцию. ComfyUI подключается через партнёрский узел **OpenRouter LLM** , который предлагает подобранный список текстовых и мультимодальных моделей (Claude, GPT, Gemini, Grok, Meta Muse, DeepSeek, Qwen, Mistral, GLM, Kimi и Perplexity Sonar) в одном узле.

## Что умеет OpenRouter LLM

  * **Текстовый чат** : промпты и необязательный `system_prompt` для инструкций по роли или задаче
  * **Работа с изображениями** : прикрепляйте референсные изображения на поддерживаемых моделях (количество слотов зависит от модели)
  * **Видеовход** : модели Gemini 3.5 Flash, Qwen 3.6 Plus/Flash и Meta Muse принимают необязательные референсные видео
  * **Рассуждения** : `reasoning_effort` для моделей рассуждений и frontier-reasoning (`off`, `low`, `medium`, `high`). Модели Meta Muse всегда выполняют рассуждения, поэтому их уровни начинаются с `minimal` без `off`
  * **Веб-поиск** : модели Perplexity Sonar предоставляют `search_context_size` для ответов с опорой на источники

Цены на токены указаны в разделе [Цены на партнёрские узлы](https://docs.comfy.org/ru/tutorials/partner-nodes/pricing#openrouter).

## Поддерживаемые модели

Модель| Изображения (макс. количество)| Видео| Дополнительные параметры  
---|---|---|---  
`anthropic/claude-opus-5`| 20| Нет| Reasoning effort  
`anthropic/claude-opus-4.8`| 20| Нет| Reasoning effort  
`anthropic/claude-opus-4.7`| 20| Нет| Reasoning effort  
`anthropic/claude-fable-5`| 20| Нет| Reasoning effort  
`anthropic/claude-sonnet-5`| 20| Нет| Reasoning effort  
`anthropic/claude-haiku-4.5`| 20| Нет| Reasoning effort  
`openai/gpt-5.6-sol-pro`| 20| Нет| Reasoning effort  
`openai/gpt-5.6-sol`| 20| Нет| Reasoning effort  
`openai/gpt-5.6-terra-pro`| 20| Нет| Reasoning effort  
`openai/gpt-5.6-terra`| 20| Нет| Reasoning effort  
`openai/gpt-5.6-luna-pro`| 20| Нет| Reasoning effort  
`openai/gpt-5.6-luna`| 20| Нет| Reasoning effort  
`openai/gpt-5.5-pro`| 20| Нет| Reasoning effort  
`openai/gpt-5.5`| 20| Нет| Reasoning effort  
`google/gemini-3.5-flash`| 20| До 4| Reasoning effort  
`x-ai/grok-4.5`| 20| Нет| Reasoning effort  
`x-ai/grok-4.20`| 20| Нет| Reasoning effort  
`x-ai/grok-4.3`| 20| Нет| Reasoning effort  
`meta/muse-wonder`| 50| До 5| Reasoning effort, всегда включён  
`meta/muse-spark-1.3`| 50| До 5| Reasoning effort, всегда включён  
`meta/muse-ember`| 50| До 5| Reasoning effort, всегда включён  
`deepseek/deepseek-v4-pro`| Нет| Нет| Reasoning effort  
`deepseek/deepseek-v4-flash`| Нет| Нет| Reasoning effort  
`deepseek/deepseek-v3.2`| Нет| Нет| Reasoning effort  
`qwen/qwen3.6-plus`| 10| До 4| Reasoning effort  
`qwen/qwen3.6-flash`| 10| До 4| Reasoning effort  
`mistralai/mistral-large-2512`| 8| Нет| Нет  
`mistralai/mistral-medium-3-5`| 8| Нет| Reasoning effort  
`z-ai/glm-4.6`| Нет| Нет| Reasoning effort  
`z-ai/glm-5`| Нет| Нет| Reasoning effort  
`moonshotai/kimi-k3`| 10| Нет| Reasoning effort  
`moonshotai/kimi-k2.6`| 10| Нет| Reasoning effort  
`perplexity/sonar-pro`| Нет| Нет| Search context size  
`perplexity/sonar-reasoning-pro`| Нет| Нет| Search context size, reasoning effort  
`perplexity/sonar-deep-research`| Нет| Нет| Search context size, reasoning effort  
  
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

## Входы для конкретных моделей

Раскрывающийся список **model** представляет собой динамический комбо. При смене модели узел обновляет набор отображаемых входов:

  * **Слоты изображений** : отображаются только для моделей с поддержкой vision; количество слотов соответствует лимиту модели
  * **Слоты видео** : отображаются только на Gemini 3.5 Flash и Qwen 3.6 Plus/Flash
  * **Reasoning effort** : отображается на моделях reasoning и frontier-reasoning
  * **Search context size** : отображается на моделях Perplexity Sonar

Модели, работающие только с текстом, скрывают входы изображений и видео.

### OpenRouter LLM

Выберите модель из курируемого списка OpenRouter (Claude, GPT, Gemini и др.). Узел генерирует текстовый ответ с необязательной загрузкой медиа для моделей с поддержкой vision. ![Предпросмотр рабочего процесса OpenRouter LLM](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_openrouter_llm-1.webp)

## Запустить в Comfy Cloud

Открыть в Comfy Cloud

## Скачать рабочий процесс

Скачайте JSON или найдите “OpenRouter LLM” в библиотеке шаблонов

**Входные материалы** Загрузите этот файл в соответствующий узел `LoadImage`:

## contact_sheet_app_input_1.png

Узел `LoadImage` 2 · `contact_sheet_app_input_1.png`

![contact_sheet_app_input_1.png](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/input/contact_sheet_app_input_1.png)

В этом примере рабочий процесс анализирует референсное изображение и возвращает промпт текст в изображение для последующих узлов изображений. Вы можете пропустить **Load Image** , изменить промпты или полностью перестроить граф под свой сценарий.

Если вы используете шаблон как образец, типичный запуск выглядит так:

  1. В узле **Load Image** загрузите референсное изображение (пропустите для чата только с текстом)
  2. В узле **OpenRouter LLM** подключите изображение к `image_1` (дополнительные слоты появляются, когда модель их поддерживает)
  3. Задайте **prompt** , например попросите модель проанализировать изображение и вывести промпт генерации
  4. (Необязательно) Задайте **system_prompt** в расширенных параметрах для тона, формата или ограничений
  5. Выберите **model** ; настройте **reasoning_effort** или **search_context_size** , когда они отображаются
  6. Нажмите **Run** или `Ctrl(cmd) + Enter`
  7. Просмотрите ответ в **Preview Any**



### Дополнительные примечания

  * **seed** : установите `0`, чтобы не передавать значение; большинство моделей воспринимают его лишь как подсказку
  * Референсные изображения и видео загружаются автоматически при запуске рабочего процесса; вам нужно только подключить выходы изображений и видео ComfyUI к узлу
  * С ценами по каждой модели можно ознакомиться в разделе [OpenRouter на странице с ценами](https://docs.comfy.org/ru/tutorials/partner-nodes/pricing#openrouter)



Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/tutorials/partner-nodes/openrouter/llm.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/tutorials/partner-nodes/openrouter/llm)

[GPT-6 Astra](https://docs.comfy.org/ru/tutorials/partner-nodes/openai/gpt-6-astra)
