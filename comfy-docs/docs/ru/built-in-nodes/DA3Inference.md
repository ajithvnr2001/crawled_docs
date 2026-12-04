---
url: https://docs.comfy.org/ru/built-in-nodes/DA3Inference/
title: \u0417\u0430\u043f\u0443\u0441\u0442\u0438\u0442\u044c Depth Anything 3 - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:17.532451+00:00
---

# Запустить Depth Anything 3 - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/DA3Inference/

Geometry Estimation

# Запустить Depth Anything 3 - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Этот узел запускает модель Depth Anything 3 на изображении для оценки глубины и геометрической информации.

Копировать страницуКопировать страницу

Этот узел запускает модель Depth Anything 3 на изображении для оценки глубины и геометрической информации. В многовидовом режиме несколько изображений обрабатываются совместно как отдельные виды одной сцены для создания геометрически согласованных карт глубины и положений камеры.

## Входные данные

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`da3_model`| Модель Depth Anything 3 для выполнения инференса| DA3_MODEL| Да| -  
`image`| Входное изображение или изображения для обработки| IMAGE| Да| -  
`resolution`| Разрешение, с которым работает модель (по самой длинной стороне, кратно 14). Меньшие значения работают быстрее и используют меньше видеопамяти. Большие значения дают больше деталей. Результат повышается до исходного размера (по умолчанию: 504)| INT| Да| от 140 до 2520 (шаг: 14)  
`resize_method`| upper_bound_resize: масштабирование так, чтобы самая длинная сторона равнялась разрешению (ограничивает память, по умолчанию). lower_bound_resize: масштабирование так, чтобы самая короткая сторона равнялась разрешению (сохраняет больше деталей на высоких/широких изображениях, использует больше памяти)| COMBO| Да| `"upper_bound_resize"`  
`"lower_bound_resize"`  
`mode`| mono: обработка одного изображения (работает с любой версией модели). multiview: все изображения обрабатываются совместно для геометрической согласованности и оценки положения камеры (только для моделей Small и Base)| COMBO| Да| `"mono"`  
`"multiview"`  
`ref_view_strategy`| Какой вид выступает в качестве геометрического якоря в многовидовом режиме. saddle_balanced: вид, наиболее усреднённый относительно всех остальных (лучший общий выбор). saddle_sim_range: вид, наиболее визуально отличающийся от остальных. first / middle: фиксированные позиционные выборы| COMBO| Нет (условно)| `"saddle_balanced"`  
`"saddle_sim_range"`  
`"first"`  
`"middle"`  
`pose_method`| Как оценивается поле обзора камеры (только для моделей Small и Base). cam_dec: определяется по признакам изображения. ray_pose: выводится геометрически из 3D-лучевого вывода модели. Влияет на корректность перспективы 3D-результата| COMBO| Нет (условно)| `"cam_dec"`  
`"ray_pose"`  
  
**Примечания по ограничениям параметров:**

  * Параметры `ref_view_strategy` и `pose_method` доступны только когда `mode` установлен в `"multiview"`.
  * Многовидовой режим требует версии модели Small или Base. Модели с другими типами головок (например, Metric или Mono) не поддерживают межвидовое внимание или оценку позы камеры.
  * Когда `pose_method` установлен в `"cam_dec"`, модель должна иметь декодер камеры. Если установлен в `"ray_pose"`, модель должна иметь головку DualDPT.
  * Если выбранный `pose_method` несовместим с загруженной моделью, будет вызвана ошибка.



## Выходные данные

Имя выхода| Описание| Тип данных  
---|---|---  
`da3_geometry`| Словарь ненормализованных тензоров. Всегда содержит ключи: depth, image, mode. Дополнительные ключи включают: sky (для моделей Mono/Metric), confidence (для моделей Small/Base), extrinsics и intrinsics (для многовидового режима)| DA3_GEOMETRY  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/DA3Inference/ru.md)

* * *

**Source fingerprint (SHA-256):** `e91dd47e6a01719cdd6b6ce8a9bcc45933cac72c5e147ac42906d2f83ab7c250`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/DA3Inference.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/DA3Inference)

[Преобразовать DA3 Geometry в Mesh](https://docs.comfy.org/ru/built-in-nodes/DA3GeometryToMesh)[Визуализировать Depth Anything 3](https://docs.comfy.org/ru/built-in-nodes/DA3Render)
