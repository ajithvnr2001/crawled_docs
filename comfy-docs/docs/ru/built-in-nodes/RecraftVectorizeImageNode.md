---
url: https://docs.comfy.org/ru/built-in-nodes/RecraftVectorizeImageNode/
title: Recraft \u0412\u0435\u043a\u0442\u043e\u0440\u0438\u0437\u0430\u0446\u0438\u044f \u0418\u0437\u043e\u0431\u0440\u0430\u0436\u0435\u043d\u0438\u044f - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:54.201277+00:00
---

# Recraft Векторизация Изображения - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/RecraftVectorizeImageNode/

Recraft

# Recraft Векторизация Изображения - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Создаёт SVG-векторную графику из входного изображения.

Копировать страницуКопировать страницу

Создаёт SVG-векторную графику из входного изображения. Этот узел преобразует растровые изображения в масштабируемый векторный формат, отправляя каждое изображение в Recraft API и возвращая результаты в одном выходе SVG. Этот выход содержит отдельный SVG-документ для каждого обработанного изображения; документы не объединяются в один.

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`изображение`| Входное изображение для преобразования в формат SVG. Поддерживает пакетную обработку нескольких изображений.| IMAGE| Да| -  
`версия`| Версия векторизатора: `v1` — стандартная версия, а `v1_pro` (Vectorizer Pro) даёт более чистые SVG с плавными кривыми, прямыми линиями и острыми углами; лучше всего подходит для надписей и сложных форм (по умолчанию: “v1”).| COMBO| Нет| ”v1"  
"v1_pro”  
`shape_stacking`| Способ наложения фигур в SVG: `hierarchical` накладывает фигуры друг на друга; `cut_out` создаёт фигуры, которые никогда не перекрываются, для плоттеров, виниловых резаков и трафаретной печати (по умолчанию: “hierarchical”).| COMBO| Нет| ”hierarchical"  
"cut_out”  
  
## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`SVG`| Сгенерированная векторная графика. Единый выход SVG содержит отдельный SVG-документ для каждого обработанного изображения.| SVG  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/RecraftVectorizeImageNode/ru.md)

* * *

**Source fingerprint (SHA-256):** `b7f8245de0597e8d3ceeef5a15b378e0903965a7e15c1825cacdf2387b278c7e`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/RecraftVectorizeImageNode.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/RecraftVectorizeImageNode)

[Recraft V4: текст в вектор](https://docs.comfy.org/ru/built-in-nodes/RecraftV4TextToVectorNode)[Reve Создание изображения](https://docs.comfy.org/ru/built-in-nodes/ReveImageCreateNode)
