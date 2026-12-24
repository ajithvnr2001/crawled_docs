---
url: https://docs.comfy.org/ru/tutorials/3d/comfy-tatami/
title: Comfy Tatami \u0432 ComfyUI: 5 PBR-\u043a\u0430\u0440\u0442 \u0438\u0437 \u0438\u0437\u043e\u0431\u0440\u0430\u0436\u0435\u043d\u0438\u044f \u0438 \u0442\u0435\u043a\u0441\u0442\u0430 - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-24T14:43:47.714729+00:00
---

# Comfy Tatami в ComfyUI: 5 PBR-карт из изображения и текста - ComfyUI

> Source: https://docs.comfy.org/ru/tutorials/3d/comfy-tatami/

## На этой странице

Наверх

  * Основные возможности
    * Comfy Tatami: Image to Material
    * Comfy Tatami: Text to Material



3D

# Comfy Tatami в ComfyUI: 5 PBR-карт из изображения и текста

Копировать страницуКопировать страницу

Comfy Tatami превращает фото текстуры или промпт в пять PBR-карт: basecolor, normal, height, roughness и ambient occlusion. Пять LoRA на Qwen-Image-Edit-2509.

Копировать страницуКопировать страницу

**Comfy Tatami** превращает текстуру поверхности в пять карт, необходимых PBR-материалу: basecolor, normal, height, roughness и ambient occlusion. Это набор из пяти LoRA для Qwen-Image-Edit-2509, по одной LoRA на каждую карту; каждая дообучена из LoRA Marigold v2 своей базовой задачи. Набор работает локально в ComfyUI. Его используют два шаблона. Image to Material берёт готовое изображение текстуры. Text to Material сначала создаёт текстуру: MiniMax H3 Image генерирует по вашему промпту бесшовную поверхность размером 2048 px, а Comfy Tatami превращает её в карты.

## Основные возможности

  * **Пять карт за один запуск** : basecolor, normal, height, roughness и ambient occlusion, каждая сохраняется отдельным PNG
  * **Одна LoRA на карту** : для каждой карты своя LoRA, которая использует те же conditioning embedding и VAE Marigold v2, что и её базовая задача
  * **Встроенный бесшовный тайлинг** : шаблоны делают карты тайловыми прямо при генерации, а тайлинг можно отключить, если текстура не должна повторяться
  * **Обучение на фрагментах вида сверху** : фрагменты 1024 px из рендеров материалов 2048 px, снятых строго сверху, поэтому плоские равномерно освещённые квадратные текстуры в этом диапазоне подходят лучше всего
  * **Карты сразу подключаются к шейдеру** : basecolor и normal как 8-битный PNG, height как 16-битная градация серого, roughness и ambient occlusion как 8-битная градация серого
  * **Два способа начать** : готовое изображение текстуры или промпт, по которому сначала генерируется бесшовная текстура

