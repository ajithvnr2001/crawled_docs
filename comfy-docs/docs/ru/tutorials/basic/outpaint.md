---
url: https://docs.comfy.org/ru/tutorials/basic/outpaint/
title: Outpainting \u0432 ComfyUI: \u043a\u0430\u043a \u0440\u0430\u0441\u0448\u0438\u0440\u0438\u0442\u044c \u0438\u0437\u043e\u0431\u0440\u0430\u0436\u0435\u043d\u0438\u0435 \u0437\u0430 \u0435\u0433\u043e \u0433\u0440\u0430\u043d\u0438\u0446\u044b - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-03T08:49:25.701940+00:00
---

# Outpainting в ComfyUI: как расширить изображение за его границы - ComfyUI

> Source: https://docs.comfy.org/ru/tutorials/basic/outpaint/

## На этой странице

Наверх

  * Об аутпейнтинге
  * Описание примера рабочего процесса outpainting в ComfyUI
    * Подготовка
    * 1\. Установка модели
    * 2\. Входное изображение
    * 3\. Рабочий процесс outpainting
    * Описание использования рабочего процесса outpainting
    * Узел Pad Image for outpainting
    * Входные параметры
    * Выходные параметры
    * Содержимое выходов узла



Базовые примеры

# Outpainting в ComfyUI: как расширить изображение за его границы

Копировать страницуКопировать страницу

Используйте узел Pad Image for Outpainting с моделью инпейтинга, чтобы увеличить холст и сохранить новые края согласованными с оригиналом.

Копировать страницуКопировать страницу

Это руководство познакомит вас с концепцией outpainting в генерации изображений с помощью ИИ и с тем, как создать рабочий процесс outpainting в ComfyUI. Мы рассмотрим:

  * использование рабочего процесса outpainting для расширения изображения
  * понимание и использование узлов, связанных с outpainting, в ComfyUI
  * освоение базового процесса outpainting



## Об аутпейнтинге

В генерации изображений с помощью ИИ часто возникают ситуации, когда у существующего изображения хорошая композиция, но область холста слишком мала, и требуется расширить холст, чтобы получить более масштабную сцену. Здесь на помощь приходит аутпейнтинг. В целом для него требуется содержимое, аналогичное [инпейтингу](https://docs.comfy.org/ru/tutorials/basic/inpaint), но мы используем другие узлы, чтобы **построить маску**. Применения аутпейнтинга включают:

  * **Расширение сцены:** расширение диапазона сцены исходного изображения, чтобы показать более полное окружение
  * **Корректировка композиции:** оптимизация общей композиции за счёт расширения холста
  * **Добавление содержимого:** добавление дополнительных связанных элементов сцены к исходному изображению



## Описание примера рабочего процесса outpainting в ComfyUI

### Подготовка

#### 1\. Установка модели

Скачайте следующий файл модели и сохраните его в каталог `ComfyUI/models/checkpoints`:

  * [512-inpainting-ema.safetensors](https://huggingface.co/Comfy-Org/stable_diffusion_2.1_repackaged/blob/main/512-inpainting-ema.safetensors)



#### 2\. Входное изображение

Подготовьте изображение, которое хотите расширить. В этом примере мы будем использовать следующее изображение: ![ComfyUI Outpainting Input Image](https://mintcdn.com/dripart/OltlUSVBSNcJsDMs/images/tutorial/basic/outpaint/input.png?fit=max&auto=format&n=OltlUSVBSNcJsDMs&q=85&s=70f072d92be155e740f8763e0265240f)

#### 3\. Рабочий процесс outpainting

Скачайте изображение ниже и **перетащите его в ComfyUI** , чтобы загрузить рабочий процесс: ![ComfyUI Outpainting Workflow](https://raw.githubusercontent.com/Comfy-Org/example_workflows/refs/heads/main/image/basic/outpaint.png)

Изображения, содержащие JSON рабочего процесса в своих метаданных, можно напрямую перетащить в ComfyUI или загрузить через меню `Workflows` -> `Open (ctrl+o)`.

### Описание использования рабочего процесса outpainting

![ComfyUI Outpainting Workflow Diagram](https://mintcdn.com/dripart/OltlUSVBSNcJsDMs/images/tutorial/basic/outpaint/outpainting_workflow.jpg?fit=max&auto=format&n=OltlUSVBSNcJsDMs&q=85&s=b56842f634fedc85c66bccd0ead52bb6) Ключевые шаги рабочего процесса outpainting:

  1. Загрузите локально установленный файл модели в узле `Load Checkpoint`
  2. Нажмите кнопку `Upload` в узле `Load Image`, чтобы загрузить ваше изображение
  3. Нажмите кнопку `Queue` или используйте сочетание клавиш `Ctrl + Enter`, чтобы выполнить генерацию изображения

В этом рабочем процессе мы в основном используем узел `Pad Image for outpainting`, чтобы управлять направлением и диапазоном расширения изображения. Фактически это рабочий процесс [Inpaint](https://docs.comfy.org/ru/tutorials/basic/inpaint), но для построения маски мы используем другие узлы.

### Узел Pad Image for outpainting

![Pad Image for outpainting Node](https://mintcdn.com/dripart/Rig0_LOInmwVbVSB/images/comfy_core/image/pad_image_for_outpainting.jpg?fit=max&auto=format&n=Rig0_LOInmwVbVSB&q=85&s=9a9eaf8b01a18692b50a684cbff5d8e1) Этот узел принимает входное изображение и выводит расширенное изображение с соответствующей маской, которая строится на основе параметров узла.

#### Входные параметры

Название параметра| Функция  
---|---  
`image`| Входное изображение  
`left`| Величина поля слева  
`top`| Величина поля сверху  
`right`| Величина поля справа  
`bottom`| Величина поля снизу  
`feathering`| Управляет плавностью перехода между исходным изображением и добавленными полями: чем выше значение, тем плавнее переход  
  
#### Выходные параметры

Название параметра| Функция  
---|---  
`image`| Выходной `image` представляет изображение с добавленными полями  
`mask`| Выходная `mask` обозначает область исходного изображения и область добавленных полей  
  
#### Содержимое выходов узла

После обработки узлом `Pad Image for outpainting` выходное изображение и предпросмотр маски выглядят так: ![Pad Image for outpainting Node Results](https://mintcdn.com/dripart/OltlUSVBSNcJsDMs/images/tutorial/basic/outpaint/pad_Image_for_outpainting_result.jpg?fit=max&auto=format&n=OltlUSVBSNcJsDMs&q=85&s=cc8fd3e8159dca0e8abf9def1bfe6d39) Соответствующие результаты на выходах:

  * Выход `Image`: расширенное изображение
  * Выход `Mask`: маска, отмечающая области расширения



Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/tutorials/basic/outpaint.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/tutorials/basic/outpaint)

[Инпейтинг](https://docs.comfy.org/ru/tutorials/basic/inpaint)[Увеличение](https://docs.comfy.org/ru/tutorials/basic/upscale)
