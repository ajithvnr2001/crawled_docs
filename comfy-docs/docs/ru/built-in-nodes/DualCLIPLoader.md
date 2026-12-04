---
url: https://docs.comfy.org/ru/built-in-nodes/DualCLIPLoader/
title: \u0414\u0432\u043e\u0439\u043d\u043e\u0439 \u0437\u0430\u0433\u0440\u0443\u0437\u0447\u0438\u043a CLIP - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:18.165882+00:00
---

# Двойной загрузчик CLIP - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/DualCLIPLoader/

Loaders

# Двойной загрузчик CLIP - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Узел DualCLIPLoader предназначен для одновременной загрузки двух моделей CLIP, что упрощает выполнение операций

Копировать страницуКопировать страницу

Узел DualCLIPLoader предназначен для одновременной загрузки двух моделей CLIP, что упрощает выполнение операций, требующих интеграции или сравнения признаков обеих моделей. Этот узел обнаружит модели, расположенные в папке `ComfyUI/models/text_encoders`.

## Входы

Параметр| Описание| Comfy dtype  
---|---|---  
`clip_name1`| Указывает имя первой загружаемой модели CLIP. Этот параметр важен для идентификации и извлечения правильной модели из предопределенного списка доступных моделей CLIP.| COMBO[STRING]  
`clip_name2`| Указывает имя второй загружаемой модели CLIP. Этот параметр позволяет загрузить вторую отдельную модель CLIP для сравнительного или интегративного анализа вместе с первой моделью.| COMBO[STRING]  
`тип`| Выберите из “sdxl”, “sd3”, “flux” для адаптации к различным моделям.| `option`  
  
  * Порядок загрузки не влияет на выходной эффект



## Выходы

Параметр| Описание| Тип данных  
---|---|---  
`clip`| На выходе получается комбинированная модель CLIP, которая объединяет признаки или функциональные возможности двух указанных моделей CLIP.| CLIP  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/DualCLIPLoader/ru.md)

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/DualCLIPLoader.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/DualCLIPLoader)

[Загрузчик диффузоров](https://docs.comfy.org/ru/built-in-nodes/DiffusersLoader)[Загрузка модели интерполяции кадров](https://docs.comfy.org/ru/built-in-nodes/FrameInterpolationModelLoader)
