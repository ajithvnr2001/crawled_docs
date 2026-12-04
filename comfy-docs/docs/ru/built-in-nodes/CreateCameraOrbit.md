---
url: https://docs.comfy.org/ru/built-in-nodes/CreateCameraOrbit/
title: \u0421\u043e\u0437\u0434\u0430\u0442\u044c \u043e\u0440\u0431\u0438\u0442\u0443 \u043a\u0430\u043c\u0435\u0440\u044b - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:16.245425+00:00
---

# Создать орбиту камеры - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/CreateCameraOrbit/

3d

# Создать орбиту камеры - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Создаёт риг камер вокруг цели первой камеры: по умолчанию — круговой облёт (turntable), наклонный облёт, если задан pitch, и, опционально

Копировать страницуКопировать страницу

Создаёт риг камер вокруг цели первой камеры: по умолчанию — круговой облёт (turntable), наклонный облёт, если задан `pitch`, и, опционально, виды строго вниз и вверх. Render Mesh рендерит одно изображение на камеру, а Bake Texture From Views проецирует их обратно на меш.

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`camera_info`| Первая камера орбиты. Если задан список камер, орбита создаётся вокруг каждой камеры из списка.| LOAD3D_CAMERA| Да| -  
`количество`| Количество камер, равномерно распределённых вдоль облёта. По умолчанию: 4.| INT| Да| от 1 до 64  
`yaw`| Общий поворот вокруг цели в направлении yaw узла Create Camera Info. Полные обороты останавливаются за один шаг до первой камеры; остальные облёты заканчиваются на последней камере. По умолчанию: 360.0.| FLOAT| Да| от -720.0 до 720.0 (шаг 1.0)  
`pitch`| Общий наклон над целью; положительное значение поднимается, как pitch в Create Camera Info; после 90 градусов камеры проходят через верхнюю точку. Полные обороты зацикливаются так же, как `yaw`. По умолчанию: 0.0.| FLOAT| Да| от -720.0 до 720.0 (шаг 1.0)  
`полюса`| Виды строго вниз и/или вверх на цель, добавляемые после орбиты. Верх их изображения направлен в сторону от первой камеры. По умолчанию: `"none"`.| COMBO| Да| `"none"`  
`"top"`  
`"bottom"`  
`"top and bottom"`  
  
## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`camera_info`| Список камер рига: сначала в порядке орбиты, затем виды с полюсов.| LOAD3D_CAMERA  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/CreateCameraOrbit/ru.md)

* * *

**Source fingerprint (SHA-256):** `b251efc969f8db7cf03527594be3bbd2af037f1ebb56bdf508bf264ddd9f8c08`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/CreateCameraOrbit.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/CreateCameraOrbit)

[Создать информацию о камере](https://docs.comfy.org/ru/built-in-nodes/CreateCameraInfo)[Получить 3D-компоненты](https://docs.comfy.org/ru/built-in-nodes/Get3DComponents)
