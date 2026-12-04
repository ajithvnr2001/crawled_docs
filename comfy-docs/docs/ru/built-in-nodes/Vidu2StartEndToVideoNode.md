---
url: https://docs.comfy.org/ru/built-in-nodes/Vidu2StartEndToVideoNode/
title: Vidu2 \u0413\u0435\u043d\u0435\u0440\u0430\u0446\u0438\u044f \u0432\u0438\u0434\u0435\u043e \u043f\u043e \u043d\u0430\u0447\u0430\u043b\u044c\u043d\u043e\u043c\u0443 \u0438 \u043a\u043e\u043d\u0435\u0447\u043d\u043e\u043c\u0443 \u043a\u0430\u0434\u0440\u0430\u043c - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:47:19.918927+00:00
---

# Vidu2 Генерация видео по начальному и конечному кадрам - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/Vidu2StartEndToVideoNode/

Vidu

# Vidu2 Генерация видео по начальному и конечному кадрам - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Этот узел генерирует видео путем интерполяции между заданным начальным и конечным кадром, руководствуясь текстовой подсказкой.

Копировать страницуКопировать страницу

Этот узел генерирует видео путем интерполяции между заданным начальным и конечным кадром, руководствуясь текстовой подсказкой. Он использует указанную модель Vidu для создания плавного перехода между двумя изображениями в течение заданной длительности.

## Входные параметры

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`model`| Модель Vidu, используемая для генерации видео.| COMBO| Да| `"viduq2-pro-fast"`  
`"viduq2-pro"`  
`"viduq2-turbo"`  
`first_frame`| Начальное изображение для видеопоследовательности. Допускается только одно изображение.| IMAGE| Да| -  
`end_frame`| Конечное изображение для видеопоследовательности. Допускается только одно изображение.| IMAGE| Да| -  
`prompt`| Текстовое описание, направляющее генерацию видео (максимум 2000 символов).| STRING| Да| -  
`duration`| Длительность генерируемого видео в секундах (по умолчанию: 5).| INT| Нет| от 2 до 8  
`seed`| Число, используемое для инициализации случайной генерации для воспроизводимых результатов (по умолчанию: 1).| INT| Нет| от 0 до 2147483647  
`resolution`| Разрешение выходного видео.| COMBO| Нет| `"720p"`  
`"1080p"`  
`movement_amplitude`| Амплитуда движения объектов в кадре.| COMBO| Нет| `"auto"`  
`"small"`  
`"medium"`  
`"large"`  
  
**Примечание:** Изображения `first_frame` и `end_frame` должны иметь схожие соотношения сторон. Узел проверит, что их соотношения сторон находятся в относительном диапазоне от 0,8 до 1,25.

## Выходные данные

Имя выхода| Описание| Тип данных  
---|---|---  
`output`| Сгенерированный видеофайл.| VIDEO  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/Vidu2StartEndToVideoNode/ru.md)

* * *

**Source fingerprint (SHA-256):** `0a2a125fcb0a519e3aa98ed846f0c7bdc14644a27aaaab3953d55945f787de2a`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/Vidu2StartEndToVideoNode.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/Vidu2StartEndToVideoNode)

[Vidu2: генерация видео по референсам](https://docs.comfy.org/ru/built-in-nodes/Vidu2ReferenceVideoNode)[Vidu2 Генерация видео по тексту](https://docs.comfy.org/ru/built-in-nodes/Vidu2TextToVideoNode)
