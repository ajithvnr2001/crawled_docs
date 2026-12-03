---
url: https://docs.comfy.org/ru/tutorials/image/z-image/z-image-turbo/
title: Z-Image-Turbo \u0432 ComfyUI: \u0442\u0435\u043a\u0441\u0442 \u0432 \u0438\u0437\u043e\u0431\u0440\u0430\u0436\u0435\u043d\u0438\u0435 \u0437\u0430 8 \u0448\u0430\u0433\u043e\u0432 - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-03T08:49:29.303990+00:00
---

# Z-Image-Turbo в ComfyUI: текст в изображение за 8 шагов - ComfyUI

> Source: https://docs.comfy.org/ru/tutorials/image/z-image/z-image-turbo/

## На этой странице

Наверх

  * Рабочий процесс текст в изображение с Z-Image-Turbo
    * Z-Image-Turbo: текст в изображение
    * Загрузка моделей Z-Image-Turbo
    * Сравнение настроек
  * Рабочий процесс Z-Image-Turbo Fun Union ControlNet
    * Z-Image-Turbo Fun Union ControlNet
    * Дополнительная модель для ControlNet



Z-Image

# Z-Image-Turbo в ComfyUI: текст в изображение за 8 шагов

Копировать страницуКопировать страницу

Дистиллированная модель 6B для текста в изображение за 8 шагов на 16 ГБ VRAM, с точным рендерингом китайского и английского текста в ComfyUI.

Копировать страницуКопировать страницу

**Z-Image (造相)** представляет собой мощную и высокоэффективную модель генерации изображений с **6B** параметров, разработанную Tongyi Lab (Alibaba). Она использует архитектуру **Scalable Single-Stream DiT** (S3-DiT), в которой текстовые, визуальные семантические токены и токены изображения VAE объединяются на уровне последовательности в единый входной поток, что максимизирует эффективность параметров. **Варианты модели** :

  * 🚀 **Z-Image-Turbo** : дистиллированная версия, которая достигает уровня ведущих конкурентов или превосходит их всего за **8 NFE** (Number of Function Evaluations). Она обеспечивает **субсекундную задержку вывода** на GPU H800 корпоративного класса и помещается в **16 ГБ видеопамяти** потребительских устройств.
  * 🧱 **Z-Image-Base** : недистиллированная базовая модель для дообучения силами сообщества и пользовательской разработки.
  * ✍️ **Z-Image-Edit** : вариант, дообученный для задач редактирования изображений, с впечатляющей способностью следовать инструкциям.

**Ключевые особенности модели** :

  * **Фотореалистичное качество** : обеспечивает убедительную фотореалистичную генерацию изображений, сохраняя превосходное эстетическое качество
  * **Точный рендеринг двуязычного текста** : отлично справляется с точным отображением сложного китайского и английского текста
  * **Улучшение промптов и рассуждение** : Prompt Enhancer наделяет модель способностями к рассуждению
  * **Субсекундный вывод** : высокая скорость генерации на поддерживаемом оборудовании

