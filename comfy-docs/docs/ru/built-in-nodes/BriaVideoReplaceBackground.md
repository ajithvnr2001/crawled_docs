---
url: https://docs.comfy.org/ru/built-in-nodes/BriaVideoReplaceBackground/
title: Bria Video \u0417\u0430\u043c\u0435\u043d\u0430 \u0424\u043e\u043d\u0430 - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:09.238542+00:00
---

# Bria Video Замена Фона - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/BriaVideoReplaceBackground/

Bria

# Bria Video Замена Фона - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Этот узел заменяет фон видео на предоставленное изображение или видео с помощью API Bria.

Копировать страницуКопировать страницу

Этот узел заменяет фон видео на предоставленное изображение или видео с помощью API Bria. Выходное видео сохраняет разрешение и частоту кадров переднего плана; фон с другим соотношением сторон растягивается для соответствия, поэтому совпадение соотношений сторон обеспечивает неискажённый результат.

## Входы

Параметр| Описание| Тип данных| Обязательность| Диапазон  
---|---|---|---|---  
`видео`| Видео переднего плана, у которого заменяется фон.| VIDEO| Да| -  
`фон-изображение`| Изображение фона для компоновки позади переднего плана. Укажите либо фоновое изображение, либо фоновое видео, но не оба.| IMAGE| Нет| -  
`фон-видео`| Фоновое видео для компоновки позади переднего плана. Укажите либо фоновое изображение, либо фоновое видео, но не оба.| VIDEO| Нет| -  
`seed`| Управляет тем, должен ли узел выполняться заново; результаты недетерминированы независимо от seed. (по умолчанию: 0)| INT| Да| от 0 до 2147483647  
  
**Примечание:** Необходимо указать ровно один из параметров `background_image` или `background_video` — но не оба и не ни одного. Видео переднего плана и фоновое видео (если используется) должны быть длительностью не более 60 секунд. При использовании `background_image` его альфа-канал удаляется перед обработкой.

## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`video`| Итоговое видео с заменённым фоном, закодированное как MP4 (H.264).| VIDEO  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/BriaVideoReplaceBackground/ru.md)

* * *

**Source fingerprint (SHA-256):** `c487cf7dd434b8523ce64f241c2171c82bb5e0abdc5c3ca3e8b1a1259aeab490`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/BriaVideoReplaceBackground.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/BriaVideoReplaceBackground)

[Bria Video Green Screen](https://docs.comfy.org/ru/built-in-nodes/BriaVideoGreenScreen)[ByteDance Seedance 2.5: из черновика в финальное видео](https://docs.comfy.org/ru/built-in-nodes/ByteDance2DraftToFinalVideoNode)
