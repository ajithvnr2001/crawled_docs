---
url: https://docs.comfy.org/ru/tutorials/image/chroma/chroma1/
title: Chroma1-HD \u0438 Chroma1 Radiance \u0432 ComfyUI: \u043e\u0442\u043a\u0440\u044b\u0442\u044b\u0439 \u0442\u0435\u043a\u0441\u0442 \u0432 \u0438\u0437\u043e\u0431\u0440\u0430\u0436\u0435\u043d\u0438\u0435 \u043d\u0430 \u0431\u0430\u0437\u0435 FLUX - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-12T00:16:23.412949+00:00
---

# Chroma1-HD и Chroma1 Radiance в ComfyUI: открытый текст в изображение на базе FLUX - ComfyUI

> Source: https://docs.comfy.org/ru/tutorials/image/chroma/chroma1/

## На этой странице

Наверх

  * Chroma1-HD: текст в изображение
  * Chroma1 Radiance: текст в изображение
  * Загрузки моделей



Chroma1

# Chroma1-HD и Chroma1 Radiance в ComfyUI: открытый текст в изображение на базе FLUX

Копировать страницуКопировать страницу

Запуск шаблонов Chroma1-HD и Chroma1 Radiance в ComfyUI: что это за модели, какие файлы нужны и куда их поместить.

Копировать страницуКопировать страницу

Chroma1 представляет собой семейство открытых моделей текст в изображение, выпущенное под лицензией Apache 2.0. Обе модели построены на архитектуре FLUX.1 и используют общий текстовый энкодер T5-XXL, поэтому энкодер достаточно скачать один раз, а затем применять в обоих шаблонах.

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

## Chroma1-HD: текст в изображение

Chroma1-HD представляет собой модель с 8.9 млрд параметров на основе FLUX.1-schnell, опубликованную как базовый чекпойнт для дообучения, а не как готовый стиль. ![Предпросмотр рабочего процесса Chroma1-HD для генерации изображений по тексту](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/image_chroma_text_to_image-1.webp)

## Запустить в Comfy Cloud

Открыть в Comfy Cloud

## Скачать рабочий процесс

Скачать JSON или найдите «Chroma: Text to Image» в библиотеке шаблонов

Введите промпт и запустите рабочий процесс. Шаблон генерирует изображения размером 1024x1024 и принимает негативный промпт, который можно редактировать, не затрагивая остальную часть графа.

## Chroma1 Radiance: текст в изображение

Chroma1 Radiance генерирует в пиксельном пространстве, а не в сжатых латентах, поэтому декодирует без файла VAE. Это экспериментальная модель: опубликованный чекпойнт всё ещё обучается, поэтому ожидайте артефакты детализации, которые должны исчезнуть в последующих релизах. ![Превью рабочего процесса Chroma1 Radiance текст в изображение](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/image_chroma1_radiance_text_to_image-1.webp)

## Запустить в Comfy Cloud

Открыть в Comfy Cloud

## Скачать рабочий процесс

Скачать JSON или найти «Chroma1 Radiance Text to Image» в Библиотеке шаблонов

Рабочий процесс состоит из одного подграфа. Откройте его, чтобы получить доступ к промпту, размеру выходного изображения и количеству шагов scheduler.

## Загрузки моделей

**Chroma1-HD**

## Диффузионная модель: Chroma1-HD-fp8mixed

Поместите в `ComfyUI/models/diffusion_models/`

## VAE: ae.safetensors

Поместите в `ComfyUI/models/vae/`

**Chroma1 Radiance**

## Диффузионная модель: chroma-radiance-x0

Поместите в `ComfyUI/models/diffusion_models/`

**Текстовый энкодер для обоих шаблонов**

## Текстовый энкодер: t5xxl_fp8_e4m3fn_scaled

Поместите в `ComfyUI/models/text_encoders/`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/tutorials/image/chroma/chroma1.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/tutorials/image/chroma/chroma1)

[Ming Image 0.2](https://docs.comfy.org/ru/tutorials/image/ming-image/ming-image-0-1-design)[Cosmos-Predict2](https://docs.comfy.org/ru/tutorials/image/cosmos/cosmos-predict2-t2i)
