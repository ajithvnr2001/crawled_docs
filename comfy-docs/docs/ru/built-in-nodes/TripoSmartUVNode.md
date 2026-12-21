---
url: https://docs.comfy.org/ru/built-in-nodes/TripoSmartUVNode/
title: Tripo: \u0423\u043c\u043d\u0430\u044f UV-\u0440\u0430\u0437\u0432\u0451\u0440\u0442\u043a\u0430 - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-21T16:43:35.146737+00:00
---

# Tripo: Умная UV-развёртка - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/TripoSmartUVNode/

3d

# Tripo: Умная UV-развёртка - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Tripo: Smart UV заново разворачивает UV-развёртку модели и переназначает её текстуры, риг и анимацию на новую развёртку.

Копировать страницуКопировать страницу

Tripo: Smart UV заново разворачивает UV-развёртку модели и переназначает её текстуры, риг и анимацию на новую развёртку. Используйте этот узел, когда исходная UV-развёртка модели непригодна, например после ретопологии или когда требуется переделать швы текстуры. Входная модель не должна превышать 80 000 треугольников (квад считается за два), поэтому сначала уменьшите более крупные модели с помощью Tripo: Retopology или параметра `face_limit`.

> **Примечание:** Tripo хранит записи о задачах на своих серверах не более 7 дней (действует с 1 декабря 2026 г.). ID задачи, созданный раньше этого срока, больше не может быть обработан, поэтому повторный запуск сохранённого workflow после истечения этого окна завершится ошибкой на этом узле. Повторно запустите вышестоящие узлы Tripo, создавшие задачу, или повторно импортируйте загруженную модель с помощью **Tripo: Import Model**. Скачайте модель до истечения этого срока: просроченный ресурс невозможно восстановить из записи задачи.

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`model_task_id`| ID задачи модели, которую нужно заново развернуть. Используйте ID задачи модели из узла генерации Tripo (`text_to_model`, `image_to_model` или `multiview_to_model`) либо из Tripo: Retopology или Tripo: Import Model, которые тоже возвращают ID задачи модели. Вход также принимает ID задач rig, retarget и segment, но эндпоинт Smart UV может их отклонить.| MODEL_TASK_ID| Да| ID задачи Tripo  
`bake`| Запечь существующие текстуры на новую UV-развёртку. Если выключено, запекание пропускается и возвращается модель без цветовых текстур (по умолчанию: True).| BOOLEAN| Да| `True`  
`False`  
  
## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`task_id модели`| ID задачи завершённой UV-задачи. Может передаваться другим узлам Tripo, например Tripo: Texture.| MODEL_TASK_ID  
`GLB`| Модель в формате исходной модели: FBX, если источник в формате FBX (например, сетка из квадов), иначе GLB. Выходы GLB и FBX содержат один и тот же файл.| FILE_3D_GLB  
`FBX`| Модель в формате исходной модели: FBX, если источник в формате FBX (например, сетка из квадов), иначе GLB. Выходы GLB и FBX содержат один и тот же файл.| FILE_3D_FBX  
`Атлас UV`| Отрисованная UV-развёртка модели в виде изображения.| IMAGE  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/TripoSmartUVNode/ru.md)

* * *

**Source fingerprint (SHA-256):** `97351560ee1d174d69ab6a785231bb4419727aa58c824623aa1b2a073a3aa0eb`

Последнее изменение 21 декабря 2026 г.

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/TripoSmartUVNode.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/TripoSmartUVNode)

[Карты PBR-материалов Patina](https://docs.comfy.org/ru/built-in-nodes/PatinaPBRMapsNode)[Meshy: Изображение в рельеф](https://docs.comfy.org/ru/built-in-nodes/MeshyImageToReliefNode)
