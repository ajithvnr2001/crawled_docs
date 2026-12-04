---
url: https://docs.comfy.org/ru/built-in-nodes/TrimVideoLatent/
title: TrimVideoLatent - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:47:14.034379+00:00
---

# TrimVideoLatent - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/TrimVideoLatent/

Latent

# TrimVideoLatent - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Узел TrimVideoLatent удаляет кадры из начала латентного представления видео.

Копировать страницуКопировать страницу

Узел TrimVideoLatent удаляет кадры из начала латентного представления видео. Он принимает латентный видеосэмпл и отсекает указанное количество кадров с начала, возвращая оставшуюся часть видео. Это позволяет укоротить видеопоследовательности за счёт удаления начальных кадров.

## Входы

Параметр| Описание| Тип данных| Обязательность| Диапазон  
---|---|---|---|---  
`samples`| Входное латентное представление видео, содержащее кадры, которые требуется обрезать| LATENT| Да| -  
`обрезать_на`| Количество кадров для удаления с начала видео (по умолчанию: 0)| INT| Да| от 0 до 99999  
  
## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`output`| Обрезанное латентное представление видео, из начала которого удалено указанное количество кадров| LATENT  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/TrimVideoLatent/ru.md)

* * *

**Source fingerprint (SHA-256):** `33b7a899f2002e9a7008f2ca93de853c08dd0629a4c6867fb42aae4ec2eb864b`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/TrimVideoLatent.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/TrimVideoLatent)

[Установить маску шума латента](https://docs.comfy.org/ru/built-in-nodes/SetLatentNoiseMask)[Декодировать VAE](https://docs.comfy.org/ru/built-in-nodes/VAEDecode)
