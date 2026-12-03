---
url: https://docs.comfy.org/ru/tutorials/3d/pixal3d/
title: Pixal3D \u0432 ComfyUI: \u0441\u043e\u0437\u0434\u0430\u043d\u0438\u0435 PBR 3D-\u043c\u043e\u0434\u0435\u043b\u0435\u0439 \u0438\u0437 \u043e\u0434\u043d\u043e\u0433\u043e \u0438\u0437\u043e\u0431\u0440\u0430\u0436\u0435\u043d\u0438\u044f - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-03T08:49:24.612701+00:00
---

# Pixal3D в ComfyUI: создание PBR 3D-моделей из одного изображения - ComfyUI

> Source: https://docs.comfy.org/ru/tutorials/3d/pixal3d/

## На этой странице

Наверх

  * Pixal3D: из изображения в 3D-модель
  * Pixal3D: из нескольких ракурсов в 3D
  * Как это работает
  * Запустить рабочий процесс
  * Загрузка моделей
    * Расположение моделей



3D

# Pixal3D в ComfyUI: создание PBR 3D-моделей из одного изображения

Копировать страницуКопировать страницу

Создайте текстурированную 3D-модель из одного изображения в ComfyUI с Pixal3D от Tencent ARC: модель image-to-3D с полными PBR-материалами.

Копировать страницуКопировать страницу

**Pixal3D** : открытая модель image-to-3D от Tencent ARC, представленная на SIGGRAPH 2026. Она превращает одно изображение в 3D-ассет высокой детализации с полным набором PBR-материалов. Большинство генераторов, изначально работающих с 3D, синтезируют формы в каноническом пространстве и передают подсказки из изображения через внимание, из-за чего соответствия между пикселями и 3D остаются неоднозначными. Pixal3D вместо этого использует генерацию с выравниванием по пикселям: прямое соответствие между пикселями и 3D устанавливается через обратное проецирование, поэтому передняя часть сгенерированной модели совпадает с исходным изображением 1:1, без искажённых или смещённых текстур.

### Pixal3D: из изображения в 3D-модель

Загрузите одно изображение. Сгенерируйте 3D-модель высокой детализации с полными PBR-текстурами, согласованную с входным ракурсом. Этот рабочий процесс также включает пайплайн TRELLIS.2. Узел `Boolean (Switch to Trellis2)` по умолчанию имеет значение `false`, что запускает пайплайн Pixal3D и автоматически загружает модель Pixal3D. ![Предпросмотр рабочего процесса Pixal3D](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/3d_pixal3d_trellis2_image_to_model-1.webp)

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

Мгновенно запустите этот рабочий процесс в Comfy Cloud

## Скачать рабочий процесс

Скачайте JSON или найдите “Pixal3D & TRELLIS.2: Image to Model” в библиотеке шаблонов

**Входные материалы** Загрузите этот файл в узел `LoadImage`:

## viking_wolf_rune_axe.png

Узел `LoadImage` 122 · `viking_wolf_rune_axe.png`

![Входное изображение](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/input/viking_wolf_rune_axe.png)

### Pixal3D: из нескольких ракурсов в 3D

Сгенерируйте 3D-модель по листу с оборотами персонажа (виды спереди, сбоку и сзади на одном изображении). Модель для нескольких ракурсов использует дополнительные точки обзора, чтобы восстановить геометрию, недоступную пайплайну с одним изображением, что даёт более точные профили сбоку и сзади. Используйте шаблон `Character Turnaround Sheet Generator` в библиотеке шаблонов, чтобы создать лист с оборотами с помощью Nano Banana 2, или подготовьте собственное изображение с несколькими ракурсами, в котором объект отделён от фона. ![Предпросмотр рабочего процесса Pixal3D Multi Views](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/3d_pixal3d_multi_views-1.webp)

## Запустить в Comfy Cloud

Мгновенно запустите этот рабочий процесс в Comfy Cloud

## Скачать рабочий процесс

Скачайте JSON или найдите “Pixal3D: Multi Views to 3D” в библиотеке шаблонов

**Входные материалы** Загрузите этот файл в узел `LoadImage`:

## character_turnaround_4view_sheet.png

Узел `LoadImage` 364 · `character_turnaround_4view_sheet.png`

В рабочем процессе используются перечисленные ниже модели. Скачайте их и поместите в соответствующие подкаталоги `models/`:

