---
url: https://docs.comfy.org/ru/tutorials/video/minimax/minimax-h3-multiframe/
title: MiniMax H3 Multiframe: \u043f\u0440\u043e\u0434\u043e\u043b\u0436\u0435\u043d\u0438\u0435 \u0432\u0438\u0434\u0435\u043e \u0438 \u0441\u0446\u0435\u043d\u044b \u0438\u0437 \u043d\u0435\u0441\u043a\u043e\u043b\u044c\u043a\u0438\u0445 \u043f\u043b\u0430\u043d\u043e\u0432 - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-03T08:49:44.133310+00:00
---

# MiniMax H3 Multiframe: продолжение видео и сцены из нескольких планов - ComfyUI

> Source: https://docs.comfy.org/ru/tutorials/video/minimax/minimax-h3-multiframe/

## На этой странице

Наверх

  * Загрузки моделей
  * Хранение моделей
  * Советы по промптам
  * Руководство по написанию промптов



MiniMax H3

# MiniMax H3 Multiframe: продолжение видео и сцены из нескольких планов

Копировать страницуКопировать страницу

Создавайте продолжения видео и сцены из нескольких планов в ComfyUI с MiniMax H3, закрепляя опорные кадры на таймлайне узлами Add Guide.

Копировать страницуКопировать страницу

Создавайте продолжения видео и многосценовые ролики, привязывая референсные кадры к определённым точкам на временной шкале результата. Рабочий процесс объединяет узел Reference to Video с цепочкой узлов Add Guide: каждый Add Guide привязывает статичное изображение (и, при необходимости, аудио) к индексу кадра, поэтому видео проходит через эту точную композицию в нужный момент. ![Предпросмотр рабочего процесса MiniMax H3 Multiframe Reference](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/video_minimax_h3_multiframe_reference-1.webp)

## Запустить в Comfy Cloud

Открыть в Comfy Cloud

## Скачать рабочий процесс

Скачать JSON или найдите «MiniMax H3: Multiframe Reference» в Библиотеке шаблонов

## Референсный кадр 1: h3_frame_ref_1.png

Референс внешности и первый кадр сцены 1. Можно использовать собственные изображения.

## Референсный кадр 2: h3_frame_ref_2.png

Ключевой кадр, привязанный к 1.5 с (сцена 2). Можно использовать собственные изображения.

## Референсный кадр 3: h3_frame_ref_3.png

Ключевой кадр, привязанный к 3.0 с (сцена 3). Можно использовать собственные изображения.

## Референсный кадр 4: h3_frame_ref_4.png

Первый кадр, привязанный к 5.0 с (сцена 4). Можно использовать собственные изображения.

## Загрузки моделей

## Модель диффузии: minimax_h3_ref2va_pruned_int8_convrot

Поместите в `ComfyUI/models/diffusion_models/`

## Текстовый энкодер: qwen3vl_32b_minimax_h3_nvfp4_awq

Поместите в `ComfyUI/models/text_encoders/`

## VAE: minimax_h3_video_vae_int8_convrot

Поместите в `ComfyUI/models/vae/`

## VAE: minimax_h3_audio_vae_fp32

Поместите в `ComfyUI/models/vae/`

## LoRA: minimax_h3_ref2v_turbo_4step_v0.1_comfyui_bf16

Обеспечивает работу необязательного режима turbo с Lightning LoRA. Поместите в `ComfyUI/models/loras/`

## Хранение моделей
    
    
    ComfyUI/
    ├── 📂 models/
    │   ├── 📂 diffusion_models/
    │   │   └── minimax_h3_ref2va_pruned_int8_convrot.safetensors
    │   ├── 📂 text_encoders/
    │   │   └── qwen3vl_32b_minimax_h3_nvfp4_awq.safetensors
    │   ├── 📂 vae/
    │   │   ├── minimax_h3_video_vae_int8_convrot.safetensors
    │   │   └── minimax_h3_audio_vae_fp32.safetensors
    │   └── 📂 loras/
    │       └── minimax_h3_ref2v_turbo_4step_v0.1_comfyui_bf16.safetensors
    

## Советы по промптам

  1. **Ссылки по тегам** : `<Picture 1>` обозначает изображение, подключённое к первому слоту `ref_images`, `<Picture 2>` соответствует второму слоту и так далее. В этом рабочем процессе `<Picture 1>` одновременно фиксирует идентичность и служит первым кадром видео
  2. **Привязки на таймлайне и ссылки** : изображения, подключённые только к узлам Add Guide, закрепляют композицию на определённых кадрах, но не видны текстовому энкодеру. Подключите их также к дополнительным слотам `ref_images`, если промпт должен видеть их как `<Picture N>`
  3. **Индекс кадра** : каждый Add Guide принимает `frame_idx` в кадрах при 24fps; шаблон вычисляет его из секунд с помощью `round(seconds * 24)`. Отрицательные значения отсчитываются от конца видео. Индекс вместе с длиной направляющей должен оставаться в пределах сгенерированной длительности
  4. **Добавьте больше ключевых кадров** : скопируйте один блок направляющей (Load Image + Frame Index + Math Expression + Add Guide for MiniMax H3) и оставьте выходы `positive` соединёнными последовательно в Basic Guider
  5. **Режим Turbo (необязательно)** : включите флажок **Lightning LoRA** , чтобы использовать 4-шаговый turbo LoRA для значительно более быстрой генерации с немного более низким качеством аудио и движения



## Руководство по написанию промптов

Промпт из шаблона составлен по [руководству по промптам для режима full-reference](https://huggingface.co/MiniMaxAI/MiniMax-H3/blob/main/docs/VIDEO_PROMPT_WRITING_GUIDE_ref_en.md): в нём описан каждый субъект, каждый `<Picture N>` привязан к первому кадру или ключевому кадру определённого плана, а переходы между планами заданы явными метками времени. Используйте ту же структуру, когда пишете собственные промпты с несколькими планами. Руководство кратко изложено в разделе [руководство по промптам](https://docs.comfy.org/ru/tutorials/video/minimax/minimax-h3-prompt-guide).

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/tutorials/video/minimax/minimax-h3-multiframe.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/tutorials/video/minimax/minimax-h3-multiframe)

[Нативные рабочие процессы](https://docs.comfy.org/ru/tutorials/video/minimax/minimax-h3-native)[Fun ControlNet Union](https://docs.comfy.org/ru/tutorials/video/minimax/minimax-h3-fun-controlnet)
