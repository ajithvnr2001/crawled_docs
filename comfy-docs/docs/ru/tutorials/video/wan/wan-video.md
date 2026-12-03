---
url: https://docs.comfy.org/ru/tutorials/video/wan/wan-video/
title: Wan2.1 \u0432 ComfyUI: \u0440\u0430\u0431\u043e\u0447\u0438\u0435 \u043f\u0440\u043e\u0446\u0435\u0441\u0441\u044b \u0442\u0435\u043a\u0441\u0442 \u0432 \u0432\u0438\u0434\u0435\u043e \u0438 \u0438\u0437\u043e\u0431\u0440\u0430\u0436\u0435\u043d\u0438\u0435 \u0432 \u0432\u0438\u0434\u0435\u043e - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-03T08:49:45.333194+00:00
---

# Wan2.1 в ComfyUI: рабочие процессы текст в видео и изображение в видео - ComfyUI

> Source: https://docs.comfy.org/ru/tutorials/video/wan/wan-video/

## На этой странице

Наверх

  * Примеры нативных рабочих процессов Wan2.1 в ComfyUI
  * Установка моделей
  * Рабочий процесс Wan2.1 текст в видео (1.3B)
    * Wan 2.1 текст в видео
    * Загрузки моделей
    * Шаги запуска
  * Рабочий процесс Wan2.1 «изображение в видео» (14B)
    * Версия 480P
    * Wan 2.1 «изображение в видео»
    * Загрузки моделей
    * Шаги запуска
    * Версия 720P
    * Загрузки моделей
    * Шаги запуска



Wan2.1

# Wan2.1 в ComfyUI: рабочие процессы текст в видео и изображение в видео

Копировать страницуКопировать страницу

Запустите модель текст в видео 1.3B и модель изображение в видео 14B: установка файлов моделей и нативные рабочие процессы ComfyUI для обеих.

Копировать страницуКопировать страницу

