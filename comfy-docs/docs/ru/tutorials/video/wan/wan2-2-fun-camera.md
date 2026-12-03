---
url: https://docs.comfy.org/ru/tutorials/video/wan/wan2-2-fun-camera/
title: Wan2.2 Fun Camera Control \u0432 ComfyUI: \u0432\u0438\u0434\u0435\u043e \u0441 \u0434\u0432\u0438\u0436\u0435\u043d\u0438\u0435\u043c \u043a\u0430\u043c\u0435\u0440\u044b - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-03T08:49:46.198012+00:00
---

# Wan2.2 Fun Camera Control в ComfyUI: видео с движением камеры - ComfyUI

> Source: https://docs.comfy.org/ru/tutorials/video/wan/wan2-2-fun-camera/

## На этой странице

Наверх

  * Пример рабочего процесса генерации видео с Wan2.2 Fun Camera Control
    * 1\. Скачать рабочий процесс и материалы
    * 2\. Ссылки на модели
    * 3\. Выполнить рабочий процесс по шагам



Wan Video

# Wan2.2 Fun Camera Control в ComfyUI: видео с движением камеры

Копировать страницуКопировать страницу

Генерируйте видео с заданными движениями камеры в ComfyUI с Wan2.2-Fun-Camera-Control: панорамы и зум, ускорение через 4-шаговый Lightning LoRA.

Копировать страницуКопировать страницу

**Wan2.2-Fun-Camera-Control** представляет собой модель нового поколения для генерации видео и управления камерой, разработанную Alibaba PAI. Благодаря инновационным кодам управления камерой (Camera Control Codes) и объединению глубокого обучения с мультимодальными условными входами она генерирует высококачественные видео, соответствующие заранее заданным условиям движения камеры. Модель распространяется под **лицензией Apache 2.0** , что допускает коммерческое использование. **Ключевые возможности** :

  * **Управление движением камеры** : поддерживает различные режимы движения камеры, включая **Pan Up** , **Pan Down** , **Pan Left** , **Pan Right** , **Zoom In** , **Zoom Out** и их комбинации.
  * **Генерация видео высокого качества** : на основе архитектуры Wan2.2 выдаёт видео кинематографического качества.

