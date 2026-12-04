---
url: https://docs.comfy.org/ru/built-in-nodes/Pixal3DConditioning/
title: \u041a\u043e\u043d\u0434\u0438\u0446\u0438\u043e\u043d\u0438\u0440\u043e\u0432\u0430\u043d\u0438\u0435 Pixal3D - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:48.927680+00:00
---

# Кондиционирование Pixal3D - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/Pixal3DConditioning/

Trellis

# Кондиционирование Pixal3D - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Узел Pixal3DConditioning подготавливает кондиционирование изображения для конвейера генерации 3D Trellis2.

Копировать страницуКопировать страницу

Узел Pixal3DConditioning подготавливает кондиционирование изображения для конвейера генерации 3D Trellis2. Он использует vision-модель DINOv3 для извлечения визуальных признаков из входного изображения в двух разрешениях (512 и 1024), а затем организует их в карты признаков для каждого этапа, которые могут быть опционально улучшены моделью NAF. Информация о камере выводится из горизонтального угла обзора для построения матрицы проекционного преобразования, и узел выводит пару положительного кондиционирования (признаки, полученные из изображения, плюс данные проекции) и пару отрицательного кондиционирования (обнулённые тензоры признаков) для classifier-free guidance (управления без классификатора).

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`clip_vision_model`| DINOv3 ViT-L/16 ClipVision.| CLIP_VISION| Да| —  
`изображение`| Предварительно обработанное изображение из ImageCropToMask (pad_factor=1.1 для Pixal3D).| IMAGE| Да| —  
`camera_angle_x`| Горизонтальный FOV в градусах (отображается как `fov`). Подключите MoGeGeometryToFOV (axis=‘horizontal’, unit=‘degrees’) для FoV на каждое изображение (совпадает со значением по умолчанию в upstream). По умолчанию: 49.13.| FLOAT| Да| 1.0 – 170.0 (шаг: 0.01)  
  
## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`positive`| Выход положительного кондиционирования, содержащий карты признаков, полученные из изображения, и данные проекции для генерации Trellis2.| CONDITIONING  
`negative`| Выход отрицательного кондиционирования с обнулёнными тензорами признаков, используемый для classifier-free guidance.| CONDITIONING  
  
Примечание: Значение `camera_angle_x` внутри преобразуется из градусов в радианы, и на его основе вычисляется расстояние до камеры для построения матрицы проекционного преобразования. Если предоставленная vision-модель включает компонент NAF, узел также создаёт карты признаков высокого разрешения для этапов формы и текстуры.

> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/Pixal3DConditioning/ru.md)

* * *

**Source fingerprint (SHA-256):** `88e82b48fbe297c8e32ddd1b6659f196bda6f77fd53480bc021e85170d1923c7`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/Pixal3DConditioning.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/Pixal3DConditioning)

[Обнуление кондиционирования](https://docs.comfy.org/ru/built-in-nodes/ConditioningZeroOut)[Pixal3D многовидовое кондиционирование](https://docs.comfy.org/ru/built-in-nodes/Pixal3DMultiViewConditioning)
