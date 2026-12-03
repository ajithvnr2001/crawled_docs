---
url: https://docs.comfy.org/ru/tutorials/image/nvidia/pid-latent-upscale/
title: PiD \u0432 ComfyUI: 4x upscale \u043b\u0430\u0442\u0435\u043d\u0442\u0430 \u0431\u0435\u0437 \u0434\u0435\u043a\u043e\u0434\u0438\u0440\u043e\u0432\u0430\u043d\u0438\u044f VAE - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-03T08:49:28.462116+00:00
---

# PiD в ComfyUI: 4x upscale латента без декодирования VAE - ComfyUI

> Source: https://docs.comfy.org/ru/tutorials/image/nvidia/pid-latent-upscale/

## На этой странице

Наверх

  * Как работает PiD
    * Доступные чекпойнты PiD
    * Настройки подграфа
    * Запустить рабочий процесс
  * Загрузка моделей
    * Расположение моделей
    * Пример результата



PixelDiT

# PiD в ComfyUI: 4x upscale латента без декодирования VAE

Копировать страницуКопировать страницу

PiD (Pixel Diffusion Decoder) превращает латент diffusion в 4x-изображение за 4 дистиллированных шага в пиксельном пространстве. Без декодирования VAE.

Копировать страницуКопировать страницу

