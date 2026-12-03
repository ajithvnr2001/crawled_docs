---
url: https://docs.comfy.org/ru/tutorials/image/qwen/qwen-image-edit/
title: \u041f\u0440\u0438\u043c\u0435\u0440 \u043d\u0430\u0442\u0438\u0432\u043d\u043e\u0433\u043e \u0440\u0430\u0431\u043e\u0447\u0435\u0433\u043e \u043f\u0440\u043e\u0446\u0435\u0441\u0441\u0430 Qwen-Image-Edit \u0432 ComfyUI - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-03T08:49:29.019980+00:00
---

# Пример нативного рабочего процесса Qwen-Image-Edit в ComfyUI - ComfyUI

> Source: https://docs.comfy.org/ru/tutorials/image/qwen/qwen-image-edit/

## На этой странице

Наверх

  * Прямой эфир ComfyOrg о Qwen-Image-Edit
  * Пример нативного рабочего процесса Qwen-Image-Edit в ComfyUI
    * Редактирование изображений в Qwen Image Edit
    * 1\. Файл рабочего процесса
    * 2\. Загрузка моделей
    * 3\. Выполните шаги, чтобы завершить рабочий процесс
  * Qwen Image Edit 2509
    * Загрузка моделей



Qwen

# Пример нативного рабочего процесса Qwen-Image-Edit в ComfyUI

Копировать страницуКопировать страницу

Qwen-Image-Edit: версия Qwen-Image для редактирования изображений. Модель на 20B с точным редактированием текста, семантики и внешнего вида.

Копировать страницуКопировать страницу

**Qwen-Image-Edit** представляет собой версию Qwen-Image для редактирования изображений. Она дополнительно обучена на основе 20B-модели Qwen-Image, что позволило перенести уникальные возможности Qwen-Image по рендерингу текста на задачи редактирования и обеспечить точное редактирование текста. Кроме того, Qwen-Image-Edit подаёт входное изображение одновременно в Qwen2.5-VL (для управления визуальной семантикой) и в VAE Encoder (для управления внешним видом), что обеспечивает одновременное редактирование семантики и внешнего вида. **Особенности модели** К возможностям относятся:

  * Точное редактирование текста: Qwen-Image-Edit поддерживает редактирование текста на двух языках (китайском и английском), позволяя напрямую добавлять, удалять и изменять текст на изображениях, сохраняя исходный размер, шрифт и стиль текста.
  * Редактирование семантики и внешнего вида: Qwen-Image-Edit поддерживает не только низкоуровневое редактирование внешнего вида (например, перенос стиля, добавление, удаление, изменение и т. д.), но и высокоуровневое редактирование визуальной семантики (например, создание IP, поворот объекта и т. д.).
  * Высокие результаты на разных бенчмарках: оценки на нескольких публичных бенчмарках показывают, что Qwen-Image-Edit достигает SOTA в задачах редактирования, что делает её мощной базовой моделью для генерации изображений.

