---
url: https://docs.comfy.org/ru/tutorials/video/hunyuan/hunyuan-video/
title: \u041f\u0440\u0438\u043c\u0435\u0440\u044b Hunyuan Video \u0432 ComfyUI - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-03T08:49:43.582797+00:00
---

# Примеры Hunyuan Video в ComfyUI - ComfyUI

> Source: https://docs.comfy.org/ru/tutorials/video/hunyuan/hunyuan-video/

## На этой странице

Наверх

  * Общие модели для всех рабочих процессов
  * Рабочий процесс Hunyuan текст в видео
    * 1\. Рабочий процесс
    * 2\. Ручная установка моделей
    * 3\. Как запустить рабочий процесс
  * Рабочий процесс Hunyuan Image-to-Video
    * Общая модель для версий v1 и v2
    * Рабочий процесс «изображение в видео» V1 “concat”
    * 1\. Рабочий процесс и ресурсы
    * 2\. Ручная установка связанных моделей
    * 3\. Шаги запуска рабочего процесса
    * Рабочий процесс v2 «replace» для генерации видео из изображения
    * 1\. Рабочий процесс и ресурсы
    * 2\. Установить связанные модели вручную
    * 3\. Запустить рабочий процесс
  * Попробуйте сами



Hunyuan

# Примеры Hunyuan Video в ComfyUI

Копировать страницуКопировать страницу

В этом руководстве показано, как использовать рабочие процессы Hunyuan «текст в видео» и «изображение в видео» в ComfyUI

Копировать страницуКопировать страницу

