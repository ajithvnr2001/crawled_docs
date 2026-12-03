---
url: https://docs.comfy.org/ru/tutorials/video/wan/wan2-2-fun-inp/
title: Wan2.2 Fun InP \u0432 ComfyUI: \u0432\u0438\u0434\u0435\u043e \u043f\u043e \u043d\u0430\u0447\u0430\u043b\u044c\u043d\u043e\u043c\u0443 \u0438 \u043a\u043e\u043d\u0435\u0447\u043d\u043e\u043c\u0443 \u043a\u0430\u0434\u0440\u0443 - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-03T08:49:46.071850+00:00
---

# Wan2.2 Fun InP в ComfyUI: видео по начальному и конечному кадру - ComfyUI

> Source: https://docs.comfy.org/ru/tutorials/video/wan/wan2-2-fun-inp/

## На этой странице

Наверх

  * Повтор прямой трансляции ComfyOrg Wan2.2 Fun InP & Control на YouTube
  * Пример рабочего процесса генерации видео по начальному и конечному кадрам Wan2.2 Fun Inp
    * 1\. Скачать файл рабочего процесса
    * 2\. Модели
    * 3\. Руководство по рабочему процессу



Wan Video

# Wan2.2 Fun InP в ComfyUI: видео по начальному и конечному кадру

Копировать страницуКопировать страницу

Рабочий процесс Wan2.2 Fun InP 14B в ComfyUI: генерация видео между начальным и конечным кадром с моделями высокого и низкого шума и Lightning LoRA.

Копировать страницуКопировать страницу

**Wan2.2-Fun-Inp** представляет собой модель генерации видео с управлением начальным и конечным кадром, выпущенную командой Alibaba PAI. Она поддерживает подачу **изображений начального и конечного кадра** для генерации промежуточного переходного видео, что даёт авторам больше контроля над творческим процессом. Модель распространяется по **лицензии Apache 2.0** и допускает коммерческое использование. **Ключевые особенности** :

  * **Управление начальным и конечным кадром** : поддерживается подача изображений начального и конечного кадра для генерации промежуточного переходного видео, что повышает связность видео и свободу творчества
  * **Генерация видео высокого качества** : на основе архитектуры Wan2.2 создаётся видео кинематографического качества
  * **Поддержка нескольких разрешений** : поддерживается генерация видео в разрешениях 512x512, 768x768, 1024x1024 и других, что подходит для разных сценариев

**Версия модели** :

  * **Высокопроизводительная версия 14B** : размер модели превышает 32 ГБ, результаты лучше, но требуется много видеопамяти

