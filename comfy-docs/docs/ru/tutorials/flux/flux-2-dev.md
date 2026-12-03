---
url: https://docs.comfy.org/ru/tutorials/flux/flux-2-dev/
title: FLUX.2 Dev \u0432 ComfyUI: \u0442\u0435\u043a\u0441\u0442 \u0432 \u0438\u0437\u043e\u0431\u0440\u0430\u0436\u0435\u043d\u0438\u0435 \u0438 \u043c\u043e\u043a\u0430\u043f\u044b \u043f\u0440\u043e\u0434\u0443\u043a\u0442\u043e\u0432 - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-03T08:49:26.756736+00:00
---

# FLUX.2 Dev в ComfyUI: текст в изображение и мокапы продуктов - ComfyUI

> Source: https://docs.comfy.org/ru/tutorials/flux/flux-2-dev/

## На этой странице

Наверх

  * О FLUX.2
  * FLUX.2 Dev
  * FLUX.2 Dev: текст в изображение
    * Сравнить настройки
  * Создать мокап продукта
  * Ссылки на модели



FLUX

# FLUX.2 Dev в ComfyUI: текст в изображение и мокапы продуктов

Копировать страницуКопировать страницу

Запустите FLUX.2 Dev в ComfyUI: фотореалистичные изображения до 4 МП, согласованность по нескольким референсам, читаемый текст и мокапы продуктов.

Копировать страницуКопировать страницу

## О FLUX.2