Wan2.1 Video представляет собой серию моделей генерации видео, открытую Alibaba в феврале 2025 года под [лицензией Apache 2.0](https://github.com/Wan-Video/Wan2.1?tab=Apache-2.0-1-ov-file). Доступны две версии:

  * 14B (14 млрд параметров)
  * 1.3B (1.3 млрд параметров) Серия охватывает несколько задач, включая текст в видео (T2V) и изображение в видео (I2V). Модель не только превосходит существующие открытые модели по качеству работы, но и, что важнее, её облегчённая версия требует для запуска всего 8 ГБ видеопамяти, что значительно снижает порог входа.



  * [Репозиторий кода Wan2.1](https://github.com/Wan-Video/Wan2.1)
  * [Репозиторий моделей Wan2.1](https://huggingface.co/Wan-AI)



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

## Примеры нативных рабочих процессов Wan2.1 в ComfyUI

Пожалуйста, перед запуском примеров обновите ComfyUI до последней версии, чтобы убедиться, что у вас есть нативная поддержка Wan Video.

## Установка моделей

Все модели, упомянутые в этом руководстве, можно найти [здесь](https://huggingface.co/Comfy-Org/Wan_2.1_ComfyUI_repackaged/tree/main/split_files). Ниже приведены основные модели, которые понадобятся для примеров из этого руководства: их можно скачать заранее. Выберите одну версию из **Text encoders** для скачивания:

## umt5_xxl_fp16.safetensors

Текстовый энкодер точности FP16. Поместите в `ComfyUI/models/text_encoders/`

## umt5_xxl_fp8_e4m3fn_scaled.safetensors

Текстовый энкодер с масштабированием FP8. Поместите в `ComfyUI/models/text_encoders/`

**VAE**

## wan_2.1_vae.safetensors

Модель VAE Wan2.1. Поместите в `ComfyUI/models/vae/`

**CLIP Vision**

## clip_vision_h.safetensors

Модель CLIP Vision для формирования условия по изображению. Поместите в `ComfyUI/models/clip_vision/`

Расположение файлов на диске:
    
    
    ComfyUI/
    ├── models/
    │   ├── diffusion_models/
    │   │   └── ... (download per workflow below)
    │   ├── text_encoders/
    │   │   └── umt5_xxl_fp8_e4m3fn_scaled.safetensors
    │   ├── vae/
    │   │   └── wan_2.1_vae.safetensors
    │   └── clip_vision/
    │       └── clip_vision_h.safetensors
    

Для diffusion-моделей в этом руководстве мы используем модели точности fp16, поскольку они, как мы обнаружили, работают лучше версий bf16. Если вам нужны другие версии точности, перейдите [сюда](https://huggingface.co/Comfy-Org/Wan_2.1_ComfyUI_repackaged/tree/main/split_files/diffusion_models), чтобы скачать их.

## Рабочий процесс Wan2.1 текст в видео (1.3B)

### Wan 2.1 текст в видео

Генерируйте видео из текстовых промптов с помощью Wan 2.1. ![Предпросмотр рабочего процесса Wan 2.1 текст в видео](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/text_to_video_wan-1.webp)

## Запустить в Comfy Cloud

Открыть в Comfy Cloud

## Скачать рабочий процесс

Скачайте JSON или найдите «Wan 2.1 Text to Video» в Библиотеке шаблонов

### Загрузки моделей

## wan2.1_t2v_1.3B_fp16.safetensors

Модель диффузии для Wan2.1 текст в видео. Поместите в `ComfyUI/models/diffusion_models/`

> Если вам нужны другие версии t2v с иной точностью, скачайте их [здесь](https://huggingface.co/Comfy-Org/Wan_2.1_ComfyUI_repackaged/tree/main/split_files/diffusion_models).

### Шаги запуска

![Шаги рабочего процесса ComfyUI Wan2.1](https://mintcdn.com/dripart/SIDaLac8vBogzwm7/images/tutorial/video/wan/wan2.1_t2v_1.3b_flow_diagram.jpg?fit=max&auto=format&n=SIDaLac8vBogzwm7&q=85&s=db6d32906ab2db132e6b92fdb0823419)

  1. Убедитесь, что в узле `Load Diffusion Model` загружена модель `wan2.1_t2v_1.3B_fp16.safetensors`
  2. Убедитесь, что в узле `Load CLIP` загружена модель `umt5_xxl_fp8_e4m3fn_scaled.safetensors`
  3. Убедитесь, что в узле `Load VAE` загружена модель `wan_2.1_vae.safetensors`
  4. (Необязательно) При необходимости можно изменить размеры видео в узле `EmptyHunyuanLatentVideo`
  5. (Необязательно) Если нужно изменить промпты (позитивный и негативный), сделайте это в узле `CLIP Text Encoder` под номером `5`
  6. Нажмите кнопку `Run` или используйте сочетание клавиш `Ctrl(cmd) + Enter`, чтобы выполнить генерацию видео



## Рабочий процесс Wan2.1 «изображение в видео» (14B)

**Поскольку Wan Video разделяет модели 480P и 720P** , в этом руководстве мы приведём примеры для обоих разрешений. Помимо использования разных моделей, у них есть небольшие различия в параметрах.

### Версия 480P

### Wan 2.1 «изображение в видео»

Генерируйте видео из изображений с помощью Wan 2.1. ![Предпросмотр рабочего процесса Wan 2.1 «изображение в видео»](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/image_to_video_wan-1.webp)

## Запустить в Comfy Cloud

Открыть в Comfy Cloud

## Скачать рабочий процесс

Скачайте JSON или найдите «Wan 2.1 Image to Video» в Библиотеке шаблонов

**Входные материалы** Загрузите этот файл в соответствующий узел `LoadImage`:

## image_to_video_wan_start_image.png

узел `LoadImage` 52 · `image_to_video_wan_start_image.png`

![image_to_video_wan_start_image.png](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/input/image_to_video_wan_start_image.png)

#### Загрузки моделей

## wan2.1_i2v_480p_14B_fp16.safetensors

Модель диффузии для Wan2.1 I2V 480P. Поместите в `ComfyUI/models/diffusion_models/`

#### Шаги запуска

![Шаги рабочего процесса ComfyUI Wan2.1](https://mintcdn.com/dripart/SIDaLac8vBogzwm7/images/tutorial/video/wan/wan2.1_i2v_14b_480p_flow_diagram.jpg?fit=max&auto=format&n=SIDaLac8vBogzwm7&q=85&s=91de28e61a2633cf39b3a52afc2a6459)

  1. Убедитесь, что в узле `Load Diffusion Model` загружена модель `wan2.1_i2v_480p_14B_fp16.safetensors`
  2. Убедитесь, что в узле `Load CLIP` загружена модель `umt5_xxl_fp8_e4m3fn_scaled.safetensors`
  3. Убедитесь, что в узле `Load VAE` загружена модель `wan_2.1_vae.safetensors`
  4. Убедитесь, что в узле `Load CLIP Vision` загружена модель `clip_vision_h.safetensors`
  5. Загрузите предложенное входное изображение в узле `Load Image`
  6. (Необязательно) Введите в узле `CLIP Text Encoder` описание видео, которое хотите сгенерировать
  7. (Необязательно) При необходимости можно изменить размеры видео в узле `WanImageToVideo`
  8. Нажмите кнопку `Run` или используйте сочетание клавиш `Ctrl(cmd) + Enter`, чтобы запустить генерацию видео



### Версия 720P

![Рабочий процесс Wan2.1 «изображение в видео» 14B 720P](https://raw.githubusercontent.com/Comfy-Org/example_workflows/refs/heads/main/wan2.1/wan2.1_i2v_14b_720P.webp)

## Запустить в Comfy Cloud

Открыть в Comfy Cloud

## Скачать рабочий процесс

Скачайте изображение рабочего процесса и перетащите его в ComfyUI, чтобы загрузить рабочий процесс

## Входное изображение

Скачайте входное изображение по умолчанию или используйте своё изображение.

#### Загрузки моделей

## wan2.1_i2v_720p_14B_fp16.safetensors

Модель диффузии для Wan2.1 I2V 720P. Поместите в `ComfyUI/models/diffusion_models/`

#### Шаги запуска

![Шаги рабочего процесса ComfyUI Wan2.1](https://mintcdn.com/dripart/SIDaLac8vBogzwm7/images/tutorial/video/wan/wan2.1_i2v_14b_720p_flow_diagram.jpg?fit=max&auto=format&n=SIDaLac8vBogzwm7&q=85&s=c99af487f3164515ac1ffaf94f0add71)

  1. Убедитесь, что в узле `Load Diffusion Model` загружена модель `wan2.1_i2v_720p_14B_fp16.safetensors`
  2. Убедитесь, что в узле `Load CLIP` загружена модель `umt5_xxl_fp8_e4m3fn_scaled.safetensors`
  3. Убедитесь, что в узле `Load VAE` загружена модель `wan_2.1_vae.safetensors`
  4. Убедитесь, что в узле `Load CLIP Vision` загружена модель `clip_vision_h.safetensors`
  5. Загрузите предложенное входное изображение в узле `Load Image`
  6. (Необязательно) Введите в узле `CLIP Text Encoder` описание видео, которое хотите сгенерировать
  7. (Необязательно) При необходимости можно изменить размеры видео в узле `WanImageToVideo`
  8. Нажмите кнопку `Run` или используйте сочетание клавиш `Ctrl(cmd) + Enter`, чтобы запустить генерацию видео



Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/tutorials/video/wan/wan-video.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/tutorials/video/wan/wan-video)

[Wan2.2 Fun Camera](https://docs.comfy.org/ru/tutorials/video/wan/wan2-2-fun-camera)[InfiniteTalk](https://docs.comfy.org/ru/tutorials/video/wan/wan-infinitetalk)
