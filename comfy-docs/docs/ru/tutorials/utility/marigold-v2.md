---
url: https://docs.comfy.org/ru/tutorials/utility/marigold-v2/
title: Marigold V2 \u0432 ComfyUI: \u043a\u0430\u0440\u0442\u044b \u0433\u043b\u0443\u0431\u0438\u043d\u044b, \u043d\u043e\u0440\u043c\u0430\u043b\u0435\u0439 \u0438 \u0430\u043b\u044c\u0431\u0435\u0434\u043e - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-03T08:49:42.448927+00:00
---

# Marigold V2 в ComfyUI: карты глубины, нормалей и альбедо - ComfyUI

> Source: https://docs.comfy.org/ru/tutorials/utility/marigold-v2/

## На этой странице

Наверх

  * Установка модели
  * Оценка глубины
    * 1\. Порядок запуска
    * 2\. Загрузка моделей
  * Оценка карты нормалей
    * 1\. Порядок запуска
    * 2\. Загрузка моделей
  * Оценка альбедо
    * 1\. Порядок запуска
    * 2\. Загрузка моделей
  * Узел постобработки Marigold V2



Глубина и 3D

# Marigold V2 в ComfyUI: карты глубины, нормалей и альбедо

Копировать страницуКопировать страницу

Оценивайте глубину, нормали и альбедо по одному изображению в ComfyUI с Marigold V2: diffusion-трансформеры на базе Qwen-Image Edit с отдельными LoRA.

Копировать страницуКопировать страницу