**Лицензия** : Comfy Tatami распространяется под Apache 2.0, как и чекпойнт Qwen-Image-Edit-2509, на котором он работает. Шаблон Text to Material также загружает MiniMax H3 Image и его текстовый энкодер Qwen3-VL, на которые распространяются лицензии сообщества MiniMax H3. **Откуда берутся веса** : в [Comfy-Org/Comfy-Tatami](https://huggingface.co/Comfy-Org/Comfy-Tatami) лежат пять LoRA, embedding и VAE Marigold v2, а также пересобранный чекпойнт Qwen-Image-Edit-2509. База Marigold V2: [huawei-bayerlab/marigold-v2-0](https://huggingface.co/huawei-bayerlab/marigold-v2-0). Веса для Text to Material находятся в [Comfy-Org/MiniMax-H3-Image](https://huggingface.co/Comfy-Org/MiniMax-H3-Image) и [Comfy-Org/MiniMax-H3](https://huggingface.co/Comfy-Org/MiniMax-H3).

### Comfy Tatami: Image to Material

Одно изображение текстуры на входе, пять PBR-карт на выходе. ![Слоистый песчаник: материал, сгенерированный из входной текстуры шаблона и показанный на сфере предпросмотра](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/image_tatami_i2mat-1.webp) ![Тот же материал в виде слайдов, где на каждой сфере показана одна из сгенерированных карт](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/image_tatami_i2mat-2.webp)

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

## Запустить в Comfy Cloud

Открыть в Comfy Cloud

## Скачать рабочий процесс

Скачайте JSON или найдите “Comfy Tatami: Image to Material” в библиотеке шаблонов

**Входные материалы** Загрузите плоскую, снятую строго сверху и равномерно освещённую поверхность в узел `LoadImage`:

## Входное изображение: stratified_sandstone.png

Квадратная текстура вида сверху. При открытии шаблона из библиотеки шаблонов она загружается автоматически; если вы импортируете скачанный JSON, скачайте файл и выберите его в узле Load Image.

**Запуск** : квадратные текстуры примерно от 1024 до 2048 px, снятые строго сверху, лучше всего соответствуют обучающим данным. Узлы тайлинга по умолчанию включены для текстуры, которая повторяется; установите для них значение false для изображения, которое не повторяется, чтобы его противоположные края не смешивались друг с другом. Карты записываются в `ComfyUI/output/` с префиксами `tatami_basecolor`, `tatami_normal`, `tatami_height`, `tatami_roughness` и `tatami_ao`. Требуется ComfyUI **0.49.0** или новее. **Модели**

## Диффузионная модель: qwen_image_edit_2509_int8_convrot.safetensors

Qwen-Image-Edit-2509, INT8, 20.5 GB. Поместите в `ComfyUI/models/diffusion_models/`

## LoRA: comfy_tatami_basecolor.safetensors

Карта basecolor, 1.7 GB. Поместите в `ComfyUI/models/loras/`

## LoRA: comfy_tatami_normal.safetensors

Карта normal, 1.7 GB. Поместите в `ComfyUI/models/loras/`

## LoRA: comfy_tatami_height.safetensors

Карта height, 1.7 GB. Поместите в `ComfyUI/models/loras/`

## LoRA: comfy_tatami_roughness.safetensors

Карта roughness, 1.7 GB. Поместите в `ComfyUI/models/loras/`

## LoRA: comfy_tatami_ao.safetensors

Карта ambient occlusion, 1.7 GB. Поместите в `ComfyUI/models/loras/`

## Embedding: marigold_v2_albedo_conditioning.safetensors

Conditionig albedo Marigold v2, 2.5 MB. Поместите в `ComfyUI/models/embeddings/`

## Embedding: marigold_v2_depth_conditioning.safetensors

Условие глубины Marigold v2, 2.3 MB. Поместите в `ComfyUI/models/embeddings/`

## Embedding: marigold_v2_normals_conditioning.safetensors

Условие нормалей Marigold v2, 2.4 MB. Поместите в `ComfyUI/models/embeddings/`

## VAE: marigold_v2_albedo_vae.safetensors

VAE albedo для basecolor и roughness, 254 MB. Поместите в `ComfyUI/models/vae/`

## VAE: marigold_v2_depth_log_stage2_vae.safetensors

VAE глубины для height и ambient occlusion, 254 MB. Поместите в `ComfyUI/models/vae/`

## VAE: marigold_v2_normals_vae.safetensors

VAE нормалей для карты normal, 254 MB. Поместите в `ComfyUI/models/vae/`

**Расположение моделей**
    
    
    📂 ComfyUI/
    └── 📂 models/
        ├── 📂 diffusion_models/
        │   └── qwen_image_edit_2509_int8_convrot.safetensors
        ├── 📂 loras/
        │   ├── comfy_tatami_ao.safetensors
        │   ├── comfy_tatami_basecolor.safetensors
        │   ├── comfy_tatami_height.safetensors
        │   ├── comfy_tatami_normal.safetensors
        │   └── comfy_tatami_roughness.safetensors
        ├── 📂 embeddings/
        │   ├── marigold_v2_albedo_conditioning.safetensors
        │   ├── marigold_v2_depth_conditioning.safetensors
        │   └── marigold_v2_normals_conditioning.safetensors
        └── 📂 vae/
            ├── marigold_v2_albedo_vae.safetensors
            ├── marigold_v2_depth_log_stage2_vae.safetensors
            └── marigold_v2_normals_vae.safetensors
    

### Comfy Tatami: Text to Material

Напишите промпт, получите бесшовную текстуру, а затем те же пять PBR-карт из неё. ![Лесная подстилка: материал, сгенерированный по текстовому промпту и показанный на сфере предпросмотра](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/image_tatami_t2mat-1.webp)

## Запустить в Comfy Cloud

Открыть в Comfy Cloud

## Скачать рабочий процесс

Скачайте JSON или найдите “Comfy Tatami: Text to Material” в библиотеке шаблонов

**Запуск** : опишите поверхность, видимую строго сверху, в промпте узла **MiniMax H3 Image Conditioning**. Входящий в шаблон промпт начинается с «Seamless tileable texture, flat top-down orthographic view of», затем идут инструкции по материалу, освещению и перспективе, и именно это начало делает сгенерированную поверхность пригодной для тайлинга. Сид сэмплера зафиксирован, поэтому измените его, чтобы получить другой вариант того же промпта. Узел **Offset Image** смещает текстуру на половину её ширины и высоты, чтобы вы могли проверить стыковку краёв; он необязателен. Текстура сохраняется как `texture_image`, а для пяти карт используются те же префиксы, что и в шаблоне Image to Material. Требуется ComfyUI **0.49.0** или новее. **Модели** Этому шаблону нужен набор Tatami из раздела выше и ещё три файла для шага генерации текстуры. Файлы размещаются в те же папки.

## Диффузионная модель: minimax_h3_image_pruned_int8_convrot.safetensors

MiniMax H3 Image, INT8, 21 GB. Поместите в `ComfyUI/models/diffusion_models/`

## Текстовый энкодер: qwen3vl_32b_minimax_h3_int8_convrot.safetensors

Текстовый энкодер Qwen3-VL для MiniMax H3, 27.1 GB. Поместите в `ComfyUI/models/text_encoders/`

## VAE: minimax_h3_image_vae_fp16.safetensors

VAE для MiniMax H3 Image, 1.17 GB. Поместите в `ComfyUI/models/vae/`

Последнее изменение 24 декабря 2026 г.

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/tutorials/3d/comfy-tatami.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/tutorials/3d/comfy-tatami)

[Direct3D-V3](https://docs.comfy.org/ru/tutorials/3d/direct3d-v3)[Seed3D 3.0](https://docs.comfy.org/ru/tutorials/3d/seed3d-3-0)