**Полезные ссылки** :

  * [GitHub](https://github.com/Tongyi-MAI/Z-Image)
  * [Hugging Face](https://huggingface.co/Tongyi-MAI/Z-Image-Turbo)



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

## Рабочий процесс текст в изображение с Z-Image-Turbo

### Z-Image-Turbo: текст в изображение

Эффективная базовая модель генерации изображений на однопоточном диффузионном трансформере; поддерживает английский и китайский языки. ![Превью рабочего процесса Z-Image-Turbo: текст в изображение](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/image_z_image_turbo-1.webp)

## Запустить в Comfy Cloud

Запустите этот рабочий процесс напрямую в Comfy Cloud

## Скачать рабочий процесс

Скачайте JSON-файл рабочего процесса Z-Image-Turbo: текст в изображение

**Пример результата** ![Пример результата Z-Image-Turbo](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/output/image_z_image_turbo.png)

### Загрузка моделей Z-Image-Turbo

## qwen_3_4b.safetensors

Текстовый энкодер для Z-Image-Turbo.

## z_image_turbo_bf16.safetensors

Диффузионная модель для Z-Image-Turbo.

## ae.safetensors

VAE для Z-Image-Turbo.

**Расположение моделей Z-Image-Turbo**
    
    
    📂 ComfyUI/
    ├── 📂 models/
    │   ├── 📂 text_encoders/
    │   │      └── qwen_3_4b.safetensors
    │   ├── 📂 diffusion_models/
    │   │      └── z_image_turbo_bf16.safetensors
    │   └── 📂 vae/
    │          └── ae.safetensors
    

### Сравнение настроек

Сетка ниже показывает один и тот же промпт и то же значение seed при разных значениях CFG и разном числе шагов, а сэмплер и планировщик зафиксированы на res_multistep и simple. Изображение в рамке соответствует настройкам шаблона по умолчанию. Читайте по строке слева направо, чтобы увидеть, что меняет CFG, и по столбцу сверху вниз, чтобы увидеть, что меняет увеличение числа шагов. ![Z-Image-Turbo при CFG от 1 до 10 и четырёх значениях числа шагов, с res_multistep и simple. Настройки шаблона по умолчанию обведены рамкой.](https://mintcdn.com/dripart/tStRIs6oUaNlTo1a/images/tutorial/settings-grids/z-image-turbo.webp?fit=max&auto=format&n=tStRIs6oUaNlTo1a&q=85&s=ecb759c36fcd038d6227af70a3bdbf67) Полная сетка на Comfy Hub содержит все комбинации CFG, числа шагов, сэмплера и планировщика. Выберите, какие две настройки разложить по строкам и столбцам, задайте две другие, затем нажмите на изображение, чтобы увидеть его крупнее или сравнить два изображения рядом. Перетащите любое изображение в ComfyUI, чтобы загрузить его рабочий процесс с этими настройками.

## Открыть полную сетку настроек

4,400 изображений этого рабочего процесса на Comfy Hub, один промпт и одно значение seed.

## Рабочий процесс Z-Image-Turbo Fun Union ControlNet

### Z-Image-Turbo Fun Union ControlNet

ControlNet с несколькими типами контроля: поддерживает Canny, HED, Depth, Pose и MLSD для Z-Image-Turbo. ![Превью рабочего процесса Z-Image-Turbo Fun Union ControlNet](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/image_z_image_turbo_fun_union_controlnet-1.webp)

## Запустить в Comfy Cloud

Запустите этот рабочий процесс напрямую в Comfy Cloud

## Скачать рабочий процесс

Скачайте JSON-файл рабочего процесса Z-Image-Turbo Fun Union ControlNet

**Входные материалы** Загрузите этот файл в соответствующий узел `LoadImage`:

## image_z_image_turbo_fun_union_controlnet_input_image.png

Узел `LoadImage` 58 · `image_z_image_turbo_fun_union_controlnet_input_image.png`

![image_z_image_turbo_fun_union_controlnet_input_image.png](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/input/image_z_image_turbo_fun_union_controlnet_input_image.png)

### Дополнительная модель для ControlNet

## Z-Image-Turbo-Fun-Controlnet-Union.safetensors

Патч модели ControlNet для Z-Image-Turbo.

**Расположение моделей**
    
    
    📂 ComfyUI/
    ├── 📂 models/
    │   ├── 📂 text_encoders/
    │   │      └── qwen_3_4b.safetensors
    │   ├── 📂 diffusion_models/
    │   │      └── z_image_turbo_bf16.safetensors
    │   ├── 📂 vae/
    │   │      └── ae.safetensors
    │   └── 📂 model_patches/
    │          └── Z-Image-Turbo-Fun-Controlnet-Union.safetensors
    

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/tutorials/image/z-image/z-image-turbo.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/tutorials/image/z-image/z-image-turbo)

[Z-Image](https://docs.comfy.org/ru/tutorials/image/z-image/z-image)[Boogu-Image-0.1](https://docs.comfy.org/ru/tutorials/image/boogu/boogu-image-0.1)
