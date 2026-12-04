---
url: https://docs.comfy.org/ru/built-in-nodes/RenderUVAtlas/
title: \u0420\u0435\u043d\u0434\u0435\u0440 UV-\u0430\u0442\u043b\u0430\u0441\u0430 - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:55.999872+00:00
---

# Рендер UV-атласа - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/RenderUVAtlas/

Texturing

# Рендер UV-атласа - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Отрендеривает UV-развёртку меша в виде изображения.

Копировать страницуКопировать страницу

Отрендеривает UV-развёртку меша в виде изображения. Каждый связный UV-регион (остров) заполняется отдельным цветом, а границы островов обводятся чёрным на тёмно-сером фоне.

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`mesh`| 3D-меш, для которого будет отрендерена UV-развёртка. Меш должен иметь UV-координаты; иначе узел выдаёт ошибку “mesh has no UVs to render. Run UnwrapMesh first.”| MESH| Да| -  
`resolution`| Ширина и высота в пикселях отрендеренного квадратного изображения (по умолчанию: 1024).| INT| Да| от 64 до 4096 (шаг 64)  
  
Примечание: Если меш содержит размерность пакета (3D-массивы UV или граней), рендерится только первый элемент пакета.

## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`image`| Отрендеренное изображение UV-атласа, возвращаемое как пакет из одного изображения. Каждый UV-остров окрашен, а границы островов обведены чёрным.| IMAGE  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/RenderUVAtlas/ru.md)

* * *

**Source fingerprint (SHA-256):** `b462101036418350390ffed621e583c6de14d5ea34d1e427342dc44ec3fd1922`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/RenderUVAtlas.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/RenderUVAtlas)

[Текстуры сетки в изображение](https://docs.comfy.org/ru/built-in-nodes/MeshTextureToImage)[Кондиционирование UltraTex](https://docs.comfy.org/ru/built-in-nodes/UltraTexConditioning)
