---
url: https://docs.comfy.org/ru/tutorials/video/kandinsky/kandinsky-5/
title: Kandinsky 5.0 \u0432 ComfyUI: \u0442\u0435\u043a\u0441\u0442 \u0432 \u0432\u0438\u0434\u0435\u043e \u0438 \u0438\u0437\u043e\u0431\u0440\u0430\u0436\u0435\u043d\u0438\u0435 \u0432 \u0432\u0438\u0434\u0435\u043e - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-03T08:49:43.642466+00:00
---

# Kandinsky 5.0 в ComfyUI: текст в видео и изображение в видео - ComfyUI

> Source: https://docs.comfy.org/ru/tutorials/video/kandinsky/kandinsky-5/

## На этой странице

Наверх

  * Обзор
  * Варианты модели
  * Рабочий процесс «текст в видео»
    * Kandinsky 5.0 Video Lite Text to Video
    * 2\. Скачать модели вручную
  * Рабочий процесс «изображение в видео»
    * Kandinsky 5.0 Video Lite Image to Video
    * 2\. Скачать модели вручную
  * Ресурсы



Kandinsky

# Kandinsky 5.0 в ComfyUI: текст в видео и изображение в видео

Копировать страницуКопировать страницу

Kandinsky 5.0 Video Lite в ComfyUI: текст в видео до 10 секунд, изображение в видео на 5 секунд, SFT с 2 млрд параметров, no-CFG и дистиллированные варианты.

Копировать страницуКопировать страницу