**PiD (Pixel Diffusion Decoder)** превращает диффузионный **латент** в **изображение с 4-кратным увеличением разрешения** за 4 дистиллированных шага в пиксельном пространстве. Отдельное декодирование VAE не требуется. Этот рабочий процесс демонстрирует, как с помощью PiD увеличить латент Z-Image-Turbo с **1024px до 4096px**. **Связанные ссылки** :

  * [Comfy-Org/PixelDiT на Hugging Face](https://huggingface.co/Comfy-Org/PixelDiT)
  * [nvidia/PixelDiT-1300M-1024px (официальный релиз)](https://huggingface.co/nvidia/PixelDiT-1300M-1024px)

![Рабочий процесс PiD Latent Upscale](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/utility_pid_latent_upscale_dit-1.webp)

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

## Скачать рабочий процесс

Скачайте JSON или найдите «Image Upscale: PiD Latent Decode» в Библиотеке шаблонов

## Как работает PiD

PiD сопоставляет чекпойнты по **VAE / латентному пространству** исходной модели (сторона энкодера), а не только по имени модели диффузии. Нужно выбрать чекпойнт PiD, соответствующий латентному пространству модели, которая использовалась для первичной генерации. В этом рабочем процессе используется **Z-Image-Turbo** (латент 1024px, выход 4096px), который использует тот же 16-канальный VAE, что и Flux.1.

## Подробнее о подграфах

В этом рабочем процессе узлы подграфа используются для модульной обработки. Ознакомьтесь с документацией по подграфам, чтобы узнать, как настроить и расширить рабочий процесс.

### Доступные чекпойнты PiD

Все чекпойнты скачиваются из [Comfy-Org/PixelDiT](https://huggingface.co/Comfy-Org/PixelDiT) в `models/diffusion_models/`.

Чекпойнт| Вход и выход| Совместимый латент (основа VAE)  
---|---|---  
[`pid_flux1_512_to_2048_4step_bf16`](https://huggingface.co/Comfy-Org/PixelDiT/resolve/main/diffusion_models/pid_flux1_512_to_2048_4step_bf16.safetensors)| 512 → 2048| 16-канальный VAE Flux1-dev (Flux.1, Z-Image)  
[`pid_flux1_1024_to_4096_4step_bf16`](https://huggingface.co/Comfy-Org/PixelDiT/resolve/main/diffusion_models/pid_flux1_1024_to_4096_4step_bf16.safetensors)| 1024 → 4096| 16-канальный VAE Flux1-dev (Flux.1, Z-Image) **(этот рабочий процесс)**  
[`pid_flux2_512_to_2048_4step_bf16`](https://huggingface.co/Comfy-Org/PixelDiT/resolve/main/diffusion_models/pid_flux2_512_to_2048_4step_bf16.safetensors)| 512 → 2048| 128-канальный VAE Flux2-dev (Flux.2)  
[`pid_flux2_1024_to_4096_4step_bf16`](https://huggingface.co/Comfy-Org/PixelDiT/resolve/main/diffusion_models/pid_flux2_1024_to_4096_4step_bf16.safetensors)| 1024 → 4096| 128-канальный VAE Flux2-dev (Flux.2)  
[`pid_sd3_512_to_2048_4step_bf16`](https://huggingface.co/Comfy-Org/PixelDiT/resolve/main/diffusion_models/pid_sd3_512_to_2048_4step_bf16.safetensors)| 512 → 2048| 16-канальный VAE SD3 medium  
[`pid_sd3_1024_to_4096_4step_bf16`](https://huggingface.co/Comfy-Org/PixelDiT/resolve/main/diffusion_models/pid_sd3_1024_to_4096_4step_bf16.safetensors)| 1024 → 4096| 16-канальный VAE SD3 medium  
  
### Настройки подграфа

Настройте эти параметры в подграфе **Latent Upscale Decode (PiD)** :

Параметр| Значение| Описание  
---|---|---  
`latent_format`| `flux`| `flux` для Flux.1/Flux.2/Z-Image, `sd3` для SD3 (Flux.2 определяется автоматически по 128 каналам)  
`degrade_sigma`| `0.0`| Насколько «завершён» входной латент. `0.0` для полностью выполненного denoise (по умолчанию), `0.1–0.8` для частичного denoise, `1.0` для чистого шума  
  
### Запустить рабочий процесс

  1. **Сгенерируйте латент**. Используйте рабочий процесс T2I (например, Z-Image-Turbo), чтобы получить латентное изображение.
  2. **Подключите к PiD**. Подайте латент на вход узла подграфа **Latent Upscale Decode (PiD)**.
  3. **Выберите чекпойнт**. Выберите чекпойнт PiD, соответствующий латентному пространству VAE исходной модели.
  4. **Задайте размер выхода**. Установите размер выхода PiD в **4x** от разрешения входного латента.
  5. **Запустите**. Подграф выполняет декодирование и апскейл за один проход из 4 шагов.



## Загрузка моделей

PiD входит в семейство моделей PixelDiT. Для первоначальной генерации этому рабочему процессу также требуется модель Z-Image-Turbo.

## PiD Flux.1 1024 to 4096

pid_flux1_1024_to_4096_4step_bf16.safetensors: чекпойнт PiD для латентного пространства Flux.1 / Z-Image

## Z-Image-Turbo diffusion

z_image_turbo_bf16.safetensors: используется для первоначальной генерации перед upscale с помощью PiD

## Текстовый энкодер (Z-Image)

qwen_3_4b.safetensors: текстовый энкодер для Z-Image-Turbo

## VAE (Z-Image)

ae.safetensors: VAE для Z-Image-Turbo

## Текстовый энкодер (PiD)

gemma_2_2b_it_elm_fp8_scaled.safetensors: текстовый энкодер для CLIPLoader подграфа PiD (type: pixeldit)

> PiD использует встроенный VAE **pixel_space**. Отдельный файл VAE для самого PiD не нужен.

### Расположение моделей
    
    
    📂 ComfyUI/
    ├── 📂 models/
    │   ├── 📂 text_encoders/
    │   │      ├── qwen_3_4b.safetensors
    │   │      └── gemma_2_2b_it_elm_fp8_scaled.safetensors
    │   ├── 📂 diffusion_models/
    │   │      ├── pid_flux1_1024_to_4096_4step_bf16.safetensors
    │   │      └── z_image_turbo_bf16.safetensors
    │   └── 📂 vae/
    │          └── ae.safetensors
    

### Пример результата

![Пример результата PiD](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/utility_pid_latent_upscale_dit-2.webp)

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/tutorials/image/nvidia/pid-latent-upscale.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/tutorials/image/nvidia/pid-latent-upscale)

[PixelDiT](https://docs.comfy.org/ru/tutorials/image/pixeldit/pixeldit)[Krea 2](https://docs.comfy.org/ru/tutorials/image/krea/krea-2)
