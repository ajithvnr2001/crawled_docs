---
url: https://docs.comfy.org/ru/tutorials/video/wan/wan2-2-fun-control/
title: Wan2.2 Fun Control \u0432 ComfyUI: \u0433\u0435\u043d\u0435\u0440\u0430\u0446\u0438\u044f \u0432\u0438\u0434\u0435\u043e \u043f\u043e \u0443\u043f\u0440\u0430\u0432\u043b\u044f\u044e\u0449\u0435\u043c\u0443 \u0432\u0438\u0434\u0435\u043e - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-03T08:49:45.603797+00:00
---

# Wan2.2 Fun Control в ComfyUI: генерация видео по управляющему видео - ComfyUI

> Source: https://docs.comfy.org/ru/tutorials/video/wan/wan2-2-fun-control/

## На этой странице

Наверх

  * Запись прямой трансляции ComfyOrg Wan2.2 Fun InP & Control на YouTube
  * Пример рабочего процесса генерации видео Wan2.2 Fun Control
    * 1\. Загрузка рабочего процесса и материалов
    * 2\. Модели
    * 3\. Руководство по рабочему процессу
    * Дополнительные примечания



Wan Video

# Wan2.2 Fun Control в ComfyUI: генерация видео по управляющему видео

Копировать страницуКопировать страницу

Запустите рабочий процесс Wan2.2 Fun Control 14B в ComfyUI для генерации видео по управляющему видео с моделями высокого и низкого шума и 4-step LoRA.

Копировать страницуКопировать страницу

**Wan2.2-Fun-Control** представляет собой модель генерации и управления видео нового поколения от команды Alibaba PAI. Благодаря инновационному механизму Control Codes в сочетании с глубоким обучением и мультимодальными условными входами она генерирует высококачественное видео, соответствующее заданным условиям управления. Модель распространяется по **лицензии Apache 2.0** и поддерживает коммерческое использование. **Ключевые возможности** :

  * **Мультимодальное управление** : поддерживает несколько условий управления, включая **Canny (контурный рисунок)** , **Depth** , **OpenPose (поза человека)** , **MLSD (геометрические рёбра)** и **управление траекторией**
  * **Генерация видео высокого качества** : на основе архитектуры Wan2.2 выдаёт видео кинематографического качества
  * **Поддержка нескольких языков** : поддерживает промпты на нескольких языках, включая китайский и английский