Серия Hunyuan Video разрабатывается и публикуется с открытым исходным кодом компанией [Tencent](https://huggingface.co/tencent). Она использует гибридную архитектуру с масштабом параметров 13B, которая поддерживает генерацию в режимах «текст в видео» и «изображение в видео». Технические особенности:

  * **Основная архитектура:** Использует архитектуру DiT (Diffusion Transformer), аналогичную Sora, которая эффективно объединяет текстовую информацию, изображения и данные о движении, чтобы повысить согласованность, качество и выравнивание между сгенерированными кадрами видео. Единый механизм полного внимания обеспечивает переходы камеры между несколькими ракурсами и при этом сохраняет согласованность объекта.
  * **3D VAE:** Пользовательский 3D VAE сжимает видео в компактное латентное пространство, что делает генерацию «изображение в видео» более эффективной.
  * **Превосходное выравнивание изображения, видео и текста:** Текстовые энкодеры MLLM отлично справляются как с генерацией изображений, так и с генерацией видео, лучше следуют текстовым инструкциям, улавливают детали и выполняют сложные рассуждения.

Узнать больше можно в официальных репозиториях: [Hunyuan Video](https://github.com/Tencent/HunyuanVideo) и [Hunyuan Video-I2V](https://github.com/Tencent/HunyuanVideo-I2V). Это руководство поможет вам настроить в ComfyUI оба рабочих процесса: **текст в видео** и **изображение в видео**.

Изображения рабочих процессов в этом руководстве содержат метаданные с информацией о скачивании моделей.Просто перетащите их в ComfyUI или используйте меню `Workflows` -> `Open (ctrl+o)`, чтобы загрузить соответствующий рабочий процесс. После этого появится запрос на скачивание необходимых моделей.Если автоматическое скачивание не удастся или вы не используете настольную версию, в этом руководстве также приведены прямые ссылки на модели. Все модели доступны для скачивания [здесь](https://huggingface.co/Comfy-Org/HunyuanVideo_repackaged/tree/main/split_files).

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

## Общие модели для всех рабочих процессов

Эти модели используются как в рабочих процессах «текст в видео», так и в рабочих процессах «изображение в видео». Скачайте их и сохраните в указанные каталоги:

## Текстовый энкодер: clip_l.safetensors

Сохранить в ComfyUI/models/text_encoders

## Текстовый энкодер: llava_llama3_fp8_scaled.safetensors

Сохранить в ComfyUI/models/text_encoders

## VAE: hunyuan_video_vae_bf16.safetensors

Сохранить в ComfyUI/models/vae

Расположение файлов:
    
    
    ComfyUI/
    ├── models/
    │   ├── text_encoders/
    │   │   ├── clip_l.safetensors
    │   │   └── llava_llama3_fp8_scaled.safetensors
    │   └── vae/
    │       └── hunyuan_video_vae_bf16.safetensors
    

## Рабочий процесс Hunyuan текст в видео

Hunyuan Text-to-Video был открыт в декабре 2024 года и поддерживает генерацию коротких 5-секундных видео по описанию на естественном языке на китайском и английском.

### 1\. Рабочий процесс

Скачайте изображение рабочего процесса ниже и перетащите его в ComfyUI, чтобы загрузить рабочий процесс: ![Рабочий процесс ComfyUI - Hunyuan текст в видео](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/hunyuan_video_text_to_video-1.webp)

## Запустить в Comfy Cloud

Открыть в Comfy Cloud

## Скачать рабочий процесс

Скачайте JSON или найдите «Hunyuan Video» в библиотеке шаблонов

### 2\. Ручная установка моделей

## Модель диффузии: hunyuan_video_t2v_720p_bf16.safetensors

Сохраните в ComfyUI/models/diffusion_models

Убедитесь, что все эти файлы моделей находятся в правильных местах:
    
    
    ComfyUI/
    ├── models/
    │   ├── text_encoders/
    │   │   ├── clip_l.safetensors                       // Общая модель
    │   │   └── llava_llama3_fp8_scaled.safetensors      // Общая модель
    │   ├── vae/
    │   │   └── hunyuan_video_vae_bf16.safetensors       // Общая модель
    │   └── diffusion_models/
    │       └── hunyuan_video_t2v_720p_bf16.safetensors  // Модель T2V
    

### 3\. Как запустить рабочий процесс

![Рабочий процесс ComfyUI Hunyuan Video T2V](https://mintcdn.com/dripart/OVkvfOwYrH10fL3Y/images/tutorial/advanced/hunyuanvideo/flow_diagram_t2v.jpg?fit=max&auto=format&n=OVkvfOwYrH10fL3Y&q=85&s=8cf9db23e82c1c31702966878d7d6326)

  1. Убедитесь, что узел `DualCLIPLoader` загрузил эти модели: 
     * clip_name1: clip_l.safetensors
     * clip_name2: llava_llama3_fp8_scaled.safetensors
  2. Убедитесь, что узел `Load Diffusion Model` загрузил `hunyuan_video_t2v_720p_bf16.safetensors`
  3. Убедитесь, что узел `Load VAE` загрузил `hunyuan_video_vae_bf16.safetensors`
  4. Нажмите кнопку `Queue` или используйте сочетание клавиш `Ctrl(cmd) + Enter`, чтобы запустить рабочий процесс



Если параметр `length` в узле `EmptyHunyuanLatentVideo` установлен в 1, модель может сгенерировать статичное изображение.

## Рабочий процесс Hunyuan Image-to-Video

Модель Hunyuan Image-to-Video была открыта 6 марта 2025 года на основе фреймворка HunyuanVideo. Она превращает статичные изображения в плавные видеоролики высокого качества, а также предоставляет код обучения LoRA для настройки особых видеоэффектов, таких как рост волос, трансформация объектов и других. На данный момент у модели Hunyuan Image-to-Video есть две версии:

  * v1 «concat»: лучшая плавность движения, но меньшее соответствие изображению-подсказке
  * v2 «replace»: обновлена на следующий день после v1, лучше следует изображению, но выглядит менее динамичной по сравнению с v1



v1 «concat»

![HunyuanVideo v1](https://comfyanonymous.github.io/ComfyUI_examples/hunyuan_video/hunyuan_video_image_to_video.webp)

v2 «replace»

![HunyuanVideo v2](https://comfyanonymous.github.io/ComfyUI_examples/hunyuan_video/hunyuan_video_image_to_video_v2.webp)

### Общая модель для версий v1 и v2

## CLIP Vision: llava_llama3_vision.safetensors

Сохраните в ComfyUI/models/clip_vision

### Рабочий процесс «изображение в видео» V1 “concat”

#### 1\. Рабочий процесс и ресурсы

Скачайте изображение рабочего процесса ниже и перетащите его в ComfyUI, чтобы загрузить рабочий процесс: ![Рабочий процесс ComfyUI: Hunyuan Image-to-Video v1](https://raw.githubusercontent.com/Comfy-Org/example_workflows/main/hunyuan-video/i2v/v1_robot.webp)

## Скачать рабочий процесс

Скачайте изображение рабочего процесса и перетащите его в ComfyUI

Скачайте изображение ниже и используйте его как начальный кадр для генерации «изображение в видео»:

## Начальный кадр: robot-ballet.png

Сохраните и используйте как входное изображение для генерации I2V

#### 2\. Ручная установка связанных моделей

## Модель диффузии: hunyuan_video_image_to_video_720p_bf16.safetensors

Сохраните в ComfyUI/models/diffusion_models

Убедитесь, что все эти файлы моделей находятся в правильных папках:
    
    
    ComfyUI/
    ├── models/
    │   ├── clip_vision/
    │   │   └── llava_llama3_vision.safetensors                     // общая модель для I2V
    │   ├── text_encoders/
    │   │   ├── clip_l.safetensors                                  // общая модель
    │   │   └── llava_llama3_fp8_scaled.safetensors                 // общая модель
    │   ├── vae/
    │   │   └── hunyuan_video_vae_bf16.safetensors                  // общая модель
    │   └── diffusion_models/
    │       └── hunyuan_video_image_to_video_720p_bf16.safetensors  // модель версии I2V v1 "concat"
    

#### 3\. Шаги запуска рабочего процесса

![Рабочий процесс ComfyUI Hunyuan Video I2V v1](https://mintcdn.com/dripart/OVkvfOwYrH10fL3Y/images/tutorial/advanced/hunyuanvideo/flow_diagram_i2v_v1.jpg?fit=max&auto=format&n=OVkvfOwYrH10fL3Y&q=85&s=66d1fd271cc2a45a4fbcd92850074912)

  1. Убедитесь, что в `DualCLIPLoader` загружены следующие модели: 
     * clip_name1: clip_l.safetensors
     * clip_name2: llava_llama3_fp8_scaled.safetensors
  2. Убедитесь, что `Load CLIP Vision` загрузил `llava_llama3_vision.safetensors`
  3. Убедитесь, что `Load Image Model` загрузил `hunyuan_video_image_to_video_720p_bf16.safetensors`
  4. Убедитесь, что `Load VAE` загрузил `vae_name: hunyuan_video_vae_bf16.safetensors`
  5. Убедитесь, что `Load Diffusion Model` загрузил `hunyuan_video_image_to_video_720p_bf16.safetensors`
  6. Нажмите кнопку `Queue` или используйте сочетание клавиш `Ctrl(cmd) + Enter`, чтобы запустить рабочий процесс



### Рабочий процесс v2 «replace» для генерации видео из изображения

Рабочий процесс v2 по сути такой же, как рабочий процесс v1. Вам нужно только скачать модель **replace** и использовать её в узле `Load Diffusion Model`.

#### 1\. Рабочий процесс и ресурсы

Скачайте изображение рабочего процесса ниже и перетащите его в ComfyUI, чтобы загрузить рабочий процесс: ![Рабочий процесс ComfyUI - Hunyuan Image-to-Video v2](https://raw.githubusercontent.com/Comfy-Org/example_workflows/main/hunyuan-video/i2v/v2_fennec_gril.webp)

## Скачать рабочий процесс

Скачайте изображение рабочего процесса и перетащите его в ComfyUI

Скачайте изображение ниже и используйте его как начальный кадр для генерации видео из изображения:

## Начальный кадр: flux_dev_example.png

Сохраните и используйте как входное изображение для генерации I2V

#### 2\. Установить связанные модели вручную

## Модель диффузии: hunyuan_video_v2_replace_image_to_video_720p_bf16.safetensors

Сохраните в ComfyUI/models/diffusion_models

Убедитесь, что все эти файлы моделей находятся в правильных местах:
    
    
    ComfyUI/
    ├── models/
    │   ├── clip_vision/
    │   │   └── llava_llama3_vision.safetensors                                // общая модель I2V
    │   ├── text_encoders/
    │   │   ├── clip_l.safetensors                                             // общая модель
    │   │   └── llava_llama3_fp8_scaled.safetensors                            // общая модель
    │   ├── vae/
    │   │   └── hunyuan_video_vae_bf16.safetensors                             // общая модель
    │   └── diffusion_models/
    │       └── hunyuan_video_v2_replace_image_to_video_720p_bf16.safetensors  // модель версии V2 «replace»
    

#### 3\. Запустить рабочий процесс

![Рабочий процесс ComfyUI Hunyuan Video I2V v2](https://mintcdn.com/dripart/OVkvfOwYrH10fL3Y/images/tutorial/advanced/hunyuanvideo/flow_diagram_i2v_v2.jpg?fit=max&auto=format&n=OVkvfOwYrH10fL3Y&q=85&s=f26ddd8edc837fbf9d2bb4f6459a82ee)

  1. Убедитесь, что в узле `DualCLIPLoader` загружены эти модели: 
     * clip_name1: clip_l.safetensors
     * clip_name2: llava_llama3_fp8_scaled.safetensors
  2. Убедитесь, что в узле `Load CLIP Vision` загружена модель `llava_llama3_vision.safetensors`
  3. Убедитесь, что в узле `Load Image Model` загружена модель `hunyuan_video_image_to_video_720p_bf16.safetensors`
  4. Убедитесь, что в узле `Load VAE` загружена модель `hunyuan_video_vae_bf16.safetensors`
  5. Убедитесь, что в узле `Load Diffusion Model` загружена модель `hunyuan_video_v2_replace_image_to_video_720p_bf16.safetensors`
  6. Нажмите кнопку `Queue` или используйте сочетание клавиш `Ctrl(cmd) + Enter`, чтобы запустить рабочий процесс



## Попробуйте сами

Вот несколько изображений и промптов, которые мы подготовили. Используйте их как есть или измените, чтобы создать собственное видео. ![example](https://mintcdn.com/dripart/OVkvfOwYrH10fL3Y/images/tutorial/advanced/hunyuanvideo/humanoid_android_dressed_in_a_flowing.png?fit=max&auto=format&n=OVkvfOwYrH10fL3Y&q=85&s=16d6b0ea15e14c74e8d2e5bfacfe4bf8)
    
    
    Futuristic robot dancing ballet, dynamic motion, fast motion, fast shot, moving scene
    

* * *

![example](https://mintcdn.com/dripart/OVkvfOwYrH10fL3Y/images/tutorial/advanced/hunyuanvideo/samurai.png?fit=max&auto=format&n=OVkvfOwYrH10fL3Y&q=85&s=f8a76a691a7a9ebda088941350538375)
    
    
    Samurai waving sword and hitting the camera. camera angle movement, zoom in, fast scene, super fast, dynamic
    

* * *

![example](https://mintcdn.com/dripart/NmGUk_QSXQXRVtZP/images/tutorial/advanced/hunyuanvideo/a_flying_car.png?fit=max&auto=format&n=NmGUk_QSXQXRVtZP&q=85&s=aa2ce4f30c4d367170a8a696e62a7c7e)
    
    
    flying car fastly moving and flying through the city
    

* * *

![example](https://mintcdn.com/dripart/NmGUk_QSXQXRVtZP/images/tutorial/advanced/hunyuanvideo/cyber_car_race.png?fit=max&auto=format&n=NmGUk_QSXQXRVtZP&q=85&s=875b086bd33ac131bda4fe6c718b9bc7)
    
    
    cyberpunk car race in night city, dynamic, super fast, fast shot
    

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/tutorials/video/hunyuan/hunyuan-video.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/tutorials/video/hunyuan/hunyuan-video)

[Bernini-R](https://docs.comfy.org/ru/tutorials/video/bytedance/bernini-r)[HunyuanVideo 1.5](https://docs.comfy.org/ru/tutorials/video/hunyuan/hunyuan-video-1-5)
