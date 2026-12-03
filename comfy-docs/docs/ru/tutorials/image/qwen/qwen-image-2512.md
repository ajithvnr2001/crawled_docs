---
url: https://docs.comfy.org/ru/tutorials/image/qwen/qwen-image-2512/
title: Qwen-Image-2512 \u0432 ComfyUI: \u0444\u043e\u0442\u043e\u0440\u0435\u0430\u043b\u0438\u0441\u0442\u0438\u0447\u043d\u044b\u0439 \u0440\u0435\u0436\u0438\u043c \u00ab\u0422\u0435\u043a\u0441\u0442 \u0432 \u0438\u0437\u043e\u0431\u0440\u0430\u0436\u0435\u043d\u0438\u0435\u00bb - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-03T08:49:28.802189+00:00
---

# Qwen-Image-2512 в ComfyUI: фотореалистичный режим «Текст в изображение» - ComfyUI

> Source: https://docs.comfy.org/ru/tutorials/image/qwen/qwen-image-2512/

## На этой странице

Наверх

  * Поддерживаемые соотношения сторон
  * Пример нативного рабочего процесса Qwen-Image-2512 в ComfyUI
    * Qwen Image 2512
    * 1\. Файл рабочего процесса
    * 2\. Загрузка моделей
    * 3\. Сравнить настройки



Qwen

# Qwen-Image-2512 в ComfyUI: фотореалистичный режим «Текст в изображение»

Копировать страницуКопировать страницу

Генерируйте изображения в семи соотношениях сторон в ComfyUI с декабрьским обновлением Qwen-Image: реалистичные люди, естественные детали и точный текст.

Копировать страницуКопировать страницу

**Qwen-Image-2512** — это декабрьское обновление базовой модели Qwen-Image для генерации изображений по тексту. По сравнению с базовой моделью Qwen-Image, выпущенной в августе, Qwen-Image-2512 отличается значительными улучшениями качества и реалистичности изображений. **Ключевые улучшения в Qwen-Image-2512** :

  * **Повышенная реалистичность людей** : значительно снижает «сгенерированный ИИ» вид и существенно повышает общую реалистичность изображений, особенно для людей
  * **Более тонкая детализация природы** : заметно более детальная прорисовка пейзажей, шерсти животных и других природных элементов
  * **Улучшенный рендеринг текста** : повышает точность и качество текстовых элементов, обеспечивая лучшую компоновку и более точную мультимодальную (текст + изображение) композицию

