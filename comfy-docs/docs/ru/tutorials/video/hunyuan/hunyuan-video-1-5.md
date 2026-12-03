---
url: https://docs.comfy.org/ru/tutorials/video/hunyuan/hunyuan-video-1-5/
title: HunyuanVideo 1.5 \u0432 ComfyUI: T2V \u0438 I2V \u043d\u0430 \u043f\u043e\u0442\u0440\u0435\u0431\u0438\u0442\u0435\u043b\u044c\u0441\u043a\u0438\u0445 GPU - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-03T08:49:43.511279+00:00
---

# HunyuanVideo 1.5 в ComfyUI: T2V и I2V на потребительских GPU - ComfyUI

> Source: https://docs.comfy.org/ru/tutorials/video/hunyuan/hunyuan-video-1-5/

## На этой странице

Наверх

  * Ключевые особенности модели
  * Общие модели для всех рабочих процессов
    * Структура каталогов
  * Рабочий процесс Hunyuan Video 1.5 для генерации видео из текста
    * Загрузки моделей
    * Хранение моделей
    * Шаги запуска рабочего процесса
  * Рабочий процесс Hunyuan Video 1.5 изображение в видео
    * Загрузки моделей
    * Хранение моделей
    * Как запустить рабочий процесс
  * Апскейлер сверхвысокого разрешения



Hunyuan

# HunyuanVideo 1.5 в ComfyUI: T2V и I2V на потребительских GPU

Копировать страницуКопировать страницу

Запустите HunyuanVideo 1.5 в ComfyUI на 24GB GPU: текст в видео и изображение в видео 720p с моделью 8.3B, а также апскейлер суперразрешения до 1080p.

Копировать страницуКопировать страницу

