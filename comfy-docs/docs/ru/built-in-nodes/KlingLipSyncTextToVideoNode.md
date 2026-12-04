---
url: https://docs.comfy.org/ru/built-in-nodes/KlingLipSyncTextToVideoNode/
title: Kling \u0421\u0438\u043d\u0445\u0440\u043e\u043d\u0438\u0437\u0430\u0446\u0438\u044f \u0433\u0443\u0431 \u0432 \u0432\u0438\u0434\u0435\u043e \u0441 \u0442\u0435\u043a\u0441\u0442\u043e\u043c - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:31.959208+00:00
---

# Kling Синхронизация губ в видео с текстом - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/KlingLipSyncTextToVideoNode/

Kling

# Kling Синхронизация губ в видео с текстом - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Узел Kling Lip Sync Text to Video синхронизирует движения губ в видеофайле с текстовой подсказкой.

Копировать страницуКопировать страницу

Узел Kling Lip Sync Text to Video синхронизирует движения губ в видеофайле с текстовой подсказкой. Он принимает входное видео и генерирует новое видео, в котором движения губ персонажа согласованы с предоставленным текстом. Узел использует синтез речи для создания естественной синхронизации речи.

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`видео`| Входной видеофайл для синхронизации губ. Высота/ширина видео должна быть от 720px до 1920px, длительность — от 2s до 10s, а размер — не более 100MB.| VIDEO| Да| -  
`текст`| Текстовое содержимое для генерации видео с синхронизацией губ. Обязательно, когда mode имеет значение text2video. Максимальная длина — 120 символов.| STRING| Да| -  
`голос`| Выбор голоса для аудио с синхронизацией губ (по умолчанию: “Melody”). Включает варианты голосов на английском и китайском языках.| COMBO| Нет| ”Melody"  
"Sunny"  
"Sage"  
"Ace"  
"Blossom"  
"Peppy"  
"Dove"  
"Shine"  
"Anchor"  
"Lyric"  
"Tender"  
"Siren"  
"Zippy"  
"Bud"  
"Sprite"  
"Candy"  
"Beacon"  
"Rock"  
"Titan"  
"Grace"  
"Helen"  
"Lore"  
"Crag"  
"Prattle"  
"Hearth"  
"The Reader"  
"Commercial Lady"  
"阳光少年"  
"懂事小弟"  
"运动少年"  
"青春少女"  
"温柔小妹"  
"元气少女"  
"阳光男生"  
"幽默小哥"  
"文艺小哥"  
"甜美邻家"  
"温柔姐姐"  
"职场女青"  
"活泼男童"  
"俏皮女童"  
"稳重老爸"  
"温柔妈妈"  
"严肃上司"  
"优雅贵妇"  
"慈祥爷爷"  
"唠叨爷爷"  
"唠叨奶奶"  
"和蔼奶奶"  
"东北老铁"  
"重庆小伙"  
"四川妹子"  
"潮汕大叔"  
"台湾男生"  
"西安掌柜"  
"天津姐姐"  
"新闻播报男"  
"译制片男"  
"撒娇女友"  
"刀片烟嗓"  
"乖巧正太”  
`скорость_голоса`| Скорость речи. Допустимый диапазон: 0.8~2.0, с точностью до одного знака после запятой. (по умолчанию: 1)| FLOAT| Нет| 0.8-2.0  
  
**Требования к видео:**

  * Размер видеофайла не должен превышать 100MB
  * Высота/ширина должна быть от 720px до 1920px
  * Длительность должна быть от 2s до 10s



## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`output`| Сгенерированное видео с аудио, синхронизированным с движением губ| VIDEO  
`video_id`| Уникальный идентификатор сгенерированного видео| STRING  
`duration`| Информация о длительности сгенерированного видео| STRING  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/KlingLipSyncTextToVideoNode/ru.md)

* * *

**Source fingerprint (SHA-256):** `28a7be92d7e8a57efeb7e2913124e4373dfc75fbdba6ff7036fafb3a8ae43a60`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/KlingLipSyncTextToVideoNode.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/KlingLipSyncTextToVideoNode)

[Kling синхронизация губ в видео с аудио](https://docs.comfy.org/ru/built-in-nodes/KlingLipSyncAudioToVideoNode)[Kling: управление движением](https://docs.comfy.org/ru/built-in-nodes/KlingMotionControl)