Ниже приведены соответствующие веса моделей и репозитории с кодом:

  * [🤗Wan2.2-Fun-A14B-Control](https://huggingface.co/alibaba-pai/Wan2.2-Fun-A14B-Control)
  * Репозиторий с кодом: [VideoX-Fun](https://github.com/aigc-apps/VideoX-Fun)



## Запись прямой трансляции ComfyOrg Wan2.2 Fun InP & Control на YouTube

## Пример рабочего процесса генерации видео Wan2.2 Fun Control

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

Рабочий процесс доступен в двух версиях:

  1. Версия с 4-шаговой LoRA [Wan2.2-Lightning](https://huggingface.co/lightx2v/Wan2.2-Lightning) от lightx2v: может немного снизить динамику видео, но работает быстрее
  2. Версия fp8_scaled без ускоряющей LoRA

Ниже приведены результаты тестирования на GPU RTX4090D с 24 ГБ видеопамяти при разрешении 640×640 и 81 кадре

Тип модели| Использование видеопамяти| Время первой генерации| Время второй генерации  
---|---|---|---  
fp8_scaled| 83%| ≈ 524 с| ≈ 520 с  
fp8_scaled + 4-step LoRA| 89%| ≈ 138 с| ≈ 79 с  
  
Поскольку 4-шаговая LoRA удобнее для тех, кто впервые работает с этим рабочим процессом, но может немного снизить динамику видео, ускоренная версия с LoRA включена по умолчанию. Чтобы включить другой рабочий процесс, выделите его и нажмите **Ctrl+B**.

### 1\. Загрузка рабочего процесса и материалов

Обновите ComfyUI до последней версии, затем скачайте файл рабочего процесса и перетащите его в ComfyUI или найдите «Wan2.2 Fun Control» в библиотеке шаблонов: `Workflow` → `Browse Templates` → `Video`. ![Рабочий процесс Wan2.2 Fun Control](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/video_wan2_2_14B_fun_control-1.webp)

## Запустить в Comfy Cloud

Открыть в Comfy Cloud

## Скачать рабочий процесс

Скачайте JSON или найдите «Wan2.2 Fun Control» в библиотеке шаблонов

Скачайте следующие изображение и видео как входные материалы. **Входные материалы**

## video_wan2_2_14B_fun_control_start_image.jpg

Стартовый кадр для генерации видео. Скачайте и используйте это изображение или замените его своим.

## video_wan2_2_14B_fun_control_start_image_control_video.mp4

Предобработанное видео управления позой. Скачайте и используйте это видео или замените его своим.

> Здесь используется предобработанное видео.

### 2\. Модели

Все модели из этого руководства доступны [здесь](https://huggingface.co/Comfy-Org/Wan_2.2_ComfyUI_Repackaged/tree/main/split_files). **Модели диффузии**

## Wan2.2 Fun Control High Noise 14B FP8

wan2.2_fun_control_high_noise_14B_fp8_scaled.safetensors: модель диффузии с высоким уровнем шума

## Wan2.2 Fun Control Low Noise 14B FP8

wan2.2_fun_control_low_noise_14B_fp8_scaled.safetensors: модель диффузии с низким уровнем шума

**LoRA Wan2.2-Lightning (необязательно, для ускорения)**

## 4-шаговая LoRA для высокого шума

wan2.2_i2v_lightx2v_4steps_lora_v1_high_noise.safetensors: 4-шаговая ускоряющая LoRA для высокого шума

## 4-шаговая LoRA для низкого шума

wan2.2_i2v_lightx2v_4steps_lora_v1_low_noise.safetensors: 4-шаговая ускоряющая LoRA для низкого шума

**VAE**

## Wan2.1 VAE

wan_2.1_vae.safetensors: VAE Wan2.1 для кодирования и декодирования

**Текстовый энкодер**

## UMT5 XXL FP8 Scaled

umt5_xxl_fp8_e4m3fn_scaled.safetensors: текстовый энкодер FP8 scaled
    
    
    ComfyUI/
    ├───📂 models/
    │   ├───📂 diffusion_models/
    │   │   ├─── wan2.2_fun_control_low_noise_14B_fp8_scaled.safetensors
    │   │   └─── wan2.2_fun_control_high_noise_14B_fp8_scaled.safetensors
    │   ├───📂 loras/
    │   │   ├─── wan2.2_i2v_lightx2v_4steps_lora_v1_high_noise.safetensors
    │   │   └─── wan2.2_i2v_lightx2v_4steps_lora_v1_low_noise.safetensors
    │   ├───📂 text_encoders/
    │   │   └─── umt5_xxl_fp8_e4m3fn_scaled.safetensors 
    │   └───📂 vae/
    │       └── wan_2.1_vae.safetensors
    

### 3\. Руководство по рабочему процессу

![Этапы рабочего процесса Wan2.2 Fun Control](https://mintcdn.com/dripart/SIDaLac8vBogzwm7/images/tutorial/video/wan/wan2_2/wan_2.2_14b_fun_control.jpg?fit=max&auto=format&n=SIDaLac8vBogzwm7&q=85&s=1c5d26bea52f7f790ac6059e7a195c8d)

В этом рабочем процессе используется LoRA. Убедитесь, что модель диффузии и LoRA соответствуют друг другу: модели и LoRA с высоким и низким уровнем шума нужно применять вместе.

  1. Загрузка модели и **LoRA** для **высокого шума**
     * Убедитесь, что узел `Load Diffusion Model` загружает модель `wan2.2_fun_control_high_noise_14B_fp8_scaled.safetensors`
     * Убедитесь, что узел `LoraLoaderModelOnly` загружает `wan2.2_i2v_lightx2v_4steps_lora_v1_high_noise.safetensors`
  2. Загрузка модели и **LoRA** для **низкого шума**
     * Убедитесь, что узел `Load Diffusion Model` загружает модель `wan2.2_fun_control_low_noise_14B_fp8_scaled.safetensors`
     * Убедитесь, что узел `LoraLoaderModelOnly` загружает `wan2.2_i2v_lightx2v_4steps_lora_v1_low_noise.safetensors`
  3. Убедитесь, что узел `Load CLIP` загружает модель `umt5_xxl_fp8_e4m3fn_scaled.safetensors`
  4. Убедитесь, что узел `Load VAE` загружает модель `wan_2.1_vae.safetensors`
  5. Загрузите стартовый кадр в узле `Load Image`
  6. Во втором узле `Load video` загрузите видео управления позой. Предоставленное видео уже предобработано, его можно использовать напрямую
  7. Поскольку мы предоставляем предобработанное видео позы, соответствующий узел предобработки видеоизображения нужно отключить. Выделите его и нажмите `Ctrl + B`
  8. Измените промпт: можно использовать и китайский, и английский язык
  9. В узле `Wan22FunControlToVideo` измените размеры видео. По умолчанию задано разрешение 640×640, чтобы обработка не занимала слишком много времени на слабых GPU
  10. Нажмите кнопку `Run` или сочетание клавиш `Ctrl(cmd) + Enter`, чтобы запустить генерацию видео



### Дополнительные примечания

Поскольку встроенные узлы ComfyUI включают только препроцессор Canny, для других типов предобработки изображений можно использовать инструменты вроде [ComfyUI-comfyui_controlnet_aux](https://github.com/Fannovel16/comfyui_controlnet_aux)

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/tutorials/video/wan/wan2-2-fun-control.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/tutorials/video/wan/wan2-2-fun-control)

[Wan2.2 Fun Inp](https://docs.comfy.org/ru/tutorials/video/wan/wan2-2-fun-inp)[Wan2.2 Fun Camera](https://docs.comfy.org/ru/tutorials/video/wan/wan2-2-fun-camera)
