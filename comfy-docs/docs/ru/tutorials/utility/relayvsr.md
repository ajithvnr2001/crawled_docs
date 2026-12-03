---
url: https://docs.comfy.org/ru/tutorials/utility/relayvsr/
title: RelayVSR: \u0443\u0432\u0435\u043b\u0438\u0447\u0435\u043d\u0438\u0435 \u0432\u0438\u0434\u0435\u043e 2x \u0438 4x \u0432 ComfyUI - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-03T08:49:42.376963+00:00
---

# RelayVSR: увеличение видео 2x и 4x в ComfyUI - ComfyUI

> Source: https://docs.comfy.org/ru/tutorials/utility/relayvsr/

## На этой странице

Наверх

  * Апскейл видео: RelayVSR 2x
  * Upscale видео: RelayVSR 4x



Апскейл и восстановление

# RelayVSR: увеличение видео 2x и 4x в ComfyUI

Копировать страницуКопировать страницу

Увеличение видео в 2 или 4 раза в ComfyUI с RelayVSR: одношаговая модель Wan2.2 восстанавливает ключевые кадры и заполняет остальные декодером Flash.

Копировать страницуКопировать страницу

RelayVSR выполняет upscale реальных видеоматериалов за один проход. Одношаговая модель Wan2.2 5B записывает референсные латенты каждого 15-го кадра, а небольшой декодер Flash заполняет кадры между ними на основе этих латентов и исходного клипа низкого качества. Поддержка появилась в [ComfyUI #17511](https://github.com/Comfy-Org/ComfyUI/pull/17511). Частота кадров и аудио проходят без изменений, поэтому масштабируется только изображение. Коэффициент масштабирования берётся из чекпойнта, а не из виджета: модель 2x работает только с VAE 2x, и смешивание пар приводит к ошибке.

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

## Апскейл видео: RelayVSR 2x

Увеличьте клип в 2 раза с помощью рабочего процесса ниже. Апскейлер работает внутри подграфа, поэтому на холсте видно только видео на входе и на выходе. ![Предпросмотр рабочего процесса апскейла видео RelayVSR 2x](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/utility_relayvsr_video_x2_upscale-1.webp)

## Скачать рабочий процесс

Скачайте JSON или найдите «RelayVSR 2x» в Библиотеке шаблонов

**Модели** Скачайте оба файла пары 2x и поместите каждый в папку, указанную на его карточке. Пара дообучена [LightX2V](https://huggingface.co/lightx2v/RelayVSR_X2) для этапа после генерации видео, поэтому клип 768 x 1344 из MiniMax-H3 на выходе получается 1536 x 2688.

## Diffusion Model (2x)

relayvsr_x2_lightx2v_int8_convrot.safetensors → ComfyUI/models/diffusion_models/

## VAE (2x)

relayvsr_flash_vae_x2_fp32.safetensors → ComfyUI/models/vae/

**Входные материалы**

## utility_relayvsr_video_x2_upscale_input.mp4

`LoadVideo` · `utility_relayvsr_video_x2_upscale_input.mp4`

  1. Загрузите клип в узле `Load Video`. Шаблон обрезает его до первых 5 секунд узлом `Trim Video`, поэтому для более длинных клипов увеличьте эту длительность или выполняйте апскейл длинного видео по частям.
  2. Запустите рабочий процесс. Результат сохраняется узлом `Save Video` в `ComfyUI/output/video/`.



## Upscale видео: RelayVSR 4x

Шаблон 4x использует тот же граф, но с оригинальными весами RelayVSR, поэтому изображение получается ровно в четыре раза больше входного. ![Предпросмотр рабочего процесса upscale видео RelayVSR 4x](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/utility_relayvsr_video_x4_upscale-1.webp)

## Скачать рабочий процесс

Скачайте JSON или найдите «RelayVSR 4x» в библиотеке шаблонов

**Модели** Скачайте оба файла пары 4x и поместите каждый в папку, указанную на его карточке.

## Модель diffusion (4x)

relayvsr_x4_int8_convrot.safetensors → ComfyUI/models/diffusion_models/

## VAE (4x)

relayvsr_flash_vae_x4_fp32.safetensors → ComfyUI/models/vae/

**Входные материалы**

## cyber_samurai_chainsaw_lunge_video.mp4

`LoadVideo` · `cyber_samurai_chainsaw_lunge_video.mp4`

  1. Загрузите клип в узле `Load Video`.
  2. Запустите рабочий процесс. `Save Video` сохраняет результат в `ComfyUI/output/video/`.

Если при проходе не хватает памяти, обрежьте клип и выполните upscale в несколько проходов.

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/tutorials/utility/relayvsr.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/tutorials/utility/relayvsr)

[SeedVR2](https://docs.comfy.org/ru/tutorials/utility/seedvr2)[Сегментация SAM 3.1](https://docs.comfy.org/ru/tutorials/utility/video-segment-sam3)
