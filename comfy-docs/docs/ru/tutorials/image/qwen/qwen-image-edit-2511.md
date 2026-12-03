---
url: https://docs.comfy.org/ru/tutorials/image/qwen/qwen-image-edit-2511/
title: Qwen-Image-Edit-2511 \u0432 ComfyUI: \u0441\u043e\u0433\u043b\u0430\u0441\u043e\u0432\u0430\u043d\u043d\u043e\u0435 \u0440\u0435\u0434\u0430\u043a\u0442\u0438\u0440\u043e\u0432\u0430\u043d\u0438\u0435 \u0438\u0437\u043e\u0431\u0440\u0430\u0436\u0435\u043d\u0438\u0439 - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-03T08:49:28.745178+00:00
---

# Qwen-Image-Edit-2511 в ComfyUI: согласованное редактирование изображений - ComfyUI

> Source: https://docs.comfy.org/ru/tutorials/image/qwen/qwen-image-edit-2511/

## На этой странице

Наверх

  * Пример нативного рабочего процесса Qwen-Image-Edit-2511 в ComfyUI
    * Qwen Image Edit 2511: замена материалов
    * 1\. Файл рабочего процесса
    * 2\. Загрузка моделей
    * Qwen-Image-Edit-2511: несколько ракурсов с узлом 3D-камеры
    * Управление углами камеры



Qwen

# Qwen-Image-Edit-2511 в ComfyUI: согласованное редактирование изображений

Копировать страницуКопировать страницу

Редактируйте изображения в ComfyUI с Qwen-Image-Edit-2511: устойчивость персонажей и групп, встроенные LoRA и замена материалов.

Копировать страницуКопировать страницу

**Qwen-Image-Edit-2511** это улучшенная версия Qwen-Image-Edit-2509 с рядом доработок, среди которых заметно более высокая согласованность. Модель переносит уникальные возможности Qwen-Image по рендерингу текста на задачи редактирования, обеспечивая точную правку текста и одновременную работу со смыслом и внешним видом. **Ключевые улучшения в Qwen-Image-Edit-2511** :

  * **Уменьшение дрейфа изображения** : повышена стабильность при операциях редактирования
  * **Повышенная согласованность персонажей** : лучше сохраняются черты и визуальные характеристики при творческих правках
  * **Согласованность нескольких людей** : точное объединение изображений нескольких людей в цельные групповые кадры
  * **Встроенные возможности LoRA** : популярные LoRA сообщества включены прямо в базовую модель
  * **Улучшенная генерация промышленного дизайна** : лучше поддерживаются серийный дизайн промышленных изделий и замена материалов
  * **Усиленное геометрическое рассуждение** : прямая генерация вспомогательных линий построения для дизайна и разметки

