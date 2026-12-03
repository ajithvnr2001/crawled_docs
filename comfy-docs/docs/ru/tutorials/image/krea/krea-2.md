---
url: https://docs.comfy.org/ru/tutorials/image/krea/krea-2/
title: \u041f\u0440\u0438\u043c\u0435\u0440 \u0440\u0430\u0431\u043e\u0447\u0435\u0433\u043e \u043f\u0440\u043e\u0446\u0435\u0441\u0441\u0430 Krea-2 \u0432 ComfyUI - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-03T08:49:28.055707+00:00
---

# Пример рабочего процесса Krea-2 в ComfyUI - ComfyUI

> Source: https://docs.comfy.org/ru/tutorials/image/krea/krea-2/

## На этой странице

Наверх

  * Посмотреть презентацию запуска
  * Доступные веса модели
  * Krea-2 Turbo: рабочий процесс «текст в изображение»
    * Krea-2: текст в изображение
    * Генерация в один клик
    * Параметры рабочего процесса
    * Разрешение
    * LoRA стилей
    * Загрузка моделей
    * Куда сохранить модели
    * Сравнение настроек
  * Рабочий процесс Krea-2 Turbo со стилевым референсом
    * Krea-2 Int8: референс стиля изображения
    * Как пользоваться стилевым референсом



Krea 2

# Пример рабочего процесса Krea-2 в ComfyUI

Копировать страницуКопировать страницу

Krea 2: модель текст в изображение с высокой эстетикой и стилистическим разнообразием. Два варианта: RAW (базовый) и Turbo (дистиллированный).

Копировать страницуКопировать страницу

