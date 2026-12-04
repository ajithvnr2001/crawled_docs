---
url: https://docs.comfy.org/ru/built-in-nodes/TripoSplatSamplingPreview/
title: TripoSplat \u041f\u0440\u0435\u0434\u043f\u0440\u043e\u0441\u043c\u043e\u0442\u0440 \u0421\u044d\u043c\u043f\u043b\u0438\u0440\u043e\u0432\u0430\u043d\u0438\u044f - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:47:15.964442+00:00
---

# TripoSplat Предпросмотр Сэмплирования - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/TripoSplatSamplingPreview/

Triposplat

# TripoSplat Предпросмотр Сэмплирования - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Узел модифицирует модель TripoSplat таким образом

Копировать страницуКопировать страницу

Узел модифицирует модель TripoSplat таким образом, чтобы при использовании со стандартным узлом KSampler на каждом шаге сэмплирования отображался живой предпросмотр декодированного гауссова сплэта. Это достигается за счёт обёртки callback-функции сэмплера: вывод модели декодируется в изображение предпросмотра после каждого шага.

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`model`| Модель TripoSplat для модификации с живым предпросмотром| MODEL| Да|   
`vae`| Декодер VAE TripoSplat| VAE| Да|   
`octree_level`| Глубина октодерева для декодирования предпросмотра (меньше = дешевле/грубее). По умолчанию: 5| INT| Нет| 2 до 8  
`num_gaussians`| Количество гауссианов для предпросмотра (округляется до кратного 32). По умолчанию: 16384| INT| Нет| 1024 до 262144 (step: 32)  
`yaw`| Угол рыскания камеры предпросмотра в градусах. По умолчанию: 90.0| FLOAT| Нет| -360.0 до 360.0 (step: 1.0)  
`pitch`| Угол тангажа камеры предпросмотра в градусах. По умолчанию: 15.0| FLOAT| Нет| -89.0 до 89.0 (step: 1.0)  
`point_size`| Максимальный радиус сплэта в пикселях. Каждый гауссиан масштабируется от его размера и ограничивается здесь; меньше = тоньше/точечнее, больше = крупнее. По умолчанию: 3| INT| Нет| 1 до 16  
  
## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`MODEL`| Модифицированная модель TripoSplat с добавленной функциональностью живого предпросмотра| MODEL  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/TripoSplatSamplingPreview/ru.md)

* * *

**Source fingerprint (SHA-256):** `78678b65df325da964cfd3e8cd0dc07fa25b92d26bb2057117db413a205e9535`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/TripoSplatSamplingPreview.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/TripoSplatSamplingPreview)

[Декодирование текстуры Trellis2 VAE](https://docs.comfy.org/ru/built-in-nodes/VaeDecodeTextureTrellis)[TripoSplat Декодирование](https://docs.comfy.org/ru/built-in-nodes/VAEDecodeTripoSplat)