**Официальные ссылки** :

  * [Репозиторий GitHub](https://github.com/QwenLM/Qwen-Image)
  * [Hugging Face](https://huggingface.co/Qwen/Qwen-Image-Edit-2511)
  * [ModelScope](https://modelscope.cn/models/Qwen/Qwen-Image-Edit-2511)
  * [Технический отчёт](https://qianwen-res.oss-cn-beijing.aliyuncs.com/Qwen-Image/Qwen_Image.pdf)
  * [Блог](https://qwen.ai/blog?id=qwen-image-edit-2511)



## Пример нативного рабочего процесса Qwen-Image-Edit-2511 в ComfyUI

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

### Qwen Image Edit 2511: замена материалов

Заменяйте материалы объектов (например, мебели), комбинируя референсные изображения с помощью Qwen-Image-Edit-2511. ![Превью рабочего процесса Qwen-Image-Edit-2511](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/image_qwen_image_edit_2511-1.webp)

## Запустить в Comfy Cloud

Открыть в Comfy Cloud

## Скачать рабочий процесс

Скачайте JSON или найдите “Qwen-Image-Edit-2511” в Библиотеке шаблонов

**Входные материалы** Загрузите эти файлы в соответствующие узлы `LoadImage`:

## leather_sofa.png

Узел `LoadImage` 41 · `leather_sofa.png`

## texture_fur.png

Узел `LoadImage` 83 · `texture_fur.png`

![leather_sofa.png](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/input/leather_sofa.png)![texture_fur.png](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/input/texture_fur.png)

**Пример результата**

![Входное изображение](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/input/leather_sofa.png)![Пример результата Qwen-Image-Edit-2511](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/output/image_qwen_image_edit_2511.png)

### 1\. Файл рабочего процесса

После обновления ComfyUI файл рабочего процесса можно найти в шаблонах или загрузить, перетащив превью рабочего процесса выше в окно ComfyUI.

### 2\. Загрузка моделей

**Текстовые энкодеры**

  * [qwen_2.5_vl_7b_fp8_scaled.safetensors](https://huggingface.co/Comfy-Org/HunyuanVideo_1.5_repackaged/blob/main/split_files/text_encoders/qwen_2.5_vl_7b_fp8_scaled.safetensors)

**LoRA (необязательно, для ускорения за 4 шага через Lightning)**

  * [Qwen-Image-Edit-2511-Lightning-4steps-V1.0-bf16.safetensors](https://huggingface.co/lightx2v/Qwen-Image-Edit-2511-Lightning/blob/main/Qwen-Image-Edit-2511-Lightning-4steps-V1.0-bf16.safetensors)

**Диффузионные модели**

  * [qwen_image_edit_2511_bf16.safetensors](https://huggingface.co/Comfy-Org/Qwen-Image-Edit_ComfyUI/blob/main/split_files/diffusion_models/qwen_image_edit_2511_bf16.safetensors)

**VAE**

  * [qwen_image_vae.safetensors](https://huggingface.co/Comfy-Org/Qwen-Image_ComfyUI/blob/main/split_files/vae/qwen_image_vae.safetensors)

**Расположение моделей**
    
    
    📂 ComfyUI/
    ├── 📂 models/
    │   ├── 📂 text_encoders/
    │   │      └── qwen_2.5_vl_7b_fp8_scaled.safetensors
    │   ├── 📂 loras/
    │   │      └── Qwen-Image-Edit-2511-Lightning-4steps-V1.0-bf16.safetensors
    │   ├── 📂 diffusion_models/
    │   │      └── qwen_image_edit_2511_bf16.safetensors
    │   └── 📂 vae/
    │          └── qwen_image_vae.safetensors
    

### Qwen-Image-Edit-2511: несколько ракурсов с узлом 3D-камеры

Загрузите одно фото, облетите объект 3D-камерой, и Qwen-Image-Edit-2511 отрисует этот же объект с выбранного ракурса. Шаблон соединяет модель редактирования с LoRA для нескольких ракурсов, поэтому один входной кадр можно переснять с любого ракурса. ![Превью рабочего процесса Qwen-Image-Edit-2511: несколько ракурсов](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/template_qwen_multiangle.app-1.webp)

## Запустить в Comfy Cloud

Открыть в Comfy Cloud

## Скачать рабочий процесс

Скачайте JSON или найдите “Generate Multiple Angles with 3D Camera Node” в Библиотеке шаблонов

**Входной материал** Загрузите этот файл в узел `LoadImage`:

## cyber_genesis.png

`LoadImage` node 1

#### Управление углами камеры

Узел **Compose Camera Angle Prompt** добавляет 3D-вьюпорт над полями углов. Выберите точку обзора во вьюпорте, и узел запишет описание кадра, например `front view eye-level shot medium shot`, в промпт рабочего процесса, так что вводить его вручную не нужно. Поля углов обновляются вслед за перемещением.

  * **Camera / Object** : режим **Camera** перемещает камеру вокруг объекта, режим **Object** смотрит через объектив и поворачивает сам объект.
  * **Horizontal angle, Vertical angle, Shot size** : именованные позиции: восемь положений по кругу от `Front` до `Front left`, четыре возвышения от `Low angle` до `High angle` и три размера кадра от `Wide shot` до `Close-up`. Перетаскивание в 3D-вьюпорте задаёт те же значения.
  * **Preview** : добавляет окно «картинка в картинке» с содержимым кадра камеры.

Подключите изображение к необязательному входу изображения узла, чтобы показывать его на передней грани объекта: так левая и правая стороны остаются очевидными при облёте. Режим Turbo (`enable_turbo_mode`, элемент управления на узле подграфа) включён по умолчанию: 4 шага, CFG 1 и 4-шаговая Lightning LoRA. Отключите его, чтобы получить проход на 40 шагов с CFG 4 без Lightning LoRA. **Загрузка моделей для этого рабочего процесса**

## Диффузионная модель: qwen_image_edit_2511_int8_convrot

Разместите в `ComfyUI/models/diffusion_models/`

## Текстовый энкодер: qwen_2.5_vl_7b_fp8_scaled

Разместите в `ComfyUI/models/text_encoders/`

## VAE: qwen_image_vae

Разместите в `ComfyUI/models/vae/`

## LoRA: несколько ракурсов

qwen-image-edit-2511-multiple-angles-lora.safetensors размещается в `ComfyUI/models/loras/`

## LoRA: Lightning, 4 шага

Разместите в `ComfyUI/models/loras/`

**Расположение моделей**
    
    
    📂 ComfyUI/
    ├── 📂 models/
    │   ├── 📂 diffusion_models/
    │   │   └── qwen_image_edit_2511_int8_convrot.safetensors
    │   ├── 📂 text_encoders/
    │   │   └── qwen_2.5_vl_7b_fp8_scaled.safetensors
    │   ├── 📂 vae/
    │   │   └── qwen_image_vae.safetensors
    │   └── 📂 loras/
    │       ├── qwen-image-edit-2511-multiple-angles-lora.safetensors
    │       └── Qwen-Image-Edit-2511-Lightning-4steps-V1.0-bf16.safetensors
    

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/tutorials/image/qwen/qwen-image-edit-2511.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/tutorials/image/qwen/qwen-image-edit-2511)

[Qwen-Image-Edit](https://docs.comfy.org/ru/tutorials/image/qwen/qwen-image-edit)[Qwen-Image-Layered](https://docs.comfy.org/ru/tutorials/image/qwen/qwen-image-layered)