**Krea 2** это модель генерации изображений от [Krea AI](https://www.krea.ai), обученная с нуля и ориентированная на творческое и стилистическое экспериментирование. Krea 2 выпускается в виде двух моделей, рассчитанных на совместную работу: **обучайте LoRA на RAW, а вывод выполняйте на Turbo** :

  * **Krea 2 RAW** : базовая модель с полным числом шагов выборки (52 шага). Без дистилляции, разнообразная и очень гибкая, идеальна для дообучения и обучения LoRA.
  * **Krea 2 Turbo** : 8-шаговый дистиллированный чекпойнт для быстрой генерации высокого качества. LoRA, обученные на RAW, без проблем применяются к Turbo.

**Лицензия** : [Krea AI Community License](https://www.krea.ai/krea-2-licensing)

## Посмотреть презентацию запуска

Чтобы узнать больше о Krea 2, истории её разработки, её возможностях и значении для экосистемы открытого исходного кода, посмотрите запись презентации запуска выше (с участием Victor Perez, Miguel Lara и ComfyAnonymous).

## Доступные веса модели

Krea 2 доступна в двух вариантах:

  * **Krea 2 RAW** : базовая модель с полной пошаговой выборкой (52 шага). Создана для разнообразия и гибкости, лучше всего подходит для тонкой настройки и обучения LoRA.
  * **Krea 2 Turbo** : дистиллированный чекпойнт на 8 шагов, созданный для быстрой генерации высокого качества. LoRA, обученные на RAW, без проблем применяются к Turbo.

**Связанные ссылки** :

  * [Krea 2 на Hugging Face (RAW)](https://huggingface.co/krea/Krea-2-Raw)
  * [Krea 2 на Hugging Face (Turbo)](https://huggingface.co/krea/Krea-2-Turbo)
  * [Comfy-Org/Krea-2 (модели ComfyUI)](https://huggingface.co/Comfy-Org/Krea-2)
  * [Официальный репозиторий GitHub](https://github.com/krea-ai/krea-2)
  * [Рекомендации по составлению промптов](https://github.com/krea-ai/krea-2/blob/main/docs/prompting.md)
  * [Технический отчёт](https://www.krea.ai/blog/krea-2-technical-report)



## Krea-2 Turbo: рабочий процесс «текст в изображение»

### Krea-2: текст в изображение

Генерируйте изображения по текстовым промптам с Krea 2, базовой моделью, созданной ради эстетического качества и контроля над результатом. Она ориентирована на выразительные изображения в самых разных стилях. ![Превью рабочего процесса Krea-2 Turbo «текст в изображение»](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/image_krea2_turbo_t2i-1.webp)

## Запустить в Comfy Cloud

Открыть в Comfy Cloud

## Скачать рабочий процесс

Скачайте JSON или найдите «Krea-2» в библиотеке шаблонов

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

Рабочий процесс состоит из нескольких частей:

  1. **Подграф Text to Image (Krea-2 Turbo)** : основной конвейер генерации, включающий загрузку моделей, обработку промпта, сэмплирование и декодирование VAE
  2. **ResolutionSelector** : выбор желаемого разрешения результата. Krea 2 поддерживает изображения от 1K до 2K. Установите значение мегапикселей 2.0, чтобы получить разрешение 2K.
  3. **CustomCombo (выбор LoRA)** : готовый селектор триггерных слов для доступных LoRA стилей. Если вы скачаете дополнительные LoRA, селектор можно настроить и сопоставить с соответствующими файлами LoRA.
  4. **SaveImage** : сохраняет сгенерированное изображение



## Подробнее о подграфах

Этот рабочий процесс использует узлы подграфа для модульной обработки. Загляните в документацию по подграфам, чтобы узнать, как настраивать и расширять рабочий процесс.

### Генерация в один клик

В простейшем случае достаточно ввести текстовый промпт в подграфе, выбрать разрешение и нажать **Queue Prompt**. Значения по умолчанию (8 шагов, включённое улучшение промпта, без LoRA) дают качественное изображение при минимальной настройке.

### Параметры рабочего процесса

Подграф **Text to Image (Krea-2 Turbo)** предоставляет следующие параметры:

Параметр| Описание  
---|---  
**Text String (User Prompt)**|  Текстовый промпт с описанием изображения, которое нужно получить  
**prompt_enhance**|  Включает и выключает расширение промпта с помощью LLM  
**LLM_max_token**|  Максимальная длина токенов для расширения промпта  
**Width / Height**|  Разрешение результата (управляется через ResolutionSelector)  
**Seed**|  Случайное зерно для воспроизводимости  
**enable_lora?**|  Включает или выключает LoRA стиля  
**LoRA Strength**|  Сила применённой LoRA стиля  
**LoRA Trigger Word**|  Триггерное слово выбранной LoRA, подставляется автоматически  
  
### Разрешение

У каждой модели есть диапазон пикселей по каждой стороне: RAW — до 1024 px, Turbo — от 1024 px до 2048 px. В узле `ResolutionSelector` на основном холсте задайте `aspect_ratio` и `megapixels` так, чтобы обе стороны оставались в пределах этого диапазона: 4.0 мегапикселя дают 2048 x 2048 при соотношении 1:1, а 2.25 — 2048 x 1152 при 16:9. Выше диапазона изображение растёт без прироста детализации; ниже него картинка становится мягкой. Если нужен файл большего размера, генерируйте на верхней границе диапазона и затем увеличьте изображение с помощью `Upscale Image (Using Model)`. В шаблоне Turbo настроен на 8 шагов и cfg 1. Для RAW нужны 52 шага и cfg 3.5, поэтому перед сменой чекпоинта измените оба значения на узле `KSampler` внутри подграфа **Text to Image (Krea-2 Turbo)**.

### LoRA стилей

Krea также выпустила набор LoRA стилей для Krea 2. Выберите нужную в узле **CustomCombo** и включите `enable_lora?` в подграфе, чтобы применить стиль:

LoRA| Триггерное слово| Рекомендуемая сила| Загрузка  
---|---|---|---  
krea2_darkbrush| monochrome ink wash style| 1.0| [Скачать](https://huggingface.co/Comfy-Org/Krea-2/blob/main/loras/krea2_darkbrush.safetensors)  
krea2_dotmatrix| monochrome stippling style| 1.0| [Скачать](https://huggingface.co/Comfy-Org/Krea-2/blob/main/loras/krea2_dotmatrix.safetensors)  
krea2_kidsdrawing| naive expressive sketch style| 1.0| [Скачать](https://huggingface.co/Comfy-Org/Krea-2/blob/main/loras/krea2_kidsdrawing.safetensors)  
krea2_neondrip| textured abstract style| 1.0| [Скачать](https://huggingface.co/Comfy-Org/Krea-2/blob/main/loras/krea2_neondrip.safetensors)  
krea2_rainywindow| rainy window style| 1.0| [Скачать](https://huggingface.co/Comfy-Org/Krea-2/blob/main/loras/krea2_rainywindow.safetensors)  
krea2_retroanime| purple retro anime style| 1.0| [Скачать](https://huggingface.co/Comfy-Org/Krea-2/blob/main/loras/krea2_retroanime.safetensors)  
krea2_softwatercolor| art deco watercolor style| 1.0| [Скачать](https://huggingface.co/Comfy-Org/Krea-2/blob/main/loras/krea2_softwatercolor.safetensors)  
krea2_sunsetblur| ethereal motion blur style| 1.0| [Скачать](https://huggingface.co/Comfy-Org/Krea-2/blob/main/loras/krea2_sunsetblur.safetensors)  
krea2_vintagetarot| vintage tarot style| 1.0| [Скачать](https://huggingface.co/Comfy-Org/Krea-2/blob/main/loras/krea2_vintagetarot.safetensors)  
  
Поместите файлы `.safetensors` в папку `ComfyUI/models/loras/`.

### Загрузка моделей

Для локальной работы скачайте модели, оптимизированные для ComfyUI, из репозитория [Comfy-Org/Krea-2](https://huggingface.co/Comfy-Org/Krea-2).

## Diffusion Model (FP8)

krea2_turbo_fp8_scaled.safetensors: Turbo FP8 (рекомендуется большинству пользователей)

## Text Encoder (FP8)

qwen3vl_4b_fp8_scaled.safetensors: текстовый энкодер Qwen3VL-4B

## VAE

qwen_image_vae.safetensors

## Style LoRAs

Все LoRA стилей на Hugging Face

Для владельцев мощного железа доступны и другие варианты моделей (BF16, NVFP4, MXFP8).

#### Куда сохранить модели
    
    
    📂 ComfyUI/
    ├── 📂 models/
    │   ├── 📂 diffusion_models/
    │   │   └── krea2_turbo_fp8_scaled.safetensors
    │   ├── 📂 text_encoders/
    │   │   └── qwen3vl_4b_fp8_scaled.safetensors
    │   ├── 📂 vae/
    │   │   └── qwen_image_vae.safetensors
    │   └── 📂 loras/
    │       └── krea2_softwatercolor.safetensors (and other style LoRAs)
    

### Сравнение настроек

Сетка ниже показывает один и тот же промпт и seed при разных значениях CFG и разном числе шагов, при этом сэмплер и scheduler зафиксированы как euler и simple. Изображение в рамке использует настройки шаблона по умолчанию. Читайте по строке, чтобы увидеть, что меняет CFG, и по столбцу, чтобы увидеть, что меняет большее число шагов. ![Krea-2 Turbo при CFG от 1 до 10 и четырёх значениях числа шагов, с euler и simple. Настройка шаблона по умолчанию выделена рамкой.](https://mintcdn.com/dripart/tStRIs6oUaNlTo1a/images/tutorial/settings-grids/krea-2-turbo.webp?fit=max&auto=format&n=tStRIs6oUaNlTo1a&q=85&s=442a97b2df6c84e69df59662e79a102a) Полная сетка в Comfy Hub содержит все комбинации CFG, числа шагов, сэмплера и scheduler. Выберите, какие две настройки расположить по строкам и столбцам, задайте две другие, затем нажмите на изображение, чтобы увидеть его крупнее или сравнить два изображения рядом. Перетащите любое изображение в ComfyUI, чтобы загрузить его рабочий процесс с этими настройками.

## Открыть полную сетку настроек

4,400 изображений этого рабочего процесса в Comfy Hub, один промпт и один seed.

## Рабочий процесс Krea-2 Turbo со стилевым референсом

### Krea-2 Int8: референс стиля изображения

Генерируйте изображения моделью Krea-2 Turbo, опираясь на стиль 1 или 2 загруженных изображений, в высокопроизводительном формате Int8 Convrot для быстрого вывода. ![Превью рабочего процесса Krea-2 Turbo со стилевым референсом](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/image_krea2_turbo_int8_image_style_reference-1.webp)

## Запустить в Comfy Cloud

Открыть в Comfy Cloud

## Скачать рабочий процесс

Скачайте JSON или найдите «Krea-2 Style Reference» в библиотеке шаблонов

**Входные материалы** Загрузите этот файл в соответствующий узел `LoadImage`:

## krea2_reference_image.png

Узел `LoadImage` 69 · `krea2_reference_image.png`

![krea2_reference_image.png](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/input/krea2_reference_image.png)

**Пример результата** ![Пример результата стилевого референса Krea-2](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/output/image_krea2_turbo_int8_image_style_reference.png) Рабочий процесс со стилевым референсом расширяет конвейер Krea-2 Turbo обусловливанием по референсным изображениям. Загрузите одно или несколько референсных изображений, чтобы повлиять на эстетику, настроение и визуальное направление результата. Рабочий процесс состоит из нескольких частей:

  1. **Подграф Image Style Reference (Krea-2 Turbo)** : основной конвейер генерации с поддержкой стилевого референса, включающий загрузку моделей, обусловливание по референсным изображениям, обработку промпта и сэмплирование
  2. **LoadImage** : загрузка референсных изображений стиля
  3. **ResolutionSelector** : выбор желаемого разрешения результата. Krea 2 поддерживает изображения от 1K до 2K.
  4. **SaveImage** : сохраняет сгенерированное изображение



### Как пользоваться стилевым референсом

  1. **Загрузите референсные изображения** : используйте узел **LoadImage** , чтобы загрузить одно или несколько изображений стиля
  2. **Введите промпт** : опишите текстом, что нужно получить, в поле пользовательского промпта подграфа
  3. **Выберите вариант модели** : укажите чекпойнт в селекторе моделей подграфа
  4. **Настройте параметры** : задайте разрешение, seed и при желании включите расширение промпта
  5. **Нажмите Queue** : нажмите `Ctrl+Enter`, чтобы запустить генерацию

Этот рабочий процесс использует отдельную модель диффузии и LoRA. Текстовый энкодер и VAE общие с рабочим процессом «текст в изображение».

## Diffusion Model (INT8)

krea2_turbo_int8_convrot.safetensors

## Text Encoder (FP8)

qwen3vl_4b_fp8_scaled.safetensors: текстовый энкодер Qwen3VL-4B

## VAE

qwen_image_vae.safetensors

## Style Reference LoRA

krea2_style_reference.safetensors

Разместите файлы в следующих папках:
    
    
    📂 ComfyUI/
    ├── 📂 models/
    │   ├── 📂 diffusion_models/
    │   │   └── krea2_turbo_int8_convrot.safetensors
    │   ├── 📂 text_encoders/
    │   │   └── qwen3vl_4b_fp8_scaled.safetensors
    │   ├── 📂 vae/
    │   │   └── qwen_image_vae.safetensors
    │   └── 📂 loras/
    │       └── krea2_style_reference.safetensors
    

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/tutorials/image/krea/krea-2.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/tutorials/image/krea/krea-2)

[PiD: upscale латента](https://docs.comfy.org/ru/tutorials/image/nvidia/pid-latent-upscale)[Ideogram 4.0](https://docs.comfy.org/ru/tutorials/image/ideogram/ideogram-v4)
