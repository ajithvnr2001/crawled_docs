---
url: https://docs.comfy.org/ru/built-in-nodes/Tencent3DTextureEditNode/
title: Hunyuan3D: \u0420\u0435\u0434\u0430\u043a\u0442\u0438\u0440\u043e\u0432\u0430\u043d\u0438\u0435 3D-\u0442\u0435\u043a\u0441\u0442\u0443\u0440\u044b - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:47:10.747010+00:00
---

# Hunyuan3D: Редактирование 3D-текстуры - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/Tencent3DTextureEditNode/

Tencent

# Hunyuan3D: Редактирование 3D-текстуры - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Этот узел использует API Tencent Hunyuan3D для редактирования текстур 3D-модели.

Копировать страницуКопировать страницу

Этот узел использует API Tencent Hunyuan3D для редактирования текстур 3D-модели. Вы предоставляете 3D-модель и текстовое описание желаемых изменений, а узел возвращает новую версию модели с перерисованными текстурами в соответствии с вашим запросом.

## Входные параметры

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`model_3d`| 3D-модель в формате FBX. Модель должна содержать менее 100 000 полигонов.| FILE3D| Да| FBX, Любой  
`prompt`| Описывает редактирование текстуры. Поддерживается до 1024 символов UTF-8.| STRING| Да|   
`seed`| Сид управляет тем, следует ли перезапускать узел; результаты недетерминированы независимо от сида. (по умолчанию: 0)| INT| Нет| от 0 до 2147483647  
  
**Примечание:** Входной параметр `model_3d` должен быть файлом в формате FBX. Другие форматы 3D-файлов не поддерживаются этим узлом.

## Выходные параметры

Имя выхода| Описание| Тип данных  
---|---|---  
`GLB`| Обработанная 3D-модель в формате GLB.| FILE3D  
`OBJ`| Обработанная 3D-модель в формате OBJ.| FILE3D  
`texture_image`| Вновь сгенерированное изображение текстуры для 3D-модели.| IMAGE  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/Tencent3DTextureEditNode/ru.md)

* * *

**Source fingerprint (SHA-256):** `c8e81fcfc24707746b8d1291d31aff325523cd93a627b896402ce1b5a96c7e87`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/Tencent3DTextureEditNode.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/Tencent3DTextureEditNode)

[Hunyuan3D: 3D Part](https://docs.comfy.org/ru/built-in-nodes/Tencent3DPartNode)[Hunyuan3D: Изображение(я) в модель (Pro)](https://docs.comfy.org/ru/built-in-nodes/TencentImageToModelNode)
