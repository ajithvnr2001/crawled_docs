---
url: https://docs.comfy.org/ru/built-in-nodes/ShuffleVideoDataset/
title: \u041f\u0435\u0440\u0435\u043c\u0435\u0448\u0430\u0442\u044c \u0421\u043f\u0438\u0441\u043e\u043a \u0412\u0438\u0434\u0435\u043e - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:47:07.933932+00:00
---

# Перемешать Список Видео - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/ShuffleVideoDataset/

Batch

# Перемешать Список Видео - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Этот узел принимает список видео и произвольно переупорядочивает их.

Копировать страницуКопировать страницу

Этот узел принимает список видео и произвольно переупорядочивает их. Для воспроизводимости перемешивания используется случайное зерно, поэтому одно и то же зерно всегда дает одинаковый порядок вывода.

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`видео`| Список видео для перетасовки.| VIDEO| Да| List of video inputs  
`seed`| Случайное зерно для перетасовки (по умолчанию: 0).| INT| Нет| от 0 до 18446744073709551615  
Примечание: значение зерна перед использованием сокращается по модулю 4294967295 (2^32 - 1). В результате зерна, отличающиеся на кратное 4294967295, дают одинаковый порядок вывода.| | | |   
  
## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`видео`| Перетасованный список видео в случайном порядке.| VIDEO  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/ShuffleVideoDataset/ru.md)

* * *

**Source fingerprint (SHA-256):** `0bd32b664197d3bbd4c53f65e29ef38fba836579f07f05cb7fb85f3b8a1024ac`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/ShuffleVideoDataset.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/ShuffleVideoDataset)

[wanBlockSwap](https://docs.comfy.org/ru/built-in-nodes/wanBlockSwap)[Перемешать Пары Видео-Текст](https://docs.comfy.org/ru/built-in-nodes/ShuffleVideoTextDataset)