[HunyuanVideo 1.5](https://github.com/Tencent/HunyuanVideo) — это облегчённая модель с 8,3 млрд параметров, разработанная командой Hunyuan компании Tencent. Она обеспечивает генерацию видео флагманского качества на потребительских GPU (24 ГБ видеопамяти), радикально снижая порог входа без ущерба для качества.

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

## Ключевые особенности модели

  * **Компактная и мощная** : обеспечивает производительность уровня SOTA, сопоставимую с более крупными моделями, при этом работает на потребительском оборудовании.
  * **Универсальная генерация** : поддерживает высококачественную генерацию в режимах «текст в видео» и «изображение в видео» (5-10 с) с исключительной согласованностью.
  * **Точный контроль** : уверенно следует инструкциям по движению камеры, физике и эмоциональным выражениям.
  * **Кинематографическое качество** : нативный вывод в 720p (с возможностью апскейла до 1080p) и профессиональная эстетика.
  * **Широкие возможности** : поддерживает разные стили (реалистичный, аниме, 3D) и рендеринг текста в видео (на китайском и английском).



## Общие модели для всех рабочих процессов

Следующие модели используются как в рабочем процессе «текст в видео», так и в рабочем процессе «изображение в видео». Скачайте их и сохраните в указанные каталоги:

## Скачать Qwen2.5 VL 7B

qwen_2.5_vl_7b_fp8_scaled.safetensors: сохраните в `ComfyUI/models/text_encoders/`

## Скачать ByT5 Small

byt5_small_glyphxl_fp16.safetensors: сохраните в `ComfyUI/models/text_encoders/`

## Скачать HunyuanVideo 1.5 VAE

hunyuanvideo15_vae_fp16.safetensors: сохраните в `ComfyUI/models/vae/`

#### Структура каталогов
    
    
    ComfyUI/
    ├── 📂 models/
    │   ├── 📂 text_encoders/
    │   │   ├── qwen_2.5_vl_7b_fp8_scaled.safetensors
    │   │   └── byt5_small_glyphxl_fp16.safetensors
    │   └── 📂 vae/
    │       └── hunyuanvideo15_vae_fp16.safetensors
    

## Рабочий процесс Hunyuan Video 1.5 для генерации видео из текста

Функция HunyuanVideo 1.5 Text-to-Video создаёт видео длительностью 5-10 секунд по описанию на естественном языке с повышенным качеством и сниженными требованиями к VRAM. ![ComfyUI Workflow - Hunyuan Video 1.5 T2V](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/video_hunyuan_video_1.5_720p_t2v-1.webp)

## Запустить в Comfy Cloud

Открыть в Comfy Cloud

## Скачать рабочий процесс

Скачайте JSON или найдите «Hunyuan Video 1.5 T2V» в библиотеке шаблонов

### Загрузки моделей

## Скачать модель диффузии T2V

hunyuanvideo1.5_720p_t2v_fp16.safetensors: сохраните в `ComfyUI/models/diffusion_models/`

#### Хранение моделей
    
    
    ComfyUI/
    ├── 📂 models/
    │   ├── 📂 text_encoders/
    │   │   ├── qwen_2.5_vl_7b_fp8_scaled.safetensors       // Общая модель
    │   │   └── byt5_small_glyphxl_fp16.safetensors           // Общая модель
    │   ├── 📂 vae/
    │   │   └── hunyuanvideo15_vae_fp16.safetensors           // Общая модель
    │   └── 📂 diffusion_models/
    │       └── hunyuanvideo1.5_720p_t2v_fp16.safetensors     // Модель T2V
    

### Шаги запуска рабочего процесса

  1. Убедитесь, что узел `DualCLIPLoader` загрузил эти модели: 
     * clip_name1: `qwen_2.5_vl_7b_fp8_scaled.safetensors`
     * clip_name2: `byt5_small_glyphxl_fp16.safetensors`
  2. Убедитесь, что узел `Load Diffusion Model` загрузил `hunyuanvideo1.5_720p_t2v_fp16.safetensors`
  3. Убедитесь, что узел `Load VAE` загрузил `hunyuanvideo15_vae_fp16.safetensors`
  4. Нажмите кнопку `Queue` или используйте сочетание клавиш `Ctrl(Cmd) + Enter`, чтобы запустить рабочий процесс



Рабочий процесс включает узел upscale (суперразрешения). Когда он включён, для повышения разрешения результата до 1080p используется `hunyuanvideo1.5_1080p_sr_distilled_fp16.safetensors`.

## Рабочий процесс Hunyuan Video 1.5 изображение в видео

HunyuanVideo 1.5 изображение в видео превращает статичные изображения в плавные видеоролики высокого качества с улучшенной согласованностью и динамикой движения. ![Рабочий процесс ComfyUI - Hunyuan Video 1.5 I2V](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/video_hunyuan_video_1.5_720p_i2v-1.webp)

## Запустить в Comfy Cloud

Открыть в Comfy Cloud

## Скачать рабочий процесс

Скачайте JSON или найдите “Hunyuan Video 1.5 I2V” в библиотеке шаблонов

**Входные материалы**

## Входное изображение

Скачайте изображение по умолчанию или используйте собственное изображение в качестве начального кадра.

### Загрузки моделей

## Скачать CLIP Vision

sigclip_vision_patch14_384.safetensors: сохраните в `ComfyUI/models/clip_vision/`

## Скачать модель диффузии I2V

hunyuanvideo1.5_720p_i2v_fp16.safetensors: сохраните в `ComfyUI/models/diffusion_models/`

#### Хранение моделей
    
    
    ComfyUI/
    ├── 📂 models/
    │   ├── 📂 clip_vision/
    │   │   └── sigclip_vision_patch14_384.safetensors          // Кодировщик изображений I2V
    │   ├── 📂 text_encoders/
    │   │   ├── qwen_2.5_vl_7b_fp8_scaled.safetensors           // Общая модель
    │   │   └── byt5_small_glyphxl_fp16.safetensors             // Общая модель
    │   ├── 📂 vae/
    │   │   └── hunyuanvideo15_vae_fp16.safetensors             // Общая модель
    │   └── 📂 diffusion_models/
    │       └── hunyuanvideo1.5_720p_i2v_fp16.safetensors       // Модель I2V
    

### Как запустить рабочий процесс

  1. Убедитесь, что в узле `DualCLIPLoader` загружены эти модели: 
     * clip_name1: `qwen_2.5_vl_7b_fp8_scaled.safetensors`
     * clip_name2: `byt5_small_glyphxl_fp16.safetensors`
  2. Убедитесь, что в узле `CLIPVisionLoader` загружена модель `sigclip_vision_patch14_384.safetensors`
  3. Убедитесь, что в узле `Load Diffusion Model` загружена модель `hunyuanvideo1.5_720p_i2v_fp16.safetensors`
  4. Убедитесь, что в узле `Load VAE` загружена модель `hunyuanvideo15_vae_fp16.safetensors`
  5. Нажмите кнопку `Queue` или используйте сочетание клавиш `Ctrl(Cmd) + Enter`, чтобы запустить рабочий процесс



## Апскейлер сверхвысокого разрешения

Оба рабочих процесса включают узел сверхвысокого разрешения, который может апскейлить выходное видео с 720p до 1080p. Этот необязательный апскейлер использует дистиллированную модель для эффективного вывода в высоком разрешении.

## Скачать апскейлер 1080p

hunyuanvideo1.5_1080p_sr_distilled_fp16.safetensors — сохраните в `ComfyUI/models/diffusion_models/`

Все общие и специфичные для рабочего процесса модели вместе:
    
    
    ComfyUI/
    ├── 📂 models/
    │   ├── 📂 clip_vision/
    │   │   └── sigclip_vision_patch14_384.safetensors
    │   ├── 📂 text_encoders/
    │   │   ├── qwen_2.5_vl_7b_fp8_scaled.safetensors
    │   │   └── byt5_small_glyphxl_fp16.safetensors
    │   ├── 📂 vae/
    │   │   └── hunyuanvideo15_vae_fp16.safetensors
    │   └── 📂 diffusion_models/
    │       ├── hunyuanvideo1.5_720p_t2v_fp16.safetensors        // T2V model
    │       ├── hunyuanvideo1.5_720p_i2v_fp16.safetensors        // I2V model
    │       └── hunyuanvideo1.5_1080p_sr_distilled_fp16.safetensors  // Upscaler
    

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/tutorials/video/hunyuan/hunyuan-video-1-5.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/tutorials/video/hunyuan/hunyuan-video-1-5)

[Hunyuan Video](https://docs.comfy.org/ru/tutorials/video/hunyuan/hunyuan-video)[Cosmos-Predict2](https://docs.comfy.org/ru/tutorials/video/cosmos/cosmos-predict2-video2world)
