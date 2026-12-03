---
url: https://docs.comfy.org/ru/tutorials/audio/stable-audio/stable-audio-3/
title: \u041f\u0440\u0438\u043c\u0435\u0440 \u0440\u0430\u0431\u043e\u0447\u0435\u0433\u043e \u043f\u0440\u043e\u0446\u0435\u0441\u0441\u0430 Stable Audio 3 \u0432 ComfyUI - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-03T08:49:25.245851+00:00
---

# Пример рабочего процесса Stable Audio 3 в ComfyUI - ComfyUI

> Source: https://docs.comfy.org/ru/tutorials/audio/stable-audio/stable-audio-3/

## На этой странице

Наверх

  * Доступные рабочие процессы
    * Stable Audio 3.0 Medium
    * Stable Audio 3.0 Medium Base
  * Загрузка модели
    * Чекпойнты
    * Текстовые энкодеры



Stable Audio

# Пример рабочего процесса Stable Audio 3 в ComfyUI

Копировать страницуКопировать страницу

Stable Audio 3 от Stability AI в ComfyUI: генерация аудио по тексту, расширение промпта через Qwen и перегенерация промпта с учётом категории.

Копировать страницуКопировать страницу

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

**Stable Audio 3** ([GitHub](https://github.com/Stability-AI/stable-audio-3)) представляет собой последнюю open-source модель генерации аудио от Stability AI, обученную на полностью лицензированных музыкальных данных и лицензированную для коммерческого использования. Она использует специальный узел-подграф для создания высококачественного стереоаудио (включая музыку, звуковые эффекты и инструменты) по текстовым описаниям, а также опциональную перегенерацию промпта с учётом категории на базе Qwen. Stable Audio 3 выпускается в трёх вариантах:

  * **Small-SFX** : звуковые эффекты и короткие атмосферные звуки, до 2:00. Достаточно компактная, чтобы работать на CPU.
  * **Small-Music** : короткие музыкальные лупы, подходят для работы на устройстве, до 2:00.
  * **Medium** : более длинные треки с более выраженной структурой и музыкальностью, до ~6:20. Требует GPU.

**Связанные ссылки** :

  * [GitHub: Stability-AI/stable-audio-3](https://github.com/Stability-AI/stable-audio-3)
  * [Hugging Face (Comfy-Org/stable-audio-3)](https://huggingface.co/Comfy-Org/stable-audio-3)
  * [Блог: анонс](https://blog.comfy.org/p/stable-audio-3-day-0-support)



## Доступные рабочие процессы

### Stable Audio 3.0 Medium

Введите короткую текстовую идею, при необходимости длительность, seed и категорию. Генерируйте стереоаудио (музыку, SFX или инструменты) с помощью Stable Audio 3 с необязательным расширением текста на основе ИИ. ![Предпросмотр рабочего процесса Stable Audio 3 Medium](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/audio_stable_audio_3_medium-1.webp)

## Запустить в Comfy Cloud

Открыть в Comfy Cloud

## Скачать рабочий процесс

Скачайте JSON или найдите “Stable Audio 3.0 Medium” в библиотеке шаблонов

Рабочий процесс **Stable Audio 3 Medium** представляет собой полнофункциональный конвейер генерации аудио из текста. Вы задаёте короткую текстовую идею, при необходимости длительность, seed и категорию. Рабочий процесс расширяет ваш промпт с помощью Qwen, используя **шаблон перепромпта с учётом категории** , а затем генерирует стереоаудио через чекпойнт Stable Audio 3. **Как использовать** :

  1. **Текстовая идея** : введите короткое описание нужного звука, музыки или эффекта (например, «upbeat electronic dance track with heavy bass»)
  2. **Длительность** : задайте нужную длину клипа в секундах (значение по умолчанию может отличаться)
  3. **Seed** : управляйте воспроизводимостью, изменяя значение seed
  4. **Категория** : выберите пресет перепромпта: **Music** , **Instrument** , **SFX** или **One-shot**
  5. **Включить перепромпт** : включите `use_reprompt`, чтобы Qwen развернул вашу короткую идею в подробный промпт перед генерацией
  6. Нажмите **Run** (`Ctrl/Cmd + Enter`), чтобы запустить генерацию. Аудио будет сохранено в `ComfyUI/output/audio/`



### Stable Audio 3.0 Medium Base

Введите короткое текстовое описание звука, музыки или эффекта. Рабочий процесс расширяет ваш промпт с помощью Qwen и генерирует стереоклип из Stable Audio 3. ![Предпросмотр рабочего процесса Stable Audio 3 Medium Base](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/audio_stable_audio_3_medium_base-1.webp)

## Запустить в Comfy Cloud

Открыть в Comfy Cloud

## Скачать рабочий процесс

Скачайте JSON или найдите “Stable Audio 3.0 Medium Base” в библиотеке шаблонов

Упрощённая версия Stable Audio 3 без расширения перепромпта через Qwen. Она ожидает полный текстовый промпт и передаёт его модели напрямую. Используйте её, когда у вас уже есть подробный промпт и нужна более быстрая генерация. **Как использовать** :

  1. **Текстовый промпт** : введите подробное описание нужного аудио
  2. **Длительность** : задайте длину клипа в секундах
  3. **Seed** : управляйте воспроизводимостью
  4. Нажмите **Run** (`Ctrl/Cmd + Enter`), чтобы запустить генерацию



## Загрузка модели

При загрузке рабочего процесса ComfyUI предложит вам ссылки для скачивания отсутствующих моделей. Чтобы настроить всё вручную, скачайте файлы ниже и поместите их в правильные папки.

### Чекпойнты

## stable_audio_3_medium.safetensors

Для рабочего процесса Medium. Поместите в models/checkpoints/

## stable_audio_3_medium_base.safetensors

Для рабочего процесса Medium Base. Поместите в models/checkpoints/

Поместите чекпойнты в:
    
    
    📂 ComfyUI/
    ├── 📂 models/
    │   └── 📂 checkpoints/
    │       ├── stable_audio_3_medium.safetensors
    │       └── stable_audio_3_medium_base.safetensors
    

### Текстовые энкодеры

## t5gemma_b_b_ul2.safetensors

Обязательно для всех рабочих процессов Stable Audio 3. Поместите в models/text_encoders/

## qwen3.5_2b_bf16.safetensors

Обязательно для рабочего процесса Medium (Qwen reprompt). Поместите в models/text_encoders/

Поместите текстовые энкодеры в:
    
    
    📂 ComfyUI/
    ├── 📂 models/
    │   └── 📂 text_encoders/
    │       ├── t5gemma_b_b_ul2.safetensors
    │       └── qwen3.5_2b_bf16.safetensors
    

После размещения файлов нажмите **R** в ComfyUI, чтобы обновить узлы и загрузить последние модели.

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/tutorials/audio/stable-audio/stable-audio-3.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/tutorials/audio/stable-audio/stable-audio-3)

[Stable Audio 1.0](https://docs.comfy.org/ru/tutorials/audio/stable-audio/stable-audio-1)[ACE-Step 1.0](https://docs.comfy.org/ru/tutorials/audio/ace-step/ace-step-v1)