**Официальные ссылки** :

  * [Репозиторий GitHub](https://github.com/QwenLM/Qwen-Image)
  * [Hugging Face](https://huggingface.co/Qwen/Qwen-Image-Edit)
  * [ModelScope](https://modelscope.cn/models/qwen/Qwen-Image-Edit)



## Прямой эфир ComfyOrg о Qwen-Image-Edit

## Пример нативного рабочего процесса Qwen-Image-Edit в ComfyUI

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

### Редактирование изображений в Qwen Image Edit

Редактируйте изображения с помощью 20B-модели MMDiT Qwen-Image-Edit: точное двуязычное редактирование текста и одновременная работа со смыслом и внешним видом. ![Предпросмотр рабочего процесса Qwen-Image-Edit](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/image_qwen_image_edit-1.webp)

## Запустить в Comfy Cloud

Запустите этот рабочий процесс на облачных GPU без какой-либо настройки

## Скачать рабочий процесс

Скачайте JSON или найдите «Qwen Image Edit» в библиотеке шаблонов

**Входные материалы** Загрузите этот файл в соответствующий узел `LoadImage`:

## image_qwen_image_edit_input_image.png

Узел `LoadImage` 78 · `image_qwen_image_edit_input_image.png`

![image_qwen_image_edit_input_image.png](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/input/image_qwen_image_edit_input_image.png)

**Пример результата**

![Входное изображение](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/input/image_qwen_image_edit_input_image.png)![Пример результата Qwen-Image-Edit](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/output/image_qwen_image_edit.jpg)

### 1\. Файл рабочего процесса

### 2\. Загрузка моделей

Все модели можно найти в [Comfy-Org/Qwen-Image_ComfyUI](https://huggingface.co/Comfy-Org/Qwen-Image_ComfyUI/tree/main) или в [Comfy-Org/Qwen-Image-Edit_ComfyUI](https://huggingface.co/Comfy-Org/Qwen-Image-Edit_ComfyUI) **Модель диффузии**

  * [qwen_image_edit_fp8_e4m3fn.safetensors](https://huggingface.co/Comfy-Org/Qwen-Image-Edit_ComfyUI/blob/main/split_files/diffusion_models/qwen_image_edit_fp8_e4m3fn.safetensors)

**LoRA**

  * [Qwen-Image-Lightning-4steps-V1.0.safetensors](https://huggingface.co/lightx2v/Qwen-Image-Lightning/blob/main/Qwen-Image-Lightning-4steps-V1.0.safetensors)

**Текстовый энкодер**

  * [qwen_2.5_vl_7b_fp8_scaled.safetensors](https://huggingface.co/Comfy-Org/Qwen-Image_ComfyUI/blob/main/split_files/text_encoders/qwen_2.5_vl_7b_fp8_scaled.safetensors)

**VAE**

  * [qwen_image_vae.safetensors](https://huggingface.co/Comfy-Org/Qwen-Image_ComfyUI/blob/main/split_files/vae/qwen_image_vae.safetensors)

Расположение моделей на диске
    
    
    📂 ComfyUI/
    ├── 📂 models/
    │   ├── 📂 diffusion_models/
    │   │   └── qwen_image_edit_fp8_e4m3fn.safetensors
    │   ├── 📂 loras/
    │   │   └── Qwen-Image-Lightning-4steps-V1.0.safetensors
    │   ├── 📂 vae/
    │   │   └── qwen_image_vae.safetensors
    │   └── 📂 text_encoders/
    │       └── qwen_2.5_vl_7b_fp8_scaled.safetensors
    

### 3\. Выполните шаги, чтобы завершить рабочий процесс

![Схема шагов](https://mintcdn.com/dripart/SIDaLac8vBogzwm7/images/tutorial/image/qwen/qwen_image_edit.jpg?fit=max&auto=format&n=SIDaLac8vBogzwm7&q=85&s=98a706bfa8f1578a4dfd7f2a0a415926)

  1. Загрузка моделей 
     * Убедитесь, что узел `Load Diffusion Model` загружает `qwen_image_edit_fp8_e4m3fn.safetensors`
     * Убедитесь, что узел `Load CLIP` загружает `qwen_2.5_vl_7b_fp8_scaled.safetensors`
     * Убедитесь, что узел `Load VAE` загружает `qwen_image_vae.safetensors`
  2. Загрузка изображения 
     * Убедитесь, что узел `Load Image` загружает изображение для редактирования
  3. Установка промпта 
     * Задайте промпт в узле `CLIP Text Encoder`
  4. Узел Scale Image to Total Pixels масштабирует входное изображение до общего количества в один миллион пикселей, 
     * в основном чтобы избежать потери качества выходных изображений из-за слишком больших входных изображений, например 2048x2048
     * если вы знаете размер своего входного изображения, можете обойти этот узел с помощью `Ctrl+B`
  5. Если вы хотите использовать 4-шаговую Lightning LoRA для ускорения генерации изображений, выберите узел `LoraLoaderModelOnly` и нажмите `Ctrl+B`, чтобы включить его
  6. Для настроек `steps` и `cfg` узла KSampler мы добавили примечание под узлом, где можно подобрать оптимальные параметры
  7. Нажмите кнопку `Queue` или используйте сочетание клавиш `Ctrl(cmd) + Enter`, чтобы запустить рабочий процесс



## Qwen Image Edit 2509

Qwen-Image-Edit-2509 это следующая итерация Qwen-Image-Edit. Она сохраняет точное двуязычное редактирование текста исходной модели и добавляет приём нескольких изображений, более согласованные правки в серии изображений и поддержку ControlNet, поэтому можно редактировать одно изображение, ориентируясь на другие. ![Превью рабочего процесса Qwen Image Edit 2509](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/image_qwen_image_edit_2509-1.webp)

## Запустить в Comfy Cloud

Открыть в Comfy Cloud

## Скачать рабочий процесс

Скачайте JSON или найдите “Qwen Image Edit 2509” в Библиотеке шаблонов

**Входные материалы** Загрузите этот файл в соответствующий узел `LoadImage`:

## image_qwen_image_edit_2509_input_image.png

Узел `LoadImage` 78 · `image_qwen_image_edit_2509_input_image.png`

### Загрузка моделей

**Диффузионная модель**

  * [qwen_image_edit_2509_fp8_e4m3fn.safetensors](https://huggingface.co/Comfy-Org/Qwen-Image-Edit_ComfyUI/blob/main/split_files/diffusion_models/qwen_image_edit_2509_fp8_e4m3fn.safetensors)

**LoRA (необязательно, для ускорения за 4 шага через Lightning)**

  * [Qwen-Image-Edit-2509-Lightning-4steps-V1.0-bf16.safetensors](https://huggingface.co/lightx2v/Qwen-Image-Lightning/blob/main/Qwen-Image-Edit-2509/Qwen-Image-Edit-2509-Lightning-4steps-V1.0-bf16.safetensors)

**Текстовый энкодер**

  * [qwen_2.5_vl_7b_fp8_scaled.safetensors](https://huggingface.co/Comfy-Org/Qwen-Image_ComfyUI/blob/main/split_files/text_encoders/qwen_2.5_vl_7b_fp8_scaled.safetensors)

**VAE**

  * [qwen_image_vae.safetensors](https://huggingface.co/Comfy-Org/Qwen-Image_ComfyUI/blob/main/split_files/vae/qwen_image_vae.safetensors)

**Расположение моделей**
    
    
    📂 ComfyUI/
    ├── 📂 models/
    │   ├── 📂 diffusion_models/
    │   │   └── qwen_image_edit_2509_fp8_e4m3fn.safetensors
    │   ├── 📂 loras/
    │   │   └── Qwen-Image-Edit-2509-Lightning-4steps-V1.0-bf16.safetensors
    │   ├── 📂 vae/
    │   │   └── qwen_image_vae.safetensors
    │   └── 📂 text_encoders/
    │       └── qwen_2.5_vl_7b_fp8_scaled.safetensors
    

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/tutorials/image/qwen/qwen-image-edit.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/tutorials/image/qwen/qwen-image-edit)

[Qwen-Image-2512](https://docs.comfy.org/ru/tutorials/image/qwen/qwen-image-2512)[Qwen-Image-Edit-2511](https://docs.comfy.org/ru/tutorials/image/qwen/qwen-image-edit-2511)
