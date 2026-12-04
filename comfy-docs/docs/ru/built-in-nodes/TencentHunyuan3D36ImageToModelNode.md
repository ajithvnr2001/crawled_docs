---
url: https://docs.comfy.org/ru/built-in-nodes/TencentHunyuan3D36ImageToModelNode/
title: TencentHunyuan3D36ImageToModelNode - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:47:10.915345+00:00
---

# TencentHunyuan3D36ImageToModelNode - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/TencentHunyuan3D36ImageToModelNode/

3d

# TencentHunyuan3D36ImageToModelNode - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Создайте текстурированную 3D-модель из одного или нескольких изображений с помощью Hunyuan3D 3.6 (Hy3D 3.6).

Копировать страницуКопировать страницу

Создайте текстурированную 3D-модель из одного или нескольких изображений с помощью Hunyuan3D 3.6 (Hy3D 3.6). Требуется вид спереди; для улучшения результата можно подключить до трёх дополнительных видов.

## Входы

### Общие входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`image`| Вид объекта спереди.| IMAGE| Да| -  
`image_left`| Вид объекта слева. Необязательно.| IMAGE| Нет| -  
`image_right`| Вид объекта справа. Необязательно.| IMAGE| Нет| -  
`image_back`| Вид объекта сзади. Необязательно.| IMAGE| Нет| -  
`face_count`| Приблизительное целевое количество граней; результат может отличаться. (по умолчанию: 500000)| INT| Да| от 1000 до 2000000  
`generate_type`| Что генерирует узел. `"Geometry"` возвращает только сетку без текстуры в формате GLB.| DYNAMIC_COMBO| Да| `"Normal"`  
`"Geometry"`  
`seed`| Сид определяет, должен ли узел выполняться повторно; результаты недетерминированы независимо от сида. (по умолчанию: 42)| INT| Да| от 0 до 2147483647  
  
### Входы “Normal”

Эти входы отображаются, когда для `generate_type` задано значение `"Normal"`.

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`texture_resolution`| Разрешение генерируемых текстур. (по умолчанию: `"4k"`)| COMBO| Да| `"2k"`  
`"4k"`  
`"8k"`  
`pbr`| Генерировать карты материалов на основе физически корректного рендеринга (PBR). (по умолчанию: False)| BOOLEAN| Да| True  
False  
`bake_lighting`| Запекать освещение и тени в текстуру. При выключении сохраняются плоские базовые цвета, которые корректно освещаются в 3D-приложениях. (по умолчанию: False)| BOOLEAN| Да| True  
False  
  
**Ограничения:**

  * Каждое изображение перед загрузкой уменьшается максимум до 4900 пикселей по длинной стороне; при этом после этого каждая сторона должна оставаться не менее 128 пикселей.
  * Подключение любого из `image_left`, `image_right` или `image_back` переключает запрос в режим нескольких видов.
  * `face_count` — это только приблизительная цель; возвращённая сетка может иметь другое количество граней.
  * Если для `generate_type` задано значение `"Geometry"`, заполняется только выход GLB; выходы OBJ и текстур остаются пустыми.



## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`GLB`| Сгенерированная модель в формате GLB.| FILE3DGLB  
`OBJ`| Сгенерированная модель в формате OBJ вместе с её текстурами. Пусто при генерации только геометрии.| FILE3DOBJ  
`texture_image`| Текстура базового цвета.| IMAGE  
`metallic`| Карта металличности. Пусто при генерации только геометрии; чёрное изображение 1x1, если у результата OBJ нет карты металличности.| IMAGE  
`normal`| Карта нормалей. Пусто при генерации только геометрии; чёрное изображение 1x1, если у результата OBJ нет карты нормалей.| IMAGE  
`roughness`| Карта шероховатости. Пусто при генерации только геометрии; чёрное изображение 1x1, если у результата OBJ нет карты шероховатости.| IMAGE  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/TencentHunyuan3D36ImageToModelNode/ru.md)

* * *

**Source fingerprint (SHA-256):** `0e256e70748dd22eeae7c89c2d9b3cfaf391631301d31d011913b27a5f5f2407`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/TencentHunyuan3D36ImageToModelNode.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/TencentHunyuan3D36ImageToModelNode)

[Meshy: Текстурирование модели (N1)](https://docs.comfy.org/ru/built-in-nodes/MeshyTextureN1Node)[TencentHunyuan3D36TextToModelNode](https://docs.comfy.org/ru/built-in-nodes/TencentHunyuan3D36TextToModelNode)
