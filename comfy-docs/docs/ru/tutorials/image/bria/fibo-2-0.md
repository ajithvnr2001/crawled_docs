---
url: https://docs.comfy.org/ru/tutorials/image/bria/fibo-2-0/
title: Bria FIBO 2.0 \u0441 \u043e\u0442\u043a\u0440\u044b\u0442\u044b\u043c\u0438 \u0432\u0435\u0441\u0430\u043c\u0438 \u0432 ComfyUI: \u0440\u0435\u0434\u0430\u043a\u0442\u0438\u0440\u043e\u0432\u0430\u043d\u0438\u0435 \u0438\u0437\u043e\u0431\u0440\u0430\u0436\u0435\u043d\u0438\u0439 - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-03T08:49:27.384862+00:00
---

# Bria FIBO 2.0 с открытыми весами в ComfyUI: редактирование изображений - ComfyUI

> Source: https://docs.comfy.org/ru/tutorials/image/bria/fibo-2-0/

## На этой странице

Наверх

  * Fibo 2.0 Turbo: Image Edit
  * Fibo 2.0 Dev: Image Edit
  * Загрузки моделей
  * Лицензия



FIBO 2.0

# Bria FIBO 2.0 с открытыми весами в ComfyUI: редактирование изображений

Копировать страницуКопировать страницу

Запускайте редактирование изображений Bria FIBO 2.0 локально в ComfyUI с рабочими процессами Turbo и Dev на открытых весах.

Копировать страницуКопировать страницу

FIBO 2.0 это 8B-модель изображений от Bria, которая генерирует и редактирует с одним набором весов. Релиз с открытыми весами работает локально в ComfyUI без кредитов, использует латентное пространство FLUX.2 VAE и кодирует промпты с помощью Qwen3-VL-4B. В комплекте идут два шаблона. Шаблон **Fibo 2.0 Turbo: Image Edit** представляет собой дистиллированную версию для быстрых проверок направления, а **Fibo 2.0 Dev: Image Edit** запускает недистиллированную базовую модель для наиболее чистого редактирования. Оба шаблона принимают референсное изображение и однострочную инструкцию.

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

## Fibo 2.0 Turbo: Image Edit

![Fibo 2.0 Turbo: Image Edit, референсное изображение](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/image_fibo2_edit_turbo_pe-1.webp) ![Fibo 2.0 Turbo: Image Edit, результат](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/image_fibo2_edit_turbo_pe-2.webp)

## Запустить в Comfy Cloud

Запустите рабочий процесс редактирования изображений Turbo в Comfy Cloud

## Fibo 2.0 Turbo: Image Edit

Скачайте рабочий процесс или найдите шаблон Fibo 2.0 Turbo: Image Edit в Библиотеке шаблонов

## auburn_afro_payphone_portrait.png

Пример референсного изображения для узла LoadImage

Загрузите референсное изображение, опишите в `prompt` итоговое состояние области, которую вы хотите изменить, и запустите рабочий процесс.

## Fibo 2.0 Dev: Image Edit

![Fibo 2.0 Dev: Image Edit, референсное изображение](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/image_fibo2_edit_dev_pe-1.webp) ![Fibo 2.0 Dev: Image Edit, результат](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/image_fibo2_edit_dev_pe-2.webp)

## Запустить в Comfy Cloud

Запустите рабочий процесс редактирования изображений Dev в Comfy Cloud

## Fibo 2.0 Dev: Image Edit

Скачайте рабочий процесс или найдите «Fibo 2.0 Dev: Image Edit» в Библиотеке шаблонов

## red_bowler_hat_portrait.png

Пример референсного изображения для узла LoadImage

Тот же граф, но с весами без дистилляции. Выборка занимает примерно в двенадцать раз больше времени и прорабатывает более тонкие текстуры. Оставьте структурированный `negative_prompt`, который идёт в комплекте.

## Загрузки моделей

Оба шаблона загружают файлы int8_convrot, текстовый энкодер bf16 4B и энкодер 8B, с помощью которого улучшитель промпта считывает референсное изображение. Файлы diffusion в bf16 содержат те же веса в полной точности, но примерно вдвое больше по размеру.

## fibo2_edit_turbo_int8_convrot.safetensors

fibo2_edit_turbo_int8_convrot.safetensors → ComfyUI/models/diffusion_models/

## fibo2_dev_int8_convrot.safetensors

fibo2_dev_int8_convrot.safetensors → ComfyUI/models/diffusion_models/

## fibo2_edit_turbo_bf16.safetensors

fibo2_edit_turbo_bf16.safetensors → ComfyUI/models/diffusion_models/

## fibo2_dev_bf16.safetensors

fibo2_dev_bf16.safetensors → ComfyUI/models/diffusion_models/

## qwen3vl_4b_bf16.safetensors

qwen3vl_4b_bf16.safetensors → ComfyUI/models/text_encoders/

## qwen3vl_4b_int8_convrot.safetensors

qwen3vl_4b_int8_convrot.safetensors → ComfyUI/models/text_encoders/

## qwen3vl_8b_int8_convrot.safetensors

qwen3vl_8b_int8_convrot.safetensors → ComfyUI/models/text_encoders/

## flux2-vae.safetensors

flux2-vae.safetensors → ComfyUI/models/vae/

## fibo_2.0_turbo_lora_avg_rank_270_bf16.safetensors

Необязательный Turbo LoRA, ускоряет работу базовой модели Dev → ComfyUI/models/loras/

## Лицензия

Веса FIBO 2.0 выпущены BRIA AI под [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/), которая допускает некоммерческое использование. Для коммерческого использования требуется отдельное соглашение с Bria или размещённые [партнёрские узлы Bria FIBO 2.0](https://docs.comfy.org/ru/tutorials/partner-nodes/bria/fibo).

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/tutorials/image/bria/fibo-2-0.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/tutorials/image/bria/fibo-2-0)

[MiniMax H3 Image](https://docs.comfy.org/ru/tutorials/image/minimax/minimax-h3-image)[P-H3-Image](https://docs.comfy.org/ru/tutorials/image/pruna/p-h3-image)
