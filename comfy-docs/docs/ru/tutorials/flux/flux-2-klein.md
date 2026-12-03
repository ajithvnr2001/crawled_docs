---
url: https://docs.comfy.org/ru/tutorials/flux/flux-2-klein/
title: FLUX.2 Klein \u0432 ComfyUI: \u0431\u044b\u0441\u0442\u0440\u044b\u0439 \u0442\u0435\u043a\u0441\u0442 \u0432 \u0438\u0437\u043e\u0431\u0440\u0430\u0436\u0435\u043d\u0438\u0435 \u0438 \u0440\u0435\u0434\u0430\u043a\u0442\u0438\u0440\u043e\u0432\u0430\u043d\u0438\u0435 - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-03T08:49:26.911121+00:00
---

# FLUX.2 Klein в ComfyUI: быстрый текст в изображение и редактирование - ComfyUI

> Source: https://docs.comfy.org/ru/tutorials/flux/flux-2-klein/

## На этой странице

Наверх

  * О FLUX.2 [klein]
  * Рабочие процессы FLUX.2 Klein 4B
    * FLUX.2 [Klein] 4B: текст в изображение
    * Сравнение настроек
    * FLUX.2 [Klein] 4B: редактирование изображений
    * FLUX.2 [Klein] 4B Distilled: редактирование изображения
  * Загрузка моделей FLUX.2 Klein 4B
  * Рабочие процессы FLUX.2 Klein 9B
    * FLUX.2 [Klein] 9B: текст в изображение
    * Сравнение настроек
    * FLUX.2 [Klein] 9B: редактирование изображений
    * FLUX.2 [Klein] 9B Distilled: редактирование изображений
  * Загрузка моделей FLUX.2 Klein 9B



FLUX

# FLUX.2 Klein в ComfyUI: быстрый текст в изображение и редактирование

Копировать страницуКопировать страницу

FLUX.2 Klein 4B в ComfyUI: генерация из текста в изображение и редактирование по референсам. Дистиллированный вариант работает около секунды.

Копировать страницуКопировать страницу

## О FLUX.2 [klein]

FLUX.2 [Klein] - самая быстрая модель семейства FLUX, объединяющая текст в изображение и редактирование изображений в одной компактной архитектуре. Она создана для интерактивных рабочих процессов, мгновенных превью и приложений, критичных к задержке: дистиллированные варианты обеспечивают сквозной вывод примерно за одну секунду, сохраняя высокое качество при редактировании по одному и нескольким референсам. **Основные особенности модели:**

  * Два типа с 4B параметров: Base (недистиллированная) для максимальной гибкости и тонкой настройки; Distilled (4 шага) для решений, где главное - скорость
  * Производительность: дистиллированная ~1.2 с (5090) · 8.4GB VRAM; базовая ~17 с (5090) · 9.2GB VRAM
  * Поддержка редактирования: преобразование стиля, семантические правки, замена и удаление объектов, композиция по нескольким референсам, итеративное редактирование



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

## Рабочие процессы FLUX.2 Klein 4B

### FLUX.2 [Klein] 4B: текст в изображение

![Предпросмотр рабочего процесса FLUX.2 Klein 4B текст в изображение](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/image_flux2_klein_text_to_image-1.webp)

## Запустить в Comfy Cloud

Запустите этот рабочий процесс в Comfy Cloud

## Рабочий процесс текст в изображение 4B

Скачайте рабочий процесс текст в изображение для FLUX.2 Klein 4B.

**Пример результата** ![Пример текст в изображение для FLUX.2 Klein 4B](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/output/image_flux2_klein_text_to_image.png)

#### Сравнение настроек