**Официальные ссылки** :

  * [Репозиторий GitHub](https://github.com/QwenLM/Qwen-Image)
  * [Hugging Face](https://huggingface.co/Qwen/Qwen-Image-2512)
  * [ModelScope](https://modelscope.cn/models/Qwen/Qwen-Image-2512)
  * [Технический отчёт](https://qianwen-res.oss-cn-beijing.aliyuncs.com/Qwen-Image/Qwen_Image.pdf)
  * [Блог](https://qwen.ai/blog?id=qwen-image-2512)



## Поддерживаемые соотношения сторон

Соотношение сторон| Разрешение  
---|---  
1:1| 1328x1328  
16:9| 1664x928  
9:16| 928x1664  
4:3| 1472x1104  
3:4| 1104x1472  
3:2| 1584x1056  
2:3| 1056x1584  
  
## Пример нативного рабочего процесса Qwen-Image-2512 в ComfyUI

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

### Qwen Image 2512

Модель генерации изображений по текстовому запросу с повышенной реалистичностью людей, более тонкой прорисовкой природных деталей и улучшенным рендерингом текста. ![Превью рабочего процесса Qwen-Image-2512](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/image_qwen_Image_2512-1.webp)

## Запустить в Comfy Cloud

Открыть в Comfy Cloud

## Скачать рабочий процесс

Скачайте JSON или найдите «Qwen-Image-2512» в Библиотеке шаблонов

**Пример вывода** ![Пример вывода Qwen-Image-2512](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/output/image_qwen_Image_2512.png)

### 1\. Файл рабочего процесса

После обновления ComfyUI файл рабочего процесса можно найти в шаблонах. Кроме того, можно перетащить превью рабочего процесса выше в окно ComfyUI, чтобы загрузить его. Рабочий процесс содержит два подграфа:

  * **Text to Image (Qwen-Image 2512)** : стандартная генерация за 50 шагов
  * **Text to Image (Qwen-Image 2512 4steps)** : ускоренная генерация за 4 шага с Lightning LoRA



### 2\. Загрузка моделей

**Текстовые энкодеры**

  * [qwen_2.5_vl_7b_fp8_scaled.safetensors](https://huggingface.co/Comfy-Org/Qwen-Image_ComfyUI/blob/main/split_files/text_encoders/qwen_2.5_vl_7b_fp8_scaled.safetensors)

**LoRA (необязательно, для ускорения за 4 шага через Lightning)**

  * [Qwen-Image-Lightning-4steps-V1.0.safetensors](https://huggingface.co/lightx2v/Qwen-Image-Lightning/blob/main/Qwen-Image-Lightning-4steps-V1.0.safetensors)

**Диффузионные модели**

  * [qwen_image_2512_fp8_e4m3fn.safetensors](https://huggingface.co/Comfy-Org/Qwen-Image_ComfyUI/blob/main/split_files/diffusion_models/qwen_image_2512_fp8_e4m3fn.safetensors) (рекомендуется большинству пользователей)
  * [qwen_image_2512_bf16.safetensors](https://huggingface.co/Comfy-Org/Qwen-Image_ComfyUI/blob/main/split_files/diffusion_models/qwen_image_2512_bf16.safetensors) (если у вас достаточно видеопамяти и нужно более высокое качество)

**VAE**

  * [qwen_image_vae.safetensors](https://huggingface.co/Comfy-Org/Qwen-Image_ComfyUI/blob/main/split_files/vae/qwen_image_vae.safetensors)

**Расположение моделей**
    
    
    📂 ComfyUI/
    ├── 📂 models/
    │   ├── 📂 text_encoders/
    │   │      └── qwen_2.5_vl_7b_fp8_scaled.safetensors
    │   ├── 📂 loras/
    │   │      └── Qwen-Image-Lightning-4steps-V1.0.safetensors
    │   ├── 📂 diffusion_models/
    │   │      ├── qwen_image_2512_bf16.safetensors
    │   │      └── qwen_image_2512_fp8_e4m3fn.safetensors
    │   └── 📂 vae/
    │          └── qwen_image_vae.safetensors
    

### 3\. Сравнить настройки

В приведённой ниже сетке показаны один и тот же промпт и один и тот же сид при разных значениях CFG и разном числе шагов, при этом сэмплер и scheduler зафиксированы: euler и simple. Изображение в рамке соответствует настройкам шаблона по умолчанию. Сравнивайте изображения в строке, чтобы увидеть, как влияет изменение CFG, и в столбце, чтобы увидеть, как влияет увеличение числа шагов. ![Qwen Image 2512 при CFG от 1 до 10 и четырёх значениях числа шагов, с euler и simple. Настройки шаблона по умолчанию обведены рамкой.](https://mintcdn.com/dripart/tStRIs6oUaNlTo1a/images/tutorial/settings-grids/qwen-image-2512.webp?fit=max&auto=format&n=tStRIs6oUaNlTo1a&q=85&s=53a5a93a8284c25a400563b898f77e7d) Полная сетка на Comfy Hub содержит все комбинации CFG, числа шагов, сэмплера и scheduler. Выберите, какие два параметра разместить по строкам и столбцам, задайте два других, затем нажмите на изображение, чтобы увеличить его или сравнить два изображения рядом. Перетащите любое изображение в ComfyUI, чтобы загрузить его рабочий процесс с этими настройками.

## Открыть полную сетку настроек

4400 изображений этого рабочего процесса на Comfy Hub, один промпт и один сид.

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/tutorials/image/qwen/qwen-image-2512.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/tutorials/image/qwen/qwen-image-2512)

[Qwen-Image](https://docs.comfy.org/ru/tutorials/image/qwen/qwen-image)[Qwen-Image-Edit](https://docs.comfy.org/ru/tutorials/image/qwen/qwen-image-edit)
