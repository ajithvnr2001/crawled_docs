---
url: https://docs.comfy.org/ru/tutorials/video/wan/wan2-2-animate/
title: \u041d\u0430\u0442\u0438\u0432\u043d\u044b\u0439 \u0440\u0430\u0431\u043e\u0447\u0438\u0439 \u043f\u0440\u043e\u0446\u0435\u0441\u0441 Wan2.2 Animate \u0432 ComfyUI - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-03T08:49:45.531344+00:00
---

# Нативный рабочий процесс Wan2.2 Animate в ComfyUI - ComfyUI

> Source: https://docs.comfy.org/ru/tutorials/video/wan/wan2-2-animate/

## На этой странице

Наверх

  * Ключевые особенности модели
  * Запись трансляции ComfyOrg Wan2.2 Animate
  * О рабочем процессе Wan2.2 Animate
    * Wan2.2 Animate: анимация и замена персонажа
    * 2\. Ссылки на модели
    * 3\. Установить пользовательские узлы
    * 4\. Инструкции по рабочему процессу
    * 4.1 Режим Mix
    * 4.2 Режим Move



Wan Video

# Нативный рабочий процесс Wan2.2 Animate в ComfyUI

Копировать страницуКопировать страницу

Единый фреймворк анимации и замены персонажей с точным воспроизведением движений и мимики.

Копировать страницуКопировать страницу

Wan-Animate представляет собой единый фреймворк для анимации и замены персонажей, разработанный командой WAN. Модель позволяет анимировать любого персонажа на основе видео исполнителя, точно воспроизводя его мимику и движения для создания реалистичных видео с персонажем. Она также позволяет заменять персонажей в видео на анимированных, сохраняя их мимику и движения и воспроизводя оригинальное освещение и цветовой тон для бесшовной интеграции в окружение.

## Ключевые особенности модели

  * Работа в двух режимах: единая архитектура поддерживает как анимацию, так и замену, что позволяет легко переключать режимы.
  * Расширенный контроль движений тела: использует пространственно выровненные сигналы скелета для точного воспроизведения движений тела.
  * Точные движения и мимика: точно воспроизводит движения и мимику из референсного видео.
  * Естественная интеграция с окружением: бесшовно вписывает заменённого персонажа в оригинальное окружение видео.
  * Плавная генерация длинного видео: итеративная генерация обеспечивает согласованность движений и визуального потока в длинных видео.



## Запись трансляции ComfyOrg Wan2.2 Animate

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

## О рабочем процессе Wan2.2 Animate

Этот рабочий процесс поддерживает два режима: Mix (заменить персонажа в видео персонажем с референсного изображения) и Move (анимировать персонажа, используя движение из входного видео).

### Wan2.2 Animate: анимация и замена персонажа

Единый фреймворк для анимации и замены персонажа с точной передачей движения и мимики. ![Предварительный просмотр рабочего процесса Wan2.2 Animate: анимация и замена персонажа](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/video_wan2_2_14B_animate-1.webp)

## Запустить в Comfy Cloud

Открыть в Comfy Cloud

## Скачать рабочий процесс

Скачайте JSON или найдите «Wan2.2 Animate» в библиотеке шаблонов

**Входные материалы** Загрузите эти файлы в соответствующие узлы:

## video_wan2_2_14B_animate_reference_image.png

`LoadImage`, узел 10 · `video_wan2_2_14B_animate_reference_image.png`

## video_wan2_2_14B_animate_original_video.mp4

`LoadVideo`, узел 145 · `video_wan2_2_14B_animate_original_video.mp4`

![video_wan2_2_14B_animate_reference_image.png](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/input/video_wan2_2_14B_animate_reference_image.png)

### 2\. Ссылки на модели

