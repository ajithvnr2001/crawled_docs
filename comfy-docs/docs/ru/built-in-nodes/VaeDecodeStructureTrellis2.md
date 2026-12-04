---
url: https://docs.comfy.org/ru/built-in-nodes/VaeDecodeStructureTrellis2/
title: \u0414\u0435\u043a\u043e\u0434\u0438\u0440\u043e\u0432\u0430\u043d\u0438\u0435 \u0441\u0442\u0440\u0443\u043a\u0442\u0443\u0440\u044b Trellis2 VAE - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:47:18.623568+00:00
---

# Декодирование структуры Trellis2 VAE - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/VaeDecodeStructureTrellis2/

Trellis

# Декодирование структуры Trellis2 VAE - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Этот узел преобразует скрытые представления структуры Trellis в трехмерную воксельную сетку с помощью декодера структуры VAE.

Копировать страницуКопировать страницу

Этот узел преобразует скрытые представления структуры Trellis в трехмерную воксельную сетку с помощью декодера структуры VAE. Он использует только первые 8 каналов скрытого представления, восстанавливает заполнение вокселей и изменяет разрешение результата на 32 или 64 по запросу.

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`samples`| Скрытое представление структуры для декодирования. Для декодирования используются только первые 8 каналов скрытого представления.| LATENT| Да| -  
`vae`| VAE, декодер структуры которого преобразует скрытое представление в воксельную сетку. Декодирование выполняется пакетами.| VAE| Да| -  
`resolution`| Целевое пространственное разрешение выходной воксельной сетки (по умолчанию: “32”). Если декодированная сетка имеет другое разрешение, она уменьшается до требуемого.| COMBO| Да| ”32"  
"64”  
  
Примечание. Если разрешение декодированной воксельной сетки отличается от выбранного `resolution`, сетка уменьшается с помощью 3D-максимального пулинга до требуемого размера.

## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`voxel`| Бинарная воксельная сетка заполнения в виде тензора с плавающей точкой формы [batch, depth, height, width]. Значения равны 1.0 для занятых вокселей и 0.0 для пустых вокселей.| VOXEL  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/VaeDecodeStructureTrellis2/ru.md)

* * *

**Source fingerprint (SHA-256):** `37764ef7351b3619d4cddb57b11d9a0da24dadeedc0fc0f70d089038d37e03b0`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/VaeDecodeStructureTrellis2.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/VaeDecodeStructureTrellis2)

[Декодирование формы Trellis2 VAE](https://docs.comfy.org/ru/built-in-nodes/VaeDecodeShapeTrellis)[Декодирование текстуры Trellis2 VAE](https://docs.comfy.org/ru/built-in-nodes/VaeDecodeTextureTrellis)
