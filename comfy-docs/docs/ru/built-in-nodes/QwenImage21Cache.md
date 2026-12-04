---
url: https://docs.comfy.org/ru/built-in-nodes/QwenImage21Cache/
title: \u041a\u044d\u0448 Qwen Image 2.1 - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:51.226500+00:00
---

# Кэш Qwen Image 2.1 - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/QwenImage21Cache/

Qwen Image

# Кэш Qwen Image 2.1 - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Узел QwenImage21Cache настраивает KV-префиксный кэш модели Qwen-Image 2.1: где хранятся кэшированные ключи и значения и с какой точностью.

Копировать страницуКопировать страницу

Узел QwenImage21Cache настраивает KV-префиксный кэш модели Qwen-Image 2.1: где хранятся кэшированные ключи и значения и с какой точностью. Текстовые и эталонные токены вычисляются один раз и переиспользуются на шагах сэмплирования — именно это даёт основное ускорение в рабочих процессах редактирования, а данный узел позволяет обменять память на скорость или полностью отключить кэш. Этот узел помечен как экспериментальный.

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`model`| Модель Qwen-Image 2.1, для которой настраивается префиксный кэш.| MODEL| Да| -  
`device`| Где хранятся кэшированные ключи и значения. `"auto"` (по умолчанию) сначала использует свободную VRAM, а затем RAM; `"gpu"` сохраняет кэш в VRAM; `"cpu"` сохраняет его в RAM и предварительно подгружает в фоне вычислений, что почти не снижает скорость; `"off"` пересчитывает префикс на каждом шаге — это медленнее, но единственный способ полностью отключить кэш.| COMBO| Да| `"auto"`  
`"gpu"`  
`"cpu"`  
`"off"`  
`dtype`| Точность хранения кэша. `"default"` — без потерь; `"int8"` сокращает кэш вдвое при точности примерно как bf16; `"int4"` сокращает его в четыре раза, но примерно вдвое увеличивает ошибку на каждом шаге.| COMBO| Да| `"default"`  
`"int8"`  
`"int4"`  
  
Когда кэш не помещается, модель пересчитывает префикс вместо вытеснения слота другой ветви, поэтому слишком большой размер кэша снижает скорость, а не приводит к сбою запуска.

## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`MODEL`| Модель с применёнными устройством кэша и точностью, готовая к сэмплированию.| MODEL  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/QwenImage21Cache/ru.md)

* * *

**Source fingerprint (SHA-256):** `0c10cdb465d1ee4063273ffbb4913def3830f7e329694cd0a2e292d6f3c37ae4`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/QwenImage21Cache.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/QwenImage21Cache)

[CLIPTextEncodePixArtAlpha](https://docs.comfy.org/ru/built-in-nodes/CLIPTextEncodePixArtAlpha)[Кодирование текста Qwen Image 2.1](https://docs.comfy.org/ru/built-in-nodes/TextEncodeQwenImage21)