Все модели, используемые в этом руководстве, можно найти [здесь](https://huggingface.co/Comfy-Org/Wan_2.2_ComfyUI_Repackaged/tree/main/split_files). **Diffusion Models**

## Wan2.2 Animate 14B FP8 (Kijai)

Wan2_2-Animate-14B_fp8_e4m3fn_scaled_KJ.safetensors: масштабированная FP8-версия из репозитория Kijai

## Wan2.2 Animate 14B BF16

wan2.2_animate_14B_bf16.safetensors: оригинальные веса модели в bf16

**CLIP Vision**

## CLIP Vision H

clip_vision_h.safetensors: кодировщик CLIP Vision

**LoRAs**

## LightX2V I2V 14B 4-Step LoRA

lightx2v_I2V_14B_480p_cfg_step_distill_rank64_bf16.safetensors: LoRA для ускорения за 4 шага

**VAE**

## Wan2.1 VAE

wan_2.1_vae.safetensors: Wan2.1 VAE для кодирования и декодирования

**Text Encoders**

## UMT5 XXL FP8 Scaled

umt5_xxl_fp8_e4m3fn_scaled.safetensors: масштабированный текстовый кодировщик FP8
    
    
    ComfyUI/
    ├───📂 models/
    │   ├───📂 diffusion_models/
    │   │   ├─── Wan2_2-Animate-14B_fp8_e4m3fn_scaled_KJ.safetensors
    │   │   └─── wan2.2_animate_14B_bf16.safetensors
    │   ├───📂 loras/
    │   │   └─── lightx2v_I2V_14B_480p_cfg_step_distill_rank64_bf16.safetensors
    │   ├───📂 text_encoders/
    │   │   └─── umt5_xxl_fp8_e4m3fn_scaled.safetensors 
    │   ├───📂 clip_visions/ 
    │   │   └─── clip_vision_h.safetensors
    │   └───📂 vae/
    │       └── wan_2.1_vae.safetensors
    

### 3\. Установить пользовательские узлы

Скачайте следующий файл рабочего процесса и перетащите его в ComfyUI, чтобы загрузить рабочий процесс. Если у вас установлен [ComfyUI-Manager](https://github.com/Comfy-Org/ComfyUI-Manager), вы можете просто нажать кнопку `Install missing nodes`, чтобы установить отсутствующие узлы. Нам нужно установить следующие пользовательские узлы:

  * [ComfyUI-KJNodes](https://github.com/kijai/ComfyUI-KJNodes)
  * [ComfyUI-comfyui_controlnet_aux](https://github.com/Fannovel16/comfyui_controlnet_aux)

Если вы не знаете, как устанавливать пользовательские узлы, обратитесь к разделу [Как установить пользовательские узлы](https://docs.comfy.org/ru/installation/install_custom_node)

### 4\. Инструкции по рабочему процессу

Wan2.2 animate имеет два режима: Mix и Move

  * Mix: использовать референсное изображение, чтобы заменить персонажа в видео
  * Move: использовать движение персонажа из входного видео, чтобы анимировать персонажа на референсном изображении (как в Wan2.2 Fun Control)



#### 4.1 Режим Mix

![Инструкции по рабочему процессу](https://mintcdn.com/dripart/UGcNWAMSJO6Toi_8/images/tutorial/video/wan/wan2_2/wan_2.2_14b_animate.jpg?fit=max&auto=format&n=UGcNWAMSJO6Toi_8&q=85&s=d451c51be227ab808ff8aa2723a054ad)

  0. Если вы запускаете этот рабочий процесс впервые, используйте небольшой размер для генерации видео: может не хватить VRAM, а из-за ограничения `WanAnimateToVideo` ширина или высота видео должна быть кратна 16.
  1. Убедитесь, что все модели загружены правильно
  2. Обновите промпт при необходимости
  3. Загрузите референсное изображение: персонаж на этом изображении станет целевым персонажем
  4. В первый раз можно использовать предоставленные нами видео как входные: узел **DWPose Estimator** из [comfyui_controlnet_aux](https://github.com/Fannovel16/comfyui_controlnet_aux) предварительно обработает входное видео в видео управления позой и лицом
  5. `Points Editor` взят из [KJNodes](https://github.com/kijai/ComfyUI-KJNodes/); по умолчанию этот узел не загружает первый кадр из входного видео, поэтому нужно один раз запустить рабочий процесс или вручную загрузить первый кадр 
     * Под узлом `Points Editor` мы добавили примечание о том, как работает этот узел и как его редактировать. Обратитесь к нему
  6. Группа «Video Extend» нужна, чтобы продлить выходное видео 
     * Каждый `Video Extend` добавляет ещё 77 кадров (около 4.8125 секунды)
     * Если входное видео короче 5 с, он может вам не понадобиться
     * Если нужно продлить сильнее, скопируйте и вставьте группу несколько раз: соедините `batch_images` от предыдущего Video Extend со следующим, а также `video_frame_offset` от предыдущего Video Extend со следующим
  7. Нажмите кнопку `Run` или используйте сочетание клавиш `Ctrl(cmd) + Enter`, чтобы выполнить генерацию видео



#### 4.2 Режим Move

В рабочем процессе Wan2.2 animate мы использовали [подграф](https://docs.comfy.org/ru/interface/features/subgraph); вот как переключиться в режим Move: ![Подграф](https://mintcdn.com/dripart/UGcNWAMSJO6Toi_8/images/tutorial/video/wan/wan2_2/wan2.2_animate_subgraph.jpg?fit=max&auto=format&n=UGcNWAMSJO6Toi_8&q=85&s=193caf05c2494550d6b92318523c54a4) Чтобы переключиться в режим Move, отключите входы `background_video` и `character_mask` от узла `Video Sampling and output(Subgraph)`.

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/tutorials/video/wan/wan2-2-animate.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/tutorials/video/wan/wan2-2-animate)

[Wan2.2](https://docs.comfy.org/ru/tutorials/video/wan/wan2_2)[Wan Dancer](https://docs.comfy.org/ru/tutorials/video/wan/wan-dancer)