Ниже приведены соответствующие веса модели и репозитории кода:

  * [🤗Wan2.2-Fun-Inp-14B](https://huggingface.co/alibaba-pai/Wan2.2-Fun-A14B-InP)
  * Репозиторий кода: [VideoX-Fun](https://github.com/aigc-apps/VideoX-Fun)



## Повтор прямой трансляции ComfyOrg Wan2.2 Fun InP & Control на YouTube

## Пример рабочего процесса генерации видео по начальному и конечному кадрам Wan2.2 Fun Inp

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

Этот рабочий процесс представлен в двух версиях:

  1. Версия с 4-шаговой LoRA [Wan2.2-Lightning](https://huggingface.co/lightx2v/Wan2.2-Lightning) от lightx2v для ускоренной генерации видео
  2. Версия fp8_scaled без ускоряющей LoRA

Ниже приведены результаты тестирования на GPU RTX4090D с 24 ГБ видеопамяти при разрешении 640x640 и 81 кадре

Тип модели| Использование видеопамяти| Время первой генерации| Время второй генерации  
---|---|---|---  
fp8_scaled| 83%| ≈ 524s| ≈ 520s  
fp8_scaled + 4-step LoRA| 89%| ≈ 138s| ≈ 79s  
  
Поскольку ускорение с помощью LoRA значительно, но при этом теряется динамика видео, в предоставленных рабочих процессах по умолчанию включена версия с ускоряющей LoRA. Если вы хотите включить другой рабочий процесс, выберите его и нажмите **Ctrl+B** , чтобы активировать.

### 1\. Скачать файл рабочего процесса

Обновите ComfyUI до последней версии и найдите «**Wan2.2 Fun Inp** » в меню `Workflow` -> `Browse Templates` -> `Video`, чтобы загрузить рабочий процесс. Или, после обновления ComfyUI до последней версии, скачайте рабочий процесс ниже и перетащите его в ComfyUI для загрузки. ![Рабочий процесс Wan2.2 Fun Inp](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/video_wan2_2_14B_fun_inpaint-1.webp)

## Запустить в Comfy Cloud

Открыть в Comfy Cloud

## Скачать рабочий процесс

Скачайте JSON или найдите «Wan2.2 Fun Inp» в библиотеке шаблонов

Используйте следующие материалы в качестве начального и конечного кадров **Входные материалы**

## video_wan2_2_14B_fun_inpaint_start_image.png

Начальный кадр для генерации видео. Скачайте и используйте это изображение или замените его своим.

## video_wan2_2_14B_fun_inpaint_end_image.png

Конечный кадр для генерации видео. Скачайте и используйте это изображение или замените его своим.

### 2\. Модели

Все модели, используемые в этом руководстве, доступны [здесь](https://huggingface.co/Comfy-Org/Wan_2.2_ComfyUI_Repackaged/tree/main/split_files). **Диффузионные модели**

## High Noise 14B FP8 Scaled

wan2.2_fun_inpaint_high_noise_14B_fp8_scaled.safetensors: диффузионная модель с высоким уровнем шума для инпейтинга начального и конечного кадров

## Low Noise 14B FP8 Scaled

wan2.2_fun_inpaint_low_noise_14B_fp8_scaled.safetensors: диффузионная модель с низким уровнем шума для инпейтинга начального и конечного кадров

**Lightning LoRA (опционально, для ускорения)**

## Lightning 4-Step High Noise LoRA

wan2.2_i2v_lightx2v_4steps_lora_v1_high_noise.safetensors: LoRA для 4-шагового ускорения модели с высоким уровнем шума

## Lightning 4-Step Low Noise LoRA

wan2.2_i2v_lightx2v_4steps_lora_v1_low_noise.safetensors: LoRA для 4-шагового ускорения модели с низким уровнем шума

**VAE**

## Wan2.1 VAE

wan_2.1_vae.safetensors: VAE Wan2.1 для кодирования и декодирования

**Текстовый энкодер**

## UMT5 XXL FP8 Scaled

umt5_xxl_fp8_e4m3fn_scaled.safetensors: масштабированный текстовый энкодер FP8
    
    
    ComfyUI/
    ├───📂 models/
    │   ├───📂 diffusion_models/
    │   │   ├─── wan2.2_fun_inpaint_high_noise_14B_fp8_scaled.safetensors
    │   │   └─── wan2.2_fun_inpaint_low_noise_14B_fp8_scaled.safetensors
    │   ├───📂 loras/
    │   │   ├─── wan2.2_i2v_lightx2v_4steps_lora_v1_high_noise.safetensors
    │   │   └─── wan2.2_i2v_lightx2v_4steps_lora_v1_low_noise.safetensors
    │   ├───📂 text_encoders/
    │   │   └─── umt5_xxl_fp8_e4m3fn_scaled.safetensors 
    │   └───📂 vae/
    │       └── wan_2.1_vae.safetensors
    

### 3\. Руководство по рабочему процессу

![Изображение шага рабочего процесса](https://mintcdn.com/dripart/SIDaLac8vBogzwm7/images/tutorial/video/wan/wan2_2/wan_2.2_14b_fun_inp.jpg?fit=max&auto=format&n=SIDaLac8vBogzwm7&q=85&s=3d87de35d3eaa2f9599c35e9963c6c18)

В этом рабочем процессе используется LoRA. Убедитесь, что соответствующая модель диффузии и LoRA соответствуют друг другу.

  1. Загрузка модели **высокого шума** и **LoRA**
     * Убедитесь, что узел `Load Diffusion Model` загружает модель `wan2.2_fun_inpaint_high_noise_14B_fp8_scaled.safetensors`.
     * Убедитесь, что узел `LoraLoaderModelOnly` загружает `wan2.2_i2v_lightx2v_4steps_lora_v1_high_noise.safetensors`.
  2. Загрузка модели **низкого шума** и **LoRA**
     * Убедитесь, что узел `Load Diffusion Model` загружает модель `wan2.2_fun_inpaint_low_noise_14B_fp8_scaled.safetensors`.
     * Убедитесь, что узел `LoraLoaderModelOnly` загружает `wan2.2_i2v_lightx2v_4steps_lora_v1_low_noise.safetensors`.
  3. Убедитесь, что узел `Load CLIP` загружает модель `umt5_xxl_fp8_e4m3fn_scaled.safetensors`.
  4. Убедитесь, что узел `Load VAE` загружает модель `wan_2.1_vae.safetensors`.
  5. Загрузите изображения начального и конечного кадров в качестве материалов.
  6. Введите промпт в группе Prompt.
  7. Настройте размер и длину видео в узле `WanFunInpaintToVideo`. 
     * Настройте параметры `width` и `height`. По умолчанию задано значение `640`. Мы установили меньший размер, но вы можете изменить его при необходимости.
     * Настройте параметр `length`, который задает общее количество кадров. Частота кадров в текущем рабочем процессе составляет 16. Например, чтобы сгенерировать 5-секундное видео, задайте значение 5*16 = 80.
  8. Нажмите кнопку `Run` или используйте сочетание клавиш `Ctrl(cmd) + Enter`, чтобы выполнить генерацию видео.



Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/tutorials/video/wan/wan2-2-fun-inp.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/tutorials/video/wan/wan2-2-fun-inp)

[Wan2.2 S2V](https://docs.comfy.org/ru/tutorials/video/wan/wan2-2-s2v)[Wan2.2 Fun Control](https://docs.comfy.org/ru/tutorials/video/wan/wan2-2-fun-control)