[Kandinsky 5.0](https://huggingface.co/kandinskylab/Kandinsky-5.0-I2V-Lite-5s) представляет собой семейство диффузионных моделей для генерации видео и изображений, разработанное [Kandinsky Lab](https://huggingface.co/kandinskylab). Kandinsky 5.0 T2V Lite — это лёгкая модель с 2 млрд параметров, которая входит в число лучших открытых моделей генерации видео и способна создавать видео длительностью до 10 секунд.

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

## Обзор

Kandinsky 5.0 использует pipeline латентной диффузии с Flow Matching и включает:

  * **Diffusion Transformer (DiT):** основная генеративная основа с кросс-вниманием к текстовым эмбеддингам
  * **Qwen2.5-VL и CLIP:** обеспечивают высококачественные текстовые эмбеддинги
  * **HunyuanVideo 3D VAE:** кодирует видео в латентное пространство и декодирует его обратно

Семейство моделей включает несколько вариантов, оптимизированных для разных сценариев использования:

  * **Модель SFT:** наивысшее качество генерации
  * **CFG-distilled:** вывод быстрее в 2×
  * **Diffusion-distilled:** вывод быстрее в 6× при минимальной потере качества (16 шагов)
  * **Модель Pretrain:** предназначена для дообучения

Все модели доступны в версиях для генерации видео длительностью 5 и 10 секунд.

## Варианты модели

Модель| Длительность видео| NFE| Задержка (H100)  
---|---|---|---  
Kandinsky 5.0 T2V Lite SFT| 5s / 10s| 100| 139s / 224s  
Kandinsky 5.0 T2V Lite no-CFG| 5s / 10s| 50| 77s / 124s  
Kandinsky 5.0 T2V Lite distill| 5s / 10s| 16| 35s / 61s  
Kandinsky 5.0 I2V Lite| 5s| 100| 673s  
  
## Рабочий процесс «текст в видео»

### Kandinsky 5.0 Video Lite Text to Video

Лёгкая модель на 2 млрд параметров, которая генерирует видео по промптам на английском и русском языках с высоким визуальным качеством. ![Предпросмотр рабочего процесса Kandinsky 5.0 Video Lite Text to Video](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/video_kandinsky5_t2v-1.webp)

## Запустить в Comfy Cloud

Открыть в Comfy Cloud

## Скачать рабочий процесс

Скачать JSON или найти «Kandinsky 5.0 Video Lite Text to Video» в Библиотеке шаблонов

### 2\. Скачать модели вручную

**Текстовые энкодеры**

## Text Encoder: qwen_2.5_vl_7b_fp8_scaled.safetensors

Текстовый энкодер Qwen2.5-VL 7B (FP8). Поместите в `ComfyUI/models/text_encoders/`

## Text Encoder: clip_l.safetensors

Текстовый энкодер CLIP-L. Поместите в `ComfyUI/models/text_encoders/`

**Диффузионная модель**

## Diffusion Model: kandinsky5lite_t2v_sft_5s.safetensors

Диффузионная модель Kandinsky 5.0 T2V Lite SFT (5s). Поместите в `ComfyUI/models/diffusion_models/`

**VAE**

## VAE: hunyuan_video_vae_bf16.safetensors

3D VAE HunyuanVideo. Поместите в `ComfyUI/models/vae/`
    
    
    ComfyUI/
    ├── 📂 models/
    │   ├── 📂 text_encoders/
    │   │      ├── qwen_2.5_vl_7b_fp8_scaled.safetensors
    │   │      └── clip_l.safetensors
    │   ├── 📂 diffusion_models/
    │   │      └── kandinsky5lite_t2v_sft_5s.safetensors
    │   └── 📂 vae/
    │          └── hunyuan_video_vae_bf16.safetensors
    

## Рабочий процесс «изображение в видео»

### Kandinsky 5.0 Video Lite Image to Video

Лёгкая модель на 2 млрд параметров, которая генерирует видео по промптам на английском и русском языках с высоким визуальным качеством. ![Превью рабочего процесса Kandinsky 5.0 Video Lite Image to Video](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/video_kandinsky5_i2v-1.webp)

## Запустить в Comfy Cloud

Открыть в Comfy Cloud

## Скачать рабочий процесс

Скачать JSON или найти «Kandinsky 5.0 Video Lite Image to Video» в библиотеке шаблонов

**Входные материалы** Загрузите этот файл в соответствующий узел `LoadImage`:

## crystal_flower.png

Узел `LoadImage` 11 · `crystal_flower.png`

![crystal_flower.png](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/input/crystal_flower.png)

### 2\. Скачать модели вручную

**Текстовые энкодеры**

## Текстовый энкодер: qwen_2.5_vl_7b_fp8_scaled.safetensors

Текстовый энкодер Qwen2.5-VL 7B (FP8). Поместите в `ComfyUI/models/text_encoders/`

## Текстовый энкодер: clip_l.safetensors

Текстовый энкодер CLIP-L. Поместите в `ComfyUI/models/text_encoders/`

**Диффузионная модель**

## Диффузионная модель: kandinsky5lite_i2v_5s.safetensors

Диффузионная модель Kandinsky 5.0 I2V Lite (5s). Поместите в `ComfyUI/models/diffusion_models/`

**VAE**

## VAE: hunyuan_video_vae_bf16.safetensors

3D VAE HunyuanVideo. Поместите в `ComfyUI/models/vae/`
    
    
    ComfyUI/
    ├── 📂 models/
    │   ├── 📂 text_encoders/
    │   │      ├── qwen_2.5_vl_7b_fp8_scaled.safetensors
    │   │      └── clip_l.safetensors
    │   ├── 📂 diffusion_models/
    │   │      └── kandinsky5lite_i2v_5s.safetensors
    │   └── 📂 vae/
    │          └── hunyuan_video_vae_bf16.safetensors
    

## Ресурсы

  * [Коллекция моделей Hugging Face](https://huggingface.co/collections/kandinskylab/kandinsky-50-video-lite)
  * [Репозиторий GitHub](https://github.com/ai-forever/Kandinsky-5)
  * [Интеграция с ComfyUI](https://github.com/ai-forever/Kandinsky-5/blob/main/comfyui/README.md)
  * [Страница проекта](https://kandinskylab.github.io/kandinsky-5/)



Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/tutorials/video/kandinsky/kandinsky-5.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/tutorials/video/kandinsky/kandinsky-5)

[Cosmos-Predict2](https://docs.comfy.org/ru/tutorials/video/cosmos/cosmos-predict2-video2world)[SCAIL-2](https://docs.comfy.org/ru/tutorials/video/zai/scail2)
