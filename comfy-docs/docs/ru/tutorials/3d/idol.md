---
url: https://docs.comfy.org/ru/tutorials/3d/idol/
title: Idol \u0432 ComfyUI: \u0438\u0437 \u0438\u0437\u043e\u0431\u0440\u0430\u0436\u0435\u043d\u0438\u044f \u0432 3D Gaussian Splat - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-03T08:49:24.459275+00:00
---

# Idol в ComfyUI: из изображения в 3D Gaussian Splat - ComfyUI

> Source: https://docs.comfy.org/ru/tutorials/3d/idol/

## На этой странице

Наверх

  * Idol: Image to Gaussian Splat
  * Что изменить
  * Перед запуском
  * Загрузки моделей



3D

# Idol в ComfyUI: из изображения в 3D Gaussian Splat

Копировать страницуКопировать страницу

Idol — это дообученная модель TripoSplat от Comfy-Org: превращает одно изображение в 3D Gaussian splat, а BiRefNet удаляет фон; экспорт в SPZ, GLB и видео.

Копировать страницуКопировать страницу

**Idol** : дообученная версия TripoSplat от Comfy-Org. На вход подаётся одно изображение объекта, на выходе получается 3D Gaussian splat, а стилизованные персонажи и предметы выглядят чётче, чем на базовой модели. Рабочий процесс использует те же узлы, что и [TripoSplat](https://docs.comfy.org/ru/tutorials/3d/triposplat): меняются только чекпойнты, поэтому настройки, описанные там, применимы и здесь. Требуется ComfyUI 0.23.0 или новее.

## Idol: Image to Gaussian Splat

Загрузите один объект на чистом фоне и отправьте задание в очередь. Три ветви выполняются одновременно и записывают видео с облётом, сплат `.spz` и сетку `.glb`. ![Idol превращает одну фотографию белого медведя, играющего на басу, в 3D-гауссов сплат](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/3d_idol_image_to_gaussian_splat-1.webp)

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

Скачайте JSON или найдите «Idol: Image to Gaussian Splat» в Библиотеке шаблонов

**Входной материал**

## polar_bear_bass_player.png

узел `LoadImage` 99

## Что изменить

  * Подграф **Image to Gaussian Splat** : `auto_remove_background` запускает BiRefNet на входе, поэтому отключите его, если у изображения уже есть альфа-канал. `num_gaussians` по умолчанию равен 262144, что соответствует бюджету точек шаблона; большее значение лишь увеличивает плотность выборки на той же поверхности и расходует видеопамять и время.
  * **seed** зафиксирован на 46. Изменяйте его для вариаций детализации поверхности. Силуэт всегда берётся из изображения.
  * Селекторы моделей загружают чекпойнты Idol. Подставьте стандартные файлы TripoSplat, чтобы сравнить две модели на одном изображении.



## Перед запуском

  * Один вид на входе, один на выходе. Спереди модель читается хорошо, а бока и задняя часть додумываются, поэтому тонкие детали, такие как перекладины, шнуры или ворсинки меха, истончаются или подхватывают цвет от удалённого фона.
  * Ветвь GLB запускает SplatToMesh с разрешением 384 и возвращает сетку из нескольких миллионов треугольников. Она медленная и тяжёлая, поэтому пропустите её, если нужно получить именно splat.



## Загрузки моделей

Пять файлов, всего 3,52 ГБ.

## Модель диффузии: idol_fp16.safetensors

Чекпойнт Idol, 707 МБ. Поместите в `ComfyUI/models/diffusion_models/`

## VAE: idol_decoder_fp16.safetensors

Декодер сплатов, 550 МБ. Поместите в `ComfyUI/models/vae/`

## VAE: flux2-vae.safetensors

VAE FLUX.2 для латентов изображения, 321 МБ. Поместите в `ComfyUI/models/vae/`

## Кодировщик изображений: dino_v3_vit_h_bf16.safetensors

Кодировщик изображений DINOv3, 1,57 ГБ. Поместите в `ComfyUI/models/clip_vision/`

## Удаление фона: birefnet.safetensors

Маска BiRefNet, 424 МБ. Поместите в `ComfyUI/models/background_removal/`

**Расположение моделей на диске**
    
    
    📂 ComfyUI/
    ├── 📂 models/
    │   ├── 📂 diffusion_models/
    │   │   └── idol_fp16.safetensors
    │   ├── 📂 vae/
    │   │   ├── idol_decoder_fp16.safetensors
    │   │   └── flux2-vae.safetensors
    │   ├── 📂 clip_vision/
    │   │   └── dino_v3_vit_h_bf16.safetensors
    │   └── 📂 background_removal/
    │       └── birefnet.safetensors
    

Веса: [Comfy-Org/Idol](https://huggingface.co/Comfy-Org/Idol) или [зеркало ModelScope](https://modelscope.cn/models/Comfy-Org/Idol). Исходная модель: [speridlabs/idol](https://huggingface.co/speridlabs/idol). Базовая модель: [VAST-AI-Research/TripoSplat](https://github.com/VAST-AI-Research/TripoSplat), [arXiv:2605.16355](https://arxiv.org/abs/2605.16355).

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/tutorials/3d/idol.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/tutorials/3d/idol)

[OmniGen2](https://docs.comfy.org/ru/tutorials/image/omnigen/omnigen2)[UltraTex](https://docs.comfy.org/ru/tutorials/3d/ultratex)
