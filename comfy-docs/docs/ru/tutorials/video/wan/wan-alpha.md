---
url: https://docs.comfy.org/ru/tutorials/video/wan/wan-alpha/
title: Wan-Alpha \u0432 ComfyUI: \u0433\u0435\u043d\u0435\u0440\u0430\u0446\u0438\u044f \u043f\u0440\u043e\u0437\u0440\u0430\u0447\u043d\u043e\u0433\u043e \u0432\u0438\u0434\u0435\u043e - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-03T08:49:44.839766+00:00
---

# Wan-Alpha в ComfyUI: генерация прозрачного видео - ComfyUI

> Source: https://docs.comfy.org/ru/tutorials/video/wan/wan-alpha/

## На этой странице

Наверх

  * Видеоурок
  * Ресурсы
  * Рабочий процесс Wan-Alpha текст в видео (14B)
    * 1\. Скачать рабочий процесс
    * 2\. Установить модели
    * 3\. Выполнить рабочий процесс по шагам



Wan2.1

# Wan-Alpha в ComfyUI: генерация прозрачного видео

Копировать страницуКопировать страницу

Генерируйте видео с альфа-каналом прозрачности в ComfyUI с помощью Wan-Alpha на базе Wan2.1-14B-T2V для композиционирования и полупрозрачных эффектов.

Копировать страницуКопировать страницу

Wan-Alpha представляет собой специализированную модель текст в видео, которая генерирует высококачественные видео с прозрачностью альфа-канала. На основе базовой модели Wan2.1-14B-T2V она создаёт видео с прозрачным фоном и полупрозрачными объектами, что идеально подходит для рабочих процессов композиционирования. Модель отлично справляется с генерацией прозрачных фонов, полупрозрачных объектов (пузыри, стекло, вода), светящихся эффектов и мелких деталей с корректными альфа-каналами (волосы, дым, частицы).

# Видеоурок

## Ресурсы

  * [Wan-Alpha GitHub](https://github.com/WeChatCV/Wan-Alpha)
  * [Модель на Hugging Face](https://huggingface.co/htdong/Wan-Alpha)
  * [Версия ComfyUI](https://huggingface.co/htdong/Wan-Alpha_ComfyUI)
  * [Научная статья](https://arxiv.org/pdf/2509.24979)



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

## Рабочий процесс Wan-Alpha текст в видео (14B)

### 1\. Скачать рабочий процесс

Обновите ComfyUI до последней версии, затем скачайте файл рабочего процесса и перетащите его в ComfyUI или найдите «Wan 2.1 Alpha T2V 14B» в библиотеке шаблонов по пути `Workflow` → `Browse Templates` → `Video`. ![Рабочий процесс Wan-Alpha T2V](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/video_wan2.1_alpha_t2v_14B-1.webp)

## Запустить в Comfy Cloud

Открыть в Comfy Cloud

## Скачать рабочий процесс

Скачайте JSON или найдите «Wan 2.1 Alpha T2V 14B» в библиотеке шаблонов

### 2\. Установить модели

Все упомянутые модели можно найти в [Wan_2.1_ComfyUI_repackaged](https://huggingface.co/Comfy-Org/Wan_2.1_ComfyUI_repackaged). **Модели диффузии** : выберите одну версию:

## wan2.1_t2v_14B_fp8_scaled.safetensors

Модель диффузии FP8 scaled. Поместите в `ComfyUI/models/diffusion_models/`

## wan2.1_t2v_14B_bf16.safetensors

Модель диффузии BF16. Поместите в `ComfyUI/models/diffusion_models/`

**Текстовый энкодер**

## umt5_xxl_fp8_e4m3fn_scaled.safetensors

Текстовый энкодер FP8. Поместите в `ComfyUI/models/text_encoders/`

**Модели VAE**

## wan_alpha_2.1_vae_rgb_channel.safetensors

VAE с каналом RGB. Поместите в `ComfyUI/models/vae/`

## wan_alpha_2.1_vae_alpha_channel.safetensors

VAE с альфа-каналом. Поместите в `ComfyUI/models/vae/`

**Модели LoRA**

## wan_alpha_2.1_rgba_lora.safetensors

LoRA для генерации альфа-канала. Поместите в `ComfyUI/models/loras/`

## lightx2v_T2V_14B_cfg_step_distill_v2_lora_rank64_bf16.safetensors

LoRA Lightning для быстрого вывода. Поместите в `ComfyUI/models/loras/`

Расположение файлов:
    
    
    ComfyUI/
    ├── models/
    │   ├── diffusion_models/
    │   │   ├── wan2.1_t2v_14B_fp8_scaled.safetensors
    │   │   └── wan2.1_t2v_14B_bf16.safetensors
    │   ├── text_encoders/
    │   │   └── umt5_xxl_fp8_e4m3fn_scaled.safetensors
    │   ├── vae/
    │   │   ├── wan_alpha_2.1_vae_rgb_channel.safetensors
    │   │   └── wan_alpha_2.1_vae_alpha_channel.safetensors
    │   └── loras/
    │       ├── wan_alpha_2.1_rgba_lora.safetensors
    │       └── lightx2v_T2V_14B_cfg_step_distill_v2_lora_rank64_bf16.safetensors
    

### 3\. Выполнить рабочий процесс по шагам

  1. Убедитесь, что в узле `Load Diffusion Model` загружена правильная модель диффузии
  2. Убедитесь, что в узле `Load CLIP` загружен `umt5_xxl_fp8_e4m3fn_scaled.safetensors`
  3. Убедитесь, что в узле `Load VAE` для RGB загружен `wan_alpha_2.1_vae_rgb_channel.safetensors`
  4. Убедитесь, что во втором узле `Load VAE` для альфа-канала загружен `wan_alpha_2.1_vae_alpha_channel.safetensors`
  5. Убедитесь, что в узле `LoRA Loader` загружен `wan_alpha_2.1_rgba_lora.safetensors`
  6. (Необязательно) Загрузите `lightx2v_T2V_14B_cfg_step_distill_v2_lora_rank64_bf16.safetensors` в узле Lightning LoRA для более быстрой генерации
  7. Задайте позитивный промпт в узле `CLIP Text Encode (Positive Prompt)`
  8. (Необязательно) Измените размеры видео в узле `EmptyHunyuanLatentVideo`
  9. Нажмите кнопку `Run` или используйте `Ctrl(Cmd) + Enter`, чтобы выполнить генерацию



Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/tutorials/video/wan/wan-alpha.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/tutorials/video/wan/wan-alpha)

[Wan-Move](https://docs.comfy.org/ru/tutorials/video/wan/wan-move)[WAN2l1 ATI](https://docs.comfy.org/ru/tutorials/video/wan/wan-ati)