Marigold V2 представляет собой семейство моделей монокулярной оценки от Huawei Bayer Lab. Эти модели адаптируют diffusion transformer (Qwen-Image Edit 2509) для оценки геометрии и intrinsic-свойств изображения. По одному RGB-изображению модели предсказывают карту глубины, нормали поверхности или альбедо, продолжая оригинальный Marigold (CVPR 2024), в котором для той же задачи была адаптирована Stable Diffusion. Модели V2 поставляются как LoRA поверх общей базовой diffusion-модели, поэтому каждая загрузка остаётся небольшой, а структура рабочего процесса одинаковой для всех трёх задач. По сравнению с классическими сетями оценки глубины подход на основе diffusion даёт чёткие предсказания, учитывающие границы, и обобщается на изображения из произвольных предметных областей без дообучения. Типичные применения: управление по карте глубины для генерации изображений и видео, конвейеры реконструкции 3D-сцен, переосвещение и редактирование материалов на основе оценённого альбедо. Marigold V2 поддерживается в ComfyUI нативно. Перед началом работы обновите [ComfyUI](https://github.com/comfyanonymous/ComfyUI) до последней версии.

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

## Установка модели

Каждый рабочий процесс использует четыре файла: общую базовую диффузионную модель, а также LoRA, VAE и embedding условия для конкретной задачи. Все три задачи используют разные файлы LoRA, VAE и embedding условия, поэтому в каждом разделе рабочего процесса ниже указаны ссылки на нужные файлы. Базовая диффузионная модель является общей для всех трёх рабочих процессов:

## Диффузионная модель

qwen_image_edit_2509_int8_convrot.safetensors → ComfyUI/models/diffusion_models/

Если вы планируете запускать все три задачи, скачайте LoRA, VAE и embedding условия для каждой задачи из разделов рабочих процессов и сохраните их так, как показано в каждом разделе.

## Оценка глубины

Постройте карту глубины по одному изображению. Декодированное предсказание нормализуется так, чтобы близкие поверхности выглядели светлыми. ![Предпросмотр рабочего процесса оценки глубины Marigold V2](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/image_marigold_v2_depth_estimation-1.webp)

## Запустить в Comfy Cloud

Открыть в Comfy Cloud

## Скачать рабочий процесс

Скачайте JSON или найдите «Depth Estimation: Marigold V2» в библиотеке шаблонов

**Входные материалы** Загрузите этот файл в соответствующий узел `LoadImage`:

## ev_suv_gold_desert_pavilion.png

`LoadImage` node · `ev_suv_gold_desert_pavilion.png`

### 1\. Порядок запуска

  1. Загрузите входное изображение в узел `LoadImage`
  2. Поставьте рабочий процесс в очередь: базовая модель работает с LoRA глубины, а узел Marigold V2 Post-Process нормализует декодированное предсказание
  3. Сохраните или просмотрите полученную карту глубины



### 2\. Загрузка моделей

## Depth LoRA

marigold_v2_depth_log_stage2.safetensors → ComfyUI/models/loras/

## Depth VAE

marigold_v2_depth_log_stage2_vae.safetensors → ComfyUI/models/vae/

## Depth conditioning embedding

marigold_v2_depth_conditioning.safetensors → ComfyUI/models/embeddings/
    
    
    📂 ComfyUI/
    ├── 📂 models/
    │   ├── 📂 loras/
    │   │   └── marigold_v2_depth_log_stage2.safetensors
    │   ├── 📂 vae/
    │   │   └── marigold_v2_depth_log_stage2_vae.safetensors
    │   └── 📂 embeddings/
    │       └── marigold_v2_depth_conditioning.safetensors
    

## Оценка карты нормалей

Постройте попиксельные нормали поверхности по одному изображению. Результат сопоставляет каждому пикселю направление поверхности, что полезно для переосвещения и анализа геометрии. ![Предпросмотр рабочего процесса оценки нормалей поверхности Marigold V2](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/image_marigold_v2_surface_normal_estimation-1.webp)

## Запустить в Comfy Cloud

Открыть в Comfy Cloud

## Скачать рабочий процесс

Скачайте JSON или найдите «Surface Normal Estimation: Marigold V2» в библиотеке шаблонов

**Входные материалы** Загрузите этот файл в соответствующий узел `LoadImage`:

## greek_statue_orange_cloth.png

`LoadImage` node · `greek_statue_orange_cloth.png`

### 1\. Порядок запуска

  1. Загрузите входное изображение в узел `LoadImage`
  2. Поставьте рабочий процесс в очередь с загруженной LoRA нормалей
  3. Сохраните или просмотрите полученную карту нормалей



### 2\. Загрузка моделей

## Normals LoRA

marigold_v2_normals.safetensors → ComfyUI/models/loras/

## Normals VAE

marigold_v2_normals_vae.safetensors → ComfyUI/models/vae/

## Normals conditioning embedding

marigold_v2_normals_conditioning.safetensors → ComfyUI/models/embeddings/
    
    
    📂 ComfyUI/
    ├── 📂 models/
    │   ├── 📂 loras/
    │   │   └── marigold_v2_normals.safetensors
    │   ├── 📂 vae/
    │   │   └── marigold_v2_normals_vae.safetensors
    │   └── 📂 embeddings/
    │       └── marigold_v2_normals_conditioning.safetensors
    

## Оценка альбедо

Постройте альбедо (собственный цвет) по одному изображению, отделив цвет материала от освещения и затенения. Результат переводится в sRGB узлом Marigold V2 Post-Process. ![Предпросмотр рабочего процесса оценки альбедо Marigold V2](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/image_marigold_v2_albedo_estimation-1.webp)

## Запустить в Comfy Cloud

Открыть в Comfy Cloud

## Скачать рабочий процесс

Скачайте JSON или найдите «Albedo Estimation: Marigold V2» в библиотеке шаблонов

**Входные материалы** Загрузите этот файл в соответствующий узел `LoadImage`:

## flower_with_texture.png

`LoadImage` node · `flower_with_texture.png`

### 1\. Порядок запуска

  1. Загрузите входное изображение в узел `LoadImage`
  2. Поставьте рабочий процесс в очередь с загруженной LoRA альбедо
  3. Сохраните или просмотрите полученное изображение альбедо



### 2\. Загрузка моделей

## Albedo LoRA

marigold_v2_albedo.safetensors → ComfyUI/models/loras/

## Albedo VAE

marigold_v2_albedo_vae.safetensors → ComfyUI/models/vae/

## Albedo conditioning embedding

marigold_v2_albedo_conditioning.safetensors → ComfyUI/models/embeddings/
    
    
    📂 ComfyUI/
    ├── 📂 models/
    │   ├── 📂 loras/
    │   │   └── marigold_v2_albedo.safetensors
    │   ├── 📂 vae/
    │   │   └── marigold_v2_albedo_vae.safetensors
    │   └── 📂 embeddings/
    │       └── marigold_v2_albedo_conditioning.safetensors
    

## Узел постобработки Marigold V2

Каждый рабочий процесс завершается узлом **Marigold V2 Post-Process** , который превращает сырое декодированное предсказание в изображение для просмотра. Значение параметра **prediction** должно соответствовать задаче:

  * **depth** : нормализует предсказание так, чтобы близкие поверхности были светлыми
  * **normals** : преобразует сырые значения в единичные нормали поверхности
  * **albedo** : преобразует предсказание в sRGB



Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/tutorials/utility/marigold-v2.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/tutorials/utility/marigold-v2)

[Детекция поз SDPose](https://docs.comfy.org/ru/tutorials/utility/pose-detection-sdpose)[Depth Anything 3](https://docs.comfy.org/ru/tutorials/utility/depth-anything-3)