Ссылки на веса модели и репозиторий кода:

  * [🤗Wan2.2-Fun-A14B-Control-Camera](https://huggingface.co/alibaba-pai/Wan2.2-Fun-A14B-Control-Camera)
  * Репозиторий кода: [VideoX-Fun](https://github.com/aigc-apps/VideoX-Fun)



## Пример рабочего процесса генерации видео с Wan2.2 Fun Camera Control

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

Предлагаемый рабочий процесс включает две версии:

  1. Использование 4-шагового LoRA [Wan2.2-Lightning](https://huggingface.co/lightx2v/Wan2.2-Lightning) через lightx2v: это может снизить динамику видео, но ускоряет генерацию.
  2. Версия fp8_scaled без ускоряющего LoRA.

Ниже приведены результаты замеров на GPU RTX4090D 24GB при разрешении 640*640 и длине 81 кадр:

Тип модели| Разрешение| Использование VRAM| Время первой генерации| Время второй генерации  
---|---|---|---|---  
fp8_scaled| 640×640| 84%| ≈ 536 секунд| ≈ 513 секунд  
fp8_scaled + 4-step LoRA| 640×640| 89%| ≈ 108 секунд| ≈ 71 секунда  
  
4-шаговый LoRA улучшает первое впечатление пользователя, но может снижать динамику видео. По умолчанию включена версия с ускоряющим LoRA. Чтобы переключить рабочие процессы, выберите узлы и нажмите **Ctrl+B**.

### 1\. Скачать рабочий процесс и материалы

Скачайте видео или JSON-файл ниже и перетащите его в ComfyUI, чтобы загрузить соответствующий рабочий процесс. Рабочий процесс предложит скачать модели. ![Рабочий процесс Wan2.2 Fun Camera Control](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/video_wan2_2_14B_fun_camera-1.webp)

## Запустить в Comfy Cloud

Открыть в Comfy Cloud

## Скачать рабочий процесс

Скачайте JSON или найдите «Wan2.2 Fun Camera» в библиотеке шаблонов

Скачайте изображение ниже, оно будет использоваться как вход. **Входные материалы**

## video_wan2_2_14B_fun_camera_start_image.jpg

Начальный кадр для генерации видео. Скачайте и используйте это изображение или замените его своим.

### 2\. Ссылки на модели

Следующие модели можно найти в [Wan_2.2_ComfyUI_Repackaged](https://huggingface.co/Comfy-Org/Wan_2.2_ComfyUI_Repackaged): **Модели диффузии**

## wan2.2_fun_camera_high_noise_14B_fp8_scaled.safetensors

Модель диффузии с высоким шумом для Wan2.2 Fun Camera

## wan2.2_fun_camera_low_noise_14B_fp8_scaled.safetensors

Модель диффузии с низким шумом для Wan2.2 Fun Camera

**Wan2.2-Lightning LoRA (необязательно, для ускорения)**

## wan2.2_i2v_lightx2v_4steps_lora_v1_high_noise.safetensors

4-шаговый ускоряющий LoRA для модели с высоким шумом

## wan2.2_i2v_lightx2v_4steps_lora_v1_low_noise.safetensors

4-шаговый ускоряющий LoRA для модели с низким шумом

**VAE**

## wan_2.1_vae.safetensors

VAE Wan2.1 для кодирования и декодирования

**Текстовый энкодер**

## umt5_xxl_fp8_e4m3fn_scaled.safetensors

Текстовый энкодер FP8 scaled

Куда сохранять файлы
    
    
    ComfyUI/
    ├───📂 models/
    │   ├───📂 diffusion_models/
    │   │   ├─── wan2.2_fun_camera_low_noise_14B_fp8_scaled.safetensors
    │   │   └─── wan2.2_fun_camera_high_noise_14B_fp8_scaled.safetensors
    │   ├───📂 loras/
    │   │   ├─── wan2.2_i2v_lightx2v_4steps_lora_v1_high_noise.safetensors
    │   │   └─── wan2.2_i2v_lightx2v_4steps_lora_v1_low_noise.safetensors
    │   ├───📂 text_encoders/
    │   │   └─── umt5_xxl_fp8_e4m3fn_scaled.safetensors
    │   └───📂 vae/
    │       └── wan_2.1_vae.safetensors
    

### 3\. Выполнить рабочий процесс по шагам

![Этапы рабочего процесса Wan2.2 Fun Camera Control](https://mintcdn.com/dripart/SIDaLac8vBogzwm7/images/tutorial/video/wan/wan_2.2_14b_fun_camera.jpg?fit=max&auto=format&n=SIDaLac8vBogzwm7&q=85&s=8fd9faf8734e1f53f4838d25bb7eb822)

В этом рабочем процессе используется LoRA. Убедитесь, что модель диффузии и LoRA соответствуют друг другу: модели с высоким и низким шумом и LoRA должны быть подобраны попарно.

  1. Загрузка модели с **высоким шумом** и **LoRA**


  * Убедитесь, что узел `Load Diffusion Model` загружает `wan2.2_fun_camera_high_noise_14B_fp8_scaled.safetensors`
  * Убедитесь, что узел `LoraLoaderModelOnly` загружает `wan2.2_i2v_lightx2v_4steps_lora_v1_high_noise.safetensors`


  2. Загрузка модели с **низким шумом** и **LoRA**


  * Убедитесь, что узел `Load Diffusion Model` загружает `wan2.2_fun_camera_low_noise_14B_fp8_scaled.safetensors`
  * Убедитесь, что узел `LoraLoaderModelOnly` загружает `wan2.2_i2v_lightx2v_4steps_lora_v1_low_noise.safetensors`


  3. Убедитесь, что узел `Load CLIP` загружает `umt5_xxl_fp8_e4m3fn_scaled.safetensors`
  4. Убедитесь, что узел `Load VAE` загружает `wan_2.1_vae.safetensors`
  5. Загрузите начальный кадр в узле `Load Image`
  6. Измените промпт (можно на китайском или английском)
  7. Задайте параметры управления камерой в узле `WanCameraEmbedding`: 
     * **Camera Motion** : выберите тип движения камеры (Zoom In, Zoom Out, Pan Up, Pan Down, Pan Left, Pan Right, Static и т. д.)
     * **Width/Height** : задайте разрешение видео
     * **Length** : задайте количество кадров видео (по умолчанию 81 кадр)
     * **Speed** : задайте скорость видео (по умолчанию 1.0)
  8. Нажмите кнопку `Run` или используйте сочетание клавиш `Ctrl(cmd) + Enter`, чтобы выполнить генерацию видео



Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/tutorials/video/wan/wan2-2-fun-camera.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/tutorials/video/wan/wan2-2-fun-camera)

[Wan2.2 Fun Control](https://docs.comfy.org/ru/tutorials/video/wan/wan2-2-fun-control)[Wan2.1](https://docs.comfy.org/ru/tutorials/video/wan/wan-video)