## Pixal3D Multiview UNet

pixal3d_multiview_int8_convrot.safetensors → ComfyUI/models/diffusion_models/

## Shape VAE

trellis_2_shape_vae_bf16.safetensors → ComfyUI/models/vae/

## Texture VAE

trellis_2_texture_vae_bf16.safetensors → ComfyUI/models/vae/

## DINOv3 CLIP vision

dino_v3_L_naf_fp32.safetensors → ComfyUI/models/clip_vision/

## BiRefNet: удаление фона

birefnet.safetensors → ComfyUI/models/background_removal/

## Как это работает

Pixal3D сочетает генерацию с учётом камеры и попиксельным выравниванием с полным конвейером постобработки сетки:

  1. **Удаление фона** : BiRefNet удаляет фон на входном изображении, а рабочий процесс обрезает объект по центру холста. Переключатель позволяет пропустить удаление фона
  2. **Оценка камеры** : MoGe оценивает геометрию и угол обзора камеры по изображению. Угол обзора задаёт условие с попиксельным выравниванием
  3. **Генерация структуры** : разреженный латент структуры сэмплируется и декодируется в воксели, затем преобразуется в черновую сетку
  4. **Уточнение формы** : этап формы и этап апскейлинга уточняют сетку до целевого разрешения (1536)
  5. **Генерация текстуры** : этап диффузии текстуры создаёт воксели PBR-материала (базовый цвет, металличность, шероховатость)
  6. **Постобработка** : DC-ремешинг, QEM-децимация, UV-развёртка и запекание карт базового цвета, нормалей и ambient occlusion в итоговую текстурированную сетку



## Запустить рабочий процесс

  1. **Загрузите изображение** : используйте узел `LoadImage`, чтобы загрузить одно изображение объекта.
  2. **Поставьте рабочий процесс в очередь** : нажмите Ctrl (Cmd в macOS) + Enter.
  3. **Дождитесь выполнения pipeline** : этапы структуры, формы и текстуры выполняются последовательно, после чего запускается постобработка.
  4. **Просмотрите результат** : проверьте сетку в узле `Preview3DAdvanced`. 3D-модель сохраняется в `ComfyUI/output/3d/ComfyUI/`.



## Загрузка моделей

Скачайте модели, которые использует этот рабочий процесс. Нужны оба чекпойнта диффузии: переключатель выбирает, какой из них запускать. Поместите файлы в соответствующие подпапки `models/`.

## Pixal3D UNet

pixal3d_int8_convrot.safetensors: модель диффузии Pixal3D, загружается по умолчанию

## TRELLIS.2 UNet

trellis_2_int8_convrot.safetensors: модель диффузии TRELLIS.2, загружается, когда переключатель установлен в `true`

## Shape VAE

trellis_2_shape_vae_bf16.safetensors: VAE для декодирования структуры и формы

## Texture VAE

trellis_2_texture_vae_bf16.safetensors: VAE для декодирования текстуры

## DINOv3 CLIP vision

dino_v3_L_naf_fp32.safetensors: CLIP vision-энкодер для обусловливания по изображению

## MoGe geometry

moge_2_vitl_normal_fp16.safetensors: оценка глубины и камеры для пиксельно-выровненного обусловливания

## BiRefNet для удаления фона

birefnet.safetensors: модель удаления фона для предобработки

### Расположение моделей
    
    
    📂 ComfyUI/
    ├── 📂 models/
    │   ├── 📂 diffusion_models/
    │   │      ├── pixal3d_int8_convrot.safetensors
    │   │      └── trellis_2_int8_convrot.safetensors
    │   ├── 📂 vae/
    │   │      ├── trellis_2_shape_vae_bf16.safetensors
    │   │      └── trellis_2_texture_vae_bf16.safetensors
    │   ├── 📂 clip_vision/
    │   │      └── dino_v3_L_naf_fp32.safetensors
    │   ├── 📂 geometry_estimation/
    │   │      └── moge_2_vitl_normal_fp16.safetensors
    │   └── 📂 background_removal/
    │          └── birefnet.safetensors
    

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/tutorials/3d/pixal3d.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/tutorials/3d/pixal3d)

[UltraTex](https://docs.comfy.org/ru/tutorials/3d/ultratex)[TRELLIS.2](https://docs.comfy.org/ru/tutorials/3d/trellis2)