[FLUX.2](https://bfl.ai/blog/flux-2) это модель изображений нового поколения от [Black Forest Labs](https://blackforestlabs.ai/), которая выдаёт фотореалистичный результат разрешением до 4 МП с заметно лучшей проработкой освещения, кожи, тканей и кистей рук. Она добавляет надёжную согласованность по нескольким референсам (до 10 изображений), повышенную точность редактирования, улучшенное визуальное понимание и рендеринг текста профессионального уровня. **Ключевые особенности:**

  * **Согласованность по нескольким референсам:** надёжно сохраняет идентичность, геометрию продукта, текстуры, материалы, гардероб и композиционный замысел в серии результатов
  * **Фотореализм высокого разрешения:** создаёт изображения до 4 МП с реалистичным поведением освещения, пространственным мышлением и физически корректной детализацией
  * **Управление профессионального уровня:** точный контроль позы, фирменные цвета с точностью до hex-кода, любое соотношение сторон и структурированные промпты для программных рабочих процессов
  * **Пригодный рендеринг текста:** создаёт чистый, читаемый текст на экранах интерфейса, в инфографике и многоязычном контенте

**Доступные модели:**

  * **FLUX.2 Dev:** модель с открытым исходным кодом (используется в этом руководстве)
  * **FLUX.2 Pro:** версия API от Black Forest Labs



В этом рабочем процессе используются квантованные веса. Оригинальный репозиторий FLUX.2 доступен [здесь](https://huggingface.co/black-forest-labs/FLUX.2-dev/).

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

## FLUX.2 Dev

Генерируйте фотореалистичные изображения с сохранением согласованности между несколькими референсами и профессиональным рендерингом текста. ![Предпросмотр рабочего процесса FLUX.2 Dev](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/image_flux2-1.webp)

## Запустить в Comfy Cloud

Откройте этот рабочий процесс напрямую в Comfy Cloud

## Скачать рабочий процесс

Скачайте JSON-файл рабочего процесса для локального использования

**Входные материалы** Загрузите этот файл в узел `LoadImage` **46** :

## Входное изображение для FLUX.2 Dev

Узел `LoadImage` 46 · `image_flux2_input_image.png`

![Входное изображение для FLUX.2 Dev](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/input/image_flux2_input_image.png)![Пример результата FLUX.2 Dev](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/output/image_flux2.png)

## FLUX.2 Dev: текст в изображение

Текст в изображение с улучшенным освещением, материалами и реалистичными деталями. Входные изображения не требуются. ![Предпросмотр рабочего процесса FLUX.2 Dev текст в изображение](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/image_flux2_text_to_image-1.webp)

## Запустить в Comfy Cloud

Откройте этот рабочий процесс прямо в Comfy Cloud

## Скачать рабочий процесс

Скачайте JSON-файл рабочего процесса для локального использования

**Пример результата** ![Пример текста в изображение с FLUX.2 Dev](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/output/image_flux2_text_to_image.png)

### Сравнить настройки

На сетке ниже показаны один и тот же промпт и seed при разных значениях guidance и разном числе шагов, при этом сэмплер и scheduler зафиксированы как euler и Flux2Scheduler. Обведённое изображение соответствует настройкам шаблона по умолчанию. Читайте по строке, чтобы увидеть, что меняет guidance, и по столбцу, чтобы увидеть, что меняет большее число шагов. ![FLUX.2 Dev при guidance от 1 до 10 и четырёх значениях числа шагов, с euler и Flux2Scheduler. Настройки шаблона по умолчанию обведены.](https://mintcdn.com/dripart/tStRIs6oUaNlTo1a/images/tutorial/settings-grids/flux2-dev.webp?fit=max&auto=format&n=tStRIs6oUaNlTo1a&q=85&s=db377234fffb882a8681c3ca82be2fac) Полная сетка на Comfy Hub содержит все комбинации guidance, числа шагов, сэмплера и scheduler. Выберите, какие две настройки разложить по строкам и столбцам, задайте две другие, затем нажмите на изображение, чтобы увеличить его или сравнить два изображения рядом. Перетащите любое изображение в ComfyUI, чтобы загрузить его рабочий процесс с этими настройками.

## Открыть полную сетку настроек

4,800 изображений этого рабочего процесса на Comfy Hub, один промпт и один seed.

## Создать мокап продукта

Создавайте мокапы продуктов, применяя дизайнерские паттерны к упаковке, кружкам и другим продуктам с помощью согласованности нескольких референсов. ![Предпросмотр рабочего процесса мокапа продукта FLUX.2 Dev](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/image_flux2_fp8-1.webp)

## Запустить в Comfy Cloud

Откройте этот рабочий процесс прямо в Comfy Cloud

## Скачать рабочий процесс

Скачайте JSON-файл рабочего процесса для локального использования

**Входные материалы** Загрузите эти файлы в соответствующие узлы `LoadImage`:

## Входное референсное изображение для FLUX.2 Dev

Узел `LoadImage` 42 · `image_flux2_input_ref_image.png`

## Входная иллюстрация для FLUX.2 Dev

Узел `LoadImage` 46 · `image_flux2_input_Illustration.png`

![Входное референсное изображение для FLUX.2 Dev](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/input/image_flux2_input_ref_image.png)![Входная иллюстрация для FLUX.2 Dev](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/input/image_flux2_input_Illustration.png)

**Пример результата** ![Результат мокапа продукта FLUX.2 Dev](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/output/image_flux2_fp8.png)

## Ссылки на модели

**text_encoders**

  * [mistral_3_small_flux2_bf16.safetensors](https://huggingface.co/Comfy-Org/flux2-dev/blob/main/split_files/text_encoders/mistral_3_small_flux2_bf16.safetensors)

**diffusion_models**

  * [flux2_dev_fp8mixed.safetensors](https://huggingface.co/Comfy-Org/flux2-dev/blob/main/split_files/diffusion_models/flux2_dev_fp8mixed.safetensors)

**vae**

  * [flux2-vae.safetensors](https://huggingface.co/Comfy-Org/flux2-dev/blob/main/split_files/vae/flux2-vae.safetensors)

**Куда сохранить модели**
    
    
    📂 ComfyUI/
    ├── 📂 models/
    │   ├── 📂 text_encoders/
    │   │      └── mistral_3_small_flux2_bf16.safetensors
    │   ├── 📂 diffusion_models/
    │   │      └── flux2_dev_fp8mixed.safetensors
    │   └── 📂 vae/
    │          └── flux2-vae.safetensors
    

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/tutorials/flux/flux-2-dev.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/tutorials/flux/flux-2-dev)

[FLUX 3 Klein](https://docs.comfy.org/ru/tutorials/flux/flux-3-klein)[FLUX.2 Klein](https://docs.comfy.org/ru/tutorials/flux/flux-2-klein)
