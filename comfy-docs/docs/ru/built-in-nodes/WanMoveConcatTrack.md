---
url: https://docs.comfy.org/ru/built-in-nodes/WanMoveConcatTrack/
title: WanMoveConcatTrack - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:47:23.260972+00:00
---

# WanMoveConcatTrack - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/WanMoveConcatTrack/

Move

# WanMoveConcatTrack - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Узел WanMoveConcatTrack объединяет два набора данных отслеживания движения в одну более длинную последовательность.

Копировать страницуКопировать страницу

Узел WanMoveConcatTrack объединяет два набора данных отслеживания движения в одну более длинную последовательность. Он работает путём соединения траекторий треков и масок видимости из входных треков по соответствующим измерениям. Если предоставлен только один вход треков, он просто передаёт эти данные без изменений.

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`tracks_1`| Первый набор данных отслеживания движения для объединения.| TRACKS| Да|   
`tracks_2`| Необязательный второй набор данных отслеживания движения. Если не предоставлен, `tracks_1` передаётся напрямую на выход.| TRACKS| Нет|   
  
## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`tracks`| Объединённые данные отслеживания движения, содержащие комбинированные `track_path` и `track_visibility` из входов. Возвращает `tracks_1` без изменений, когда `tracks_2` не подключён.| TRACKS  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/WanMoveConcatTrack/ru.md)

* * *

**Source fingerprint (SHA-256):** `0507c42dce5d481fe5dc5aa1116c9df279f236419f548ea3eff5d824d0d22653`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/WanMoveConcatTrack.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/WanMoveConcatTrack)

[GenerateTracks](https://docs.comfy.org/ru/built-in-nodes/GenerateTracks)[WanMoveTracksFromCoords](https://docs.comfy.org/ru/built-in-nodes/WanMoveTracksFromCoords)
