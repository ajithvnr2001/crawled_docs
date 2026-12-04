---
url: https://docs.comfy.org/ru/built-in-nodes/GetVideoComponents/
title: \u0418\u0437\u0432\u043b\u0435\u0447\u044c \u043a\u043e\u043c\u043f\u043e\u043d\u0435\u043d\u0442\u044b \u0432\u0438\u0434\u0435\u043e - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:24.450184+00:00
---

# Извлечь компоненты видео - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/GetVideoComponents/

Video

# Извлечь компоненты видео - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Узел Get Video Components извлекает все основные элементы из видеофайла.

Копировать страницуКопировать страницу

Узел Get Video Components извлекает все основные элементы из видеофайла. Он разделяет видео на отдельные кадры, извлекает аудиодорожку и предоставляет частоту кадров, битовую глубину и цветовое пространство видео. Это позволяет работать с каждым компонентом независимо для дальнейшей обработки или анализа.

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`видео`| Видео, из которого нужно извлечь компоненты.| VIDEO| Да| -  
  
## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`images`| Отдельные кадры, извлечённые из видео, в виде отдельных изображений.| IMAGE  
`audio`| Аудиодорожка, извлечённая из видео.| AUDIO  
`fps`| Частота кадров видео в кадрах в секунду.| FLOAT  
`bit_depth`| Битовая глубина видео.| COMBO  
`color_space`| Цветовое пространство видео.| COMBO  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/GetVideoComponents/ru.md)

* * *

**Source fingerprint (SHA-256):** `b57dbf1120105885d17361f07ec96c078aac9ae9a84beb63319885df679e4f81`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/GetVideoComponents.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/GetVideoComponents)

[Интерполяция кадров](https://docs.comfy.org/ru/built-in-nodes/FrameInterpolate)[Загрузить видео](https://docs.comfy.org/ru/built-in-nodes/LoadVideo)
