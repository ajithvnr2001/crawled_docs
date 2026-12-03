---
url: https://docs.comfy.org/ru/tutorials/audio/stable-audio/stable-audio-1/
title: Stable Audio 1.0 \u0432 ComfyUI: \u0440\u0430\u0431\u043e\u0447\u0438\u0439 \u043f\u0440\u043e\u0446\u0435\u0441\u0441 \u043f\u0440\u0435\u043e\u0431\u0440\u0430\u0437\u043e\u0432\u0430\u043d\u0438\u044f \u0442\u0435\u043a\u0441\u0442\u0430 \u0432 \u0430\u0443\u0434\u0438\u043e - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-03T08:49:25.190544+00:00
---

# Stable Audio 1.0 в ComfyUI: рабочий процесс преобразования текста в аудио - ComfyUI

> Source: https://docs.comfy.org/ru/tutorials/audio/stable-audio/stable-audio-1/

## На этой странице

Наверх

  * Рабочий процесс
    * Stable Audio 1.0: Text to Audio
  * Загрузка модели
    * Чекпойнт
    * Текстовый энкодер



Stable Audio

# Stable Audio 1.0 в ComfyUI: рабочий процесс преобразования текста в аудио

Копировать страницуКопировать страницу

Генерируйте аудиоклипы из текстовых промптов в ComfyUI с Stable Audio 1.0 от Stability AI, загружаемым как чекпойнт вместе с кодировщиком t5-base.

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

**Stable Audio 1.0** — первая модель генерации аудио с открытым исходным кодом от Stability AI. Она принимает текстовый промпт и генерирует аудиофрагмент. В ComfyUI она работает как стандартный pipeline «текст в аудио»: CLIP кодирует промпт, сэмплер KSampler удаляет шум из латента, а VAE декодирует его в аудио. **Связанные ссылки** :

  * [Hugging Face (stabilityai/stable-audio-open-1.0)](https://huggingface.co/stabilityai/stable-audio-open-1.0)



## Рабочий процесс

### Stable Audio 1.0: Text to Audio

Генерируйте аудио по текстовым промптам с помощью Stable Audio. ![Превью рабочего процесса Stable Audio 1.0: текст в аудио](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/audio_stable_audio_example-1.webp)

## Запустить в Comfy Cloud

Открыть в Comfy Cloud

## Скачать рабочий процесс

Скачать JSON или найдите “Stable Audio 1.0: Text to Audio” в библиотеке шаблонов

Рабочий процесс использует **стандартные узлы ComfyUI** : пользовательские узлы не требуются. Он загружает чекпойнт Stable Audio 1.0, кодирует ваш промпт через текстовый энкодер CLIP (t5-base), удаляет шум из латента аудио с помощью KSampler и декодирует его в аудио через VAE модели. **Как использовать** :

  1. **Загрузите чекпойнт** : узел `CheckpointLoaderSimple` использует `stable-audio-open-1.0.safetensors`
  2. **Напишите промпт** : введите своё описание в узле `CLIPTextEncode` (например, «heaven church electronic dance music»)
  3. **Задайте длительность** : настройте значение length у узла `EmptyLatentAudio` (по умолчанию 47.6 секунды)
  4. Нажмите **Run** (`Ctrl/Cmd + Enter`), чтобы сгенерировать. Аудио будет сохранено в `ComfyUI/output/audio/`



## Загрузка модели

При загрузке рабочего процесса ComfyUI предложит вам ссылки для скачивания отсутствующих моделей. Чтобы настроить всё вручную, скачайте файлы ниже и поместите их в соответствующие папки.

### Чекпойнт

## stable-audio-open-1.0.safetensors

2.3GB. Поместите в models/checkpoints/

Поместите чекпойнт в:
    
    
    📂 ComfyUI/
    ├── 📂 models/
    │   └── 📂 checkpoints/
    │       └── stable-audio-open-1.0.safetensors
    

### Текстовый энкодер

## t5-base.safetensors

Текстовый энкодер для формирования условия по промпту. Поместите в models/text_encoders/

Поместите текстовый энкодер в:
    
    
    📂 ComfyUI/
    ├── 📂 models/
    │   └── 📂 text_encoders/
    │       └── t5-base.safetensors
    

После размещения файлов нажмите **R** в ComfyUI, чтобы обновить узлы и загрузить последние модели.

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/tutorials/audio/stable-audio/stable-audio-1.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/tutorials/audio/stable-audio/stable-audio-1)

[MiniMax Music 3](https://docs.comfy.org/ru/tutorials/audio/minimax/minimax-music-3)[Stable Audio 3](https://docs.comfy.org/ru/tutorials/audio/stable-audio/stable-audio-3)
