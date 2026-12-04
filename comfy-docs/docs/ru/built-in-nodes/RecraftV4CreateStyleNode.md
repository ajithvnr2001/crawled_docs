---
url: https://docs.comfy.org/ru/built-in-nodes/RecraftV4CreateStyleNode/
title: Recraft V4: \u0441\u043e\u0437\u0434\u0430\u043d\u0438\u0435 \u0441\u0442\u0438\u043b\u044f - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:53.904208+00:00
---

# Recraft V4: создание стиля - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/RecraftV4CreateStyleNode/

Recraft

# Recraft V4: создание стиля - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Этот узел создаёт многоразовый стиль Recraft V4 на основе от 1 до 10 эталонных изображений.

Копировать страницуКопировать страницу

Этот узел создаёт многоразовый стиль Recraft V4 на основе от 1 до 10 эталонных изображений. Возвращаемый ID стиля работает с любой моделью Recraft V4 и V4.1 того же типа вывода (растрового или векторного) и может повторно использоваться на последующих этапах генерации изображений. Общий размер всех эталонных изображений ограничен 10 MB.

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`model`| Модель, для которой создаётся стиль. Standard и Pro используют один общий пул стилей: растровые стили работают с любой растровой моделью Recraft V4 и V4.1, векторные стили (*_vector) — с любой векторной моделью Recraft V4 и V4.1.| COMBO| Да| ”recraftv4_styles"  
"recraftv4_styles_vector"  
"recraftv4_styles_pro"  
"recraftv4_styles_pro_vector”  
`images`| Эталонные изображения, задающие стиль. Похожие эталонные изображения повышают точность совпадения, разнообразные — расширяют его. Расширяемый слот: подключите от 1 до 10 изображений (с `image_1` по `image_10`).| IMAGE| Да| 1 до 10 images  
  
### Примечания

  * Требуется как минимум одно эталонное изображение; если не передано ни одного, узел выдаёт ошибку.
  * Допускается не более 10 эталонных изображений; если передано больше, узел выдаёт ошибку.
  * Совокупный закодированный размер всех эталонных изображений не должен превышать 10 MB; если лимит превышен, узел выдаёт ошибку.
  * Каждое эталонное изображение уменьшается максимум до 2048×2048 пикселей и кодируется в WebP перед отправкой в Recraft API.
  * Модели, оканчивающиеся на `_vector`, создают векторные стили; остальные варианты создают растровые стили. Модели Standard и Pro используют одни и те же пулы стилей в пределах каждого типа вывода.



## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`style_id`| Уникальный идентификатор созданного стиля, который можно использовать с любой моделью Recraft V4 и V4.1 того же типа вывода.| STRING  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/RecraftV4CreateStyleNode/ru.md)

* * *

**Source fingerprint (SHA-256):** `7b907a975ed88dcca6bf1e0431ef7a9b561852ca7263a4f3298df980fe9431e5`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/RecraftV4CreateStyleNode.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/RecraftV4CreateStyleNode)

[Recraft: Текст в вектор](https://docs.comfy.org/ru/built-in-nodes/RecraftTextToVectorNode)[Recraft V4: текст в изображение](https://docs.comfy.org/ru/built-in-nodes/RecraftV4TextToImageNode)
