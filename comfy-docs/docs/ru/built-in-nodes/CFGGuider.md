---
url: https://docs.comfy.org/ru/built-in-nodes/CFGGuider/
title: CFG \u0413\u0438\u0434 - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:10.624609+00:00
---

# CFG Гид - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/CFGGuider/

Guiders

# CFG Гид - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Узел CFG Guider создает систему управления процессом семплирования при генерации изображений.

Копировать страницуКопировать страницу

Узел CFG Guider создает систему управления процессом семплирования при генерации изображений. Он принимает модель вместе с положительными и отрицательными conditioning, затем применяет коэффициент бесклассового управления (classifier-free guidance), чтобы направлять генерацию к желаемому контенту и избегать нежелательных элементов. Этот узел выводит объект guider, который можно использовать в узлах семплирования для управления направлением генерации изображений.

## Входы

Параметр| Описание| Тип данных| Обязательность| Диапазон  
---|---|---|---|---  
`модель`| Модель, используемая для управления генерацией| MODEL| Да| -  
`положительный`| Положительное conditioning, направляющее генерацию к желаемому контенту| CONDITIONING| Да| -  
`отрицательный`| Отрицательное conditioning, уводящее генерацию от нежелательного контента| CONDITIONING| Да| -  
`cfg`| Коэффициент бесклассового управления, определяющий, насколько сильно conditioning влияет на генерацию (по умолчанию: 8.0)| FLOAT| Да| 0.0 до 100.0  
  
## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`GUIDER`| Объект guider, который можно передавать в узлы семплирования для управления процессом генерации| GUIDER  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/CFGGuider/ru.md)

* * *

**Source fingerprint (SHA-256):** `73b57bfbb6d4fc083a8089bc0f786f82d03e0d7b2faeeb7a42b3d87e38047b9e`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/CFGGuider.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/CFGGuider)

[Основной гид](https://docs.comfy.org/ru/built-in-nodes/BasicGuider)[Переопределение CFG](https://docs.comfy.org/ru/built-in-nodes/CFGOverride)
