---
url: https://docs.comfy.org/ru/built-in-nodes/ReplaceVideoLatentFrames/
title: \u0417\u0430\u043c\u0435\u043d\u0438\u0442\u044c \u043a\u0430\u0434\u0440\u044b \u0432\u0438\u0434\u0435\u043e latent - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:55.894288+00:00
---

# Заменить кадры видео latent - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/ReplaceVideoLatentFrames/

Batch

# Заменить кадры видео latent - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

ReplaceVideoLatentFrames заменяет диапазон кадров в целевом латентном видео кадрами из исходного латентного видео, начиная с указанного индекса кадра.

Копировать страницуКопировать страницу

ReplaceVideoLatentFrames заменяет диапазон кадров в целевом латентном видео кадрами из исходного латентного видео, начиная с указанного индекса кадра. Если исходный латент не предоставлен, целевой латент возвращается без изменений. Узел поддерживает отрицательные индексы и выводит предупреждение, если исходные кадры не помещаются в целевой латент.

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`destination`| Целевой латент, в котором будут заменяться кадры.| LATENT| Да| -  
`source`| Исходный латент, предоставляющий кадры для вставки в целевой латент. Если не указан, целевой латент возвращается без изменений.| LATENT| Нет| -  
`index`| Начальный индекс кадра в целевом латенте, начиная с которого будут размещены кадры исходного латента. Отрицательные значения отсчитываются от конца (по умолчанию: 0).| INT| Да| -MAX_RESOLUTION до MAX_RESOLUTION  
  
**Ограничения:**

  * Отрицательный `index` корректируется путём его добавления к количеству кадров целевого латента, то есть он отсчитывается назад от конца целевого латента.
  * Если `index` указывает за пределы количества кадров целевого латента или если исходные кадры не помещаются в целевой латент начиная с `index`, выводится предупреждение и целевой латент возвращается без изменений.



## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`output`| Результирующее латентное видео после операции замены кадров. Если замена не может быть выполнена, целевой латент возвращается без изменений.| LATENT  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/ReplaceVideoLatentFrames/ru.md)

* * *

**Source fingerprint (SHA-256):** `5b98d875bdeaec63521bff19fecbc5510036c8b4f90322d8296b216688b557bf`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/ReplaceVideoLatentFrames.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/ReplaceVideoLatentFrames)

[Повторить партию латентов](https://docs.comfy.org/ru/built-in-nodes/RepeatLatentBatch)[EmptyChromaRadianceLatentImage](https://docs.comfy.org/ru/built-in-nodes/EmptyChromaRadianceLatentImage)
