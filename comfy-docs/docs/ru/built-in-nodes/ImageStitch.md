---
url: https://docs.comfy.org/ru/built-in-nodes/ImageStitch/
title: \u0421\u0448\u0438\u0432\u0430\u043d\u0438\u0435 \u0438\u0437\u043e\u0431\u0440\u0430\u0436\u0435\u043d\u0438\u0439 - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:29.909984+00:00
---

# Сшивание изображений - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/ImageStitch/

Transform

# Сшивание изображений - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Этот узел позволяет объединить два изображения в заданном направлении (вверх, вниз, влево

Копировать страницуКопировать страницу

Этот узел позволяет объединить два изображения в заданном направлении (вверх, вниз, влево, вправо) с поддержкой выравнивания размеров и настройки промежутка между изображениями.

## Входы

Имя параметра| Описание| Тип данных| Тип входа| По умолч.| Диапазон  
---|---|---|---|---|---  
`изображение1`| Первое изображение для объединения| IMAGE| Обязательный| -| -  
`изображение2`| Второе изображение для объединения; если не указано, возвращается только первое изображение| IMAGE| Необязательный| None| -  
`направление`| Направление, в котором будет присоединено второе изображение: вправо, вниз, влево или вверх| STRING| Обязательный| right| right/down/left/up  
`совпадение размера изображения`| Изменять ли размер второго изображения, чтобы оно соответствовало размерам первого| BOOLEAN| Обязательный| True| True/False  
`ширина отступа`| Ширина промежутка между изображениями; должно быть четным числом| INT| Обязательный| 0| 0-1024  
`цвет отступа`| Цвет промежутка между объединяемыми изображениями| STRING| Обязательный| white| white/black/red/green/blue  
  
> Для параметра `spacing_color`: при использовании цветов, отличных от “white/black”, если `match_image_size` установлен в `false`, область заполнения будет залита черным цветом

## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`IMAGE`| Объединенное изображение| IMAGE  
  
## Пример рабочего процесса

В приведенном ниже рабочем процессе в качестве примера используются 3 входных изображения разного размера:

  * image1: 500x300
  * image2: 400x250
  * image3: 300x300

![workflow](https://mintcdn.com/dripart/r1WgNOrRhVXUBgky/images/built-in-nodes/ImageStitch/workflow.webp?fit=max&auto=format&n=r1WgNOrRhVXUBgky&q=85&s=d7fc26a57f9cfe0d2f6dfa1a3cad2ab6) **Первый узел объединения изображений**

  * `match_image_size`: false, изображения будут объединены в исходном размере
  * `direction`: up, `image2` будет размещено над `image1`
  * `spacing_width`: 20
  * `spacing_color`: black

Выходное изображение 1: ![output1](https://mintcdn.com/dripart/r1WgNOrRhVXUBgky/images/built-in-nodes/ImageStitch/output-1.webp?fit=max&auto=format&n=r1WgNOrRhVXUBgky&q=85&s=671f720ee4cca028cc03d8abe9aecac0) **Второй узел объединения изображений**

  * `match_image_size`: true, второе изображение будет масштабировано для соответствия высоте или ширине первого изображения
  * `direction`: right, `image3` появится с правой стороны
  * `spacing_width`: 20
  * `spacing_color`: white

Выходное изображение 2: ![output2](https://mintcdn.com/dripart/r1WgNOrRhVXUBgky/images/built-in-nodes/ImageStitch/output-2.webp?fit=max&auto=format&n=r1WgNOrRhVXUBgky&q=85&s=4ed7e7cbfcc3f1f35866b4472b2e517d)

> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/ImageStitch/ru.md)

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/ImageStitch.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/ImageStitch)

[Поворот изображения](https://docs.comfy.org/ru/built-in-nodes/ImageRotate)[Случайное кадрирование изображений](https://docs.comfy.org/ru/built-in-nodes/RandomCropImages)