Сетка ниже показывает один и тот же промпт и seed при разных значениях CFG и разном числе шагов, при этом сэмплер и scheduler зафиксированы как euler и Flux2Scheduler. Изображение в рамке использует настройки шаблона по умолчанию. Читайте по строке, чтобы увидеть, что меняет CFG, и по столбцу, чтобы увидеть, что меняет большее число шагов. ![FLUX.2 Klein 4B при CFG от 1 до 10 и четырёх значениях числа шагов, с euler и Flux2Scheduler. Настройка шаблона по умолчанию выделена рамкой.](https://mintcdn.com/dripart/tStRIs6oUaNlTo1a/images/tutorial/settings-grids/flux2-klein-4b.webp?fit=max&auto=format&n=tStRIs6oUaNlTo1a&q=85&s=82716954b50ca1bc0e94c8f99aecc4ed) Полная сетка в Comfy Hub содержит все комбинации CFG, числа шагов, сэмплера и scheduler. Выберите, какие две настройки расположить по строкам и столбцам, задайте две другие, затем нажмите на изображение, чтобы увидеть его крупнее или сравнить два изображения рядом. Перетащите любое изображение в ComfyUI, чтобы загрузить его рабочий процесс с этими настройками.

## Открыть полную сетку настроек

4,800 изображений этого рабочего процесса в Comfy Hub, один промпт и один seed.

### FLUX.2 [Klein] 4B: редактирование изображений

![Предварительный просмотр базового рабочего процесса редактирования изображений FLUX.2 Klein 4B](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/image_flux2_klein_image_edit_4b_base-1.webp)

## Запустить в Comfy Cloud

Запустить этот рабочий процесс в Comfy Cloud

## 4B Image Edit Base

Скачать рабочий процесс редактирования изображений на базовой модели 4B.

**Входные материалы** Загрузите эти файлы в соответствующие узлы `LoadImage`:

## robed_women.png

Узел `LoadImage` 76 · `robed_women.png`

## pink_tone_chair.png

Узел `LoadImage` 81 · `pink_tone_chair.png`

![robed_women.png](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/input/robed_women.png)![pink_tone_chair.png](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/input/pink_tone_chair.png)

**Пример результата** ![Пример базового рабочего процесса редактирования изображений FLUX.2 Klein 4B](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/thumbnail/image_flux2_klein_image_edit_4b_base.png)

### FLUX.2 [Klein] 4B Distilled: редактирование изображения

![Предпросмотр рабочего процесса редактирования изображения FLUX.2 Klein 4B distilled](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/image_flux2_klein_image_edit_4b_distilled-1.webp)

## Запустить в Comfy Cloud

Запустите этот рабочий процесс в Comfy Cloud

## 4B Image Edit Distilled

Скачайте быстрый рабочий процесс редактирования изображений 4B distilled.

**Входные материалы** Загрузите эти файлы в соответствующие узлы `LoadImage`:

## handbag_white.png

узел `LoadImage` 76 · `handbag_white.png`

## comfy_logo_blue.png

узел `LoadImage` 81 · `comfy_logo_blue.png`

![handbag_white.png](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/input/handbag_white.png)![comfy_logo_blue.png](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/input/comfy_logo_blue.png)

**Пример результата** ![Пример редактирования изображения FLUX.2 Klein 4B distilled](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/output/image_flux2_klein_image_edit_4b_distilled.png)

## Загрузка моделей FLUX.2 Klein 4B

## qwen_3_4b.safetensors

Текстовый энкодер для моделей 4B.

## flux-2-klein-base-4b-fp8.safetensors

Модель диффузии (4B base).

## flux-2-klein-4b-fp8.safetensors

Модель диффузии (4B distilled).

## flux2-vae.safetensors

VAE для моделей 4B.

**Куда сохранить модели 4B**
    
    
    📂 ComfyUI/
    ├── 📂 models/
    │   ├── 📂 text_encoders/
    │   │      └── qwen_3_4b.safetensors
    │   ├── 📂 diffusion_models/
    │   │      ├── flux-2-klein-base-4b-fp8.safetensors
    │   │      └── flux-2-klein-4b-fp8.safetensors
    │   └── 📂 vae/
    │          └── flux2-vae.safetensors
    

## Рабочие процессы FLUX.2 Klein 9B

### FLUX.2 [Klein] 9B: текст в изображение

![Предпросмотр рабочего процесса текст в изображение FLUX.2 Klein 9B](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/image_flux2_text_to_image_9b-1.webp)

## Запустить в Comfy Cloud

Запустите этот рабочий процесс в Comfy Cloud

## Рабочий процесс текст в изображение 9B

Скачайте рабочий процесс текст в изображение для FLUX.2 Klein 9B.

**Пример результата** ![Пример текст в изображение FLUX.2 Klein 9B](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/output/image_flux2_text_to_image_9b.png)

#### Сравнение настроек

На сетке ниже показаны один и тот же промпт и seed при разных значениях CFG и разном числе шагов, а сэмплер и scheduler зафиксированы на euler и Flux2Scheduler. Изображение в рамке использует настройки шаблона по умолчанию. Читайте по строке, чтобы увидеть, что меняет CFG, и по столбцу, чтобы увидеть, что меняет большее число шагов. ![FLUX.2 Klein 9B при CFG от 1 до 10 и четырёх значениях числа шагов, с euler и Flux2Scheduler. Настройки шаблона по умолчанию обведены рамкой.](https://mintcdn.com/dripart/tStRIs6oUaNlTo1a/images/tutorial/settings-grids/flux2-klein-9b.webp?fit=max&auto=format&n=tStRIs6oUaNlTo1a&q=85&s=cfc4c05bc9c53f93ceb2811fa3fcfe46) Полная сетка на Comfy Hub содержит все комбинации CFG, числа шагов, сэмплера и scheduler. Выберите, какие две настройки расположить по строкам и столбцам, задайте две другие, затем нажмите на изображение, чтобы рассмотреть его крупнее или сравнить два изображения рядом. Перетащите любое изображение в ComfyUI, чтобы загрузить его рабочий процесс с этими настройками.

## Открыть полную сетку настроек

4,800 изображений этого рабочего процесса на Comfy Hub, один промпт и seed.

### FLUX.2 [Klein] 9B: редактирование изображений

![Превью базового рабочего процесса редактирования изображений FLUX.2 Klein 9B](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/image_flux2_klein_image_edit_9b_base-1.webp)

## Run on Comfy Cloud

Запустить этот рабочий процесс в Comfy Cloud

## 9B Image Edit Base

Скачать рабочий процесс редактирования изображений с использованием базовой модели 9B.

**Входные материалы** Загрузите эти файлы в соответствующие узлы `LoadImage`:

## car_interior_white.jpeg

Узел `LoadImage` 76 · `car_interior_white.jpeg`

## comfy_logo_blue.png

Узел `LoadImage` 81 · `comfy_logo_blue.png`

![car_interior_white.jpeg](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/input/car_interior_white.jpeg)![comfy_logo_blue.png](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/input/comfy_logo_blue.png)

**Пример результата** ![Пример редактирования изображения базовой моделью FLUX.2 Klein 9B](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/thumbnail/image_flux2_klein_image_edit_9b_base.png)

### FLUX.2 [Klein] 9B Distilled: редактирование изображений

![Предпросмотр рабочего процесса редактирования изображений FLUX.2 Klein 9B distilled](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/image_flux2_klein_image_edit_9b_distilled-1.webp)

## Запустить в Comfy Cloud

Запустите этот рабочий процесс в Comfy Cloud

## 9B Image Edit Distilled

Скачайте быстрый рабочий процесс редактирования изображений 9B distilled.

**Входные материалы** Загрузите эти файлы в соответствующие узлы `LoadImage`:

## bold_outfit_woman.jpeg

Узел `LoadImage` 76 · `bold_outfit_woman.jpeg`

## handbag_white.png

Узел `LoadImage` 121 · `handbag_white.png`

![bold_outfit_woman.jpeg](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/input/bold_outfit_woman.jpeg)![handbag_white.png](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/input/handbag_white.png)

**Пример результата** ![Пример редактирования изображения FLUX.2 Klein 9B distilled](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/output/image_flux2_klein_image_edit_9b_distilled.png)

## Загрузка моделей FLUX.2 Klein 9B

Для моделей диффузии откройте репозиторий BFL, примите соглашение и только после этого скачивайте модели.

## flux-2-klein-base-9b-fp8.safetensors

Модель диффузии (9B base).

## flux-2-klein-9b-fp8.safetensors

Модель диффузии (9B distilled).

## qwen_3_8b_fp8mixed.safetensors

Текстовый энкодер для моделей 9B.

## flux2-vae.safetensors

VAE для моделей 9B.

**Куда сохранить модели 9B**
    
    
    📂 ComfyUI/
    ├── 📂 models/
    │   ├── 📂 diffusion_models/
    │   │      ├── flux-2-klein-9b-fp8.safetensors
    │   │      └── flux-2-klein-base-9b-fp8.safetensors
    │   ├── 📂 text_encoders/
    │   │      └── qwen_3_8b_fp8mixed.safetensors
    │   └── 📂 vae/
    │          └── flux2-vae.safetensors
    

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/tutorials/flux/flux-2-klein.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/tutorials/flux/flux-2-klein)

[FLUX.2 Dev](https://docs.comfy.org/ru/tutorials/flux/flux-2-dev)[FLUX.1 Krea Dev](https://docs.comfy.org/ru/tutorials/flux/flux1-krea-dev)
