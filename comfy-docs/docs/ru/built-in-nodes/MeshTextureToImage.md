---
url: https://docs.comfy.org/ru/built-in-nodes/MeshTextureToImage/
title: \u0422\u0435\u043a\u0441\u0442\u0443\u0440\u044b \u0441\u0435\u0442\u043a\u0438 \u0432 \u0438\u0437\u043e\u0431\u0440\u0430\u0436\u0435\u043d\u0438\u0435 - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:40.878364+00:00
---

# Текстуры сетки в изображение - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/MeshTextureToImage/

Texturing

# Текстуры сетки в изображение - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Этот узел извлекает запечённые текстуры меша и возвращает их в виде отдельных изображений: базового цвета, металличности, шероховатости

Копировать страницуКопировать страницу

Этот узел извлекает запечённые текстуры меша и возвращает их в виде отдельных изображений: базового цвета, металличности, шероховатости, окклюзии и карты нормалей. Каналы текстуры, которые не были запечены, возвращаются в виде нейтральных значений по умолчанию — белый для окклюзии и однородный синий для карты нормалей.

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`сетка`| Меш, из которого извлекаются запечённые текстуры. У меша должна быть текстура базового цвета; меши, у которых есть только цвета вершин (например, после узла PaintMesh), не содержат текстуры, что вызывает ошибку.| MESH| Да| —  
  
Примечание: У меша должна быть запечённая текстура базового цвета. Если её нет, узел выдаёт ошибку и рекомендует сначала запустить BakeTextureFromVoxel. Если текстура metallic-roughness отсутствует, выходы `metallic` и `roughness` чёрные (0). Выход `occlusion` белый, если только меш не содержит запечённое ambient occlusion (у меша установлен флаг occlusion-in-metallic-roughness). Выход `normal_map` имеет однородный нейтральный синий цвет, если карта нормалей не была запечена.

## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`base_color`| Текстура базового цвета меша в виде изображения.| IMAGE  
`metallic`| Канал металличности из текстуры occlusion-roughness-metallic меша в виде изображения в градациях серого. Чёрный (0) означает неметаллический, белый (1) — полностью металлический. Чёрный, если текстура отсутствует.| IMAGE  
`roughness`| Канал шероховатости из текстуры occlusion-roughness-metallic меша в виде изображения в градациях серого. Чёрный, если текстура отсутствует.| IMAGE  
`occlusion`| Канал ambient occlusion из текстуры occlusion-roughness-metallic меша в виде изображения в градациях серого. Белый (без затенения), если ambient occlusion не был запечён.| IMAGE  
`normal_map`| Текстура карты нормалей меша. Однородная нейтральная карта нормалей (0.5, 0.5, 1.0, выглядит как однородный синий), если карта нормалей не была запечена.| IMAGE  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/MeshTextureToImage/ru.md)

* * *

**Source fingerprint (SHA-256):** `775fd50601ed9ebfc48abf1832c58acbac0f48b5faaebb5f7f46ae4a501278c4`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/MeshTextureToImage.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/MeshTextureToImage)

[Запечь текстуру из вокселей](https://docs.comfy.org/ru/built-in-nodes/BakeTextureFromVoxel)[Рендер UV-атласа](https://docs.comfy.org/ru/built-in-nodes/RenderUVAtlas)
