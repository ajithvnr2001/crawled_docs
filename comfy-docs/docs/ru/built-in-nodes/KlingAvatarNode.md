---
url: https://docs.comfy.org/ru/built-in-nodes/KlingAvatarNode/
title: Kling Avatar 2.0 - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:30.944516+00:00
---

# Kling Avatar 2.0 - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/KlingAvatarNode/

Kling

# Kling Avatar 2.0 - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Узел Kling Avatar 2.0 создаёт широковещательные цифровые видеоролики с человеком на основе одного эталонного фото и аудиофайла.

Копировать страницуКопировать страницу

Узел Kling Avatar 2.0 создаёт широковещательные цифровые видеоролики с человеком на основе одного эталонного фото и аудиофайла. Он генерирует видео с говорящим аватаром, используя необязательный текстовый запрос для определения действий, эмоций и движений камеры аватара.

## Входные параметры

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`image`| Эталонное изображение аватара. Ширина и высота должны быть не менее 300 пикселей. Соотношение сторон должно быть от 1:2,5 до 2,5:1.| IMAGE| Да| -  
`sound_file`| Аудиовход. Длительность должна быть от 2 до 300 секунд.| AUDIO| Да| -  
`mode`| Используемый режим генерации.| COMBO| Да| `"std"`  
`"pro"`  
`prompt`| Необязательный запрос для определения действий, эмоций и движений камеры аватара. (по умолчанию: пустая строка)| STRING| Нет| -  
`seed`| Значение seed определяет, следует ли перезапускать узел; результаты недетерминированы независимо от seed. (по умолчанию: 0)| INT| Да| от 0 до 2147483647  
  
**Примечание:** Входные параметры `image` и `sound_file` имеют особые требования к проверке. Изображение должно быть размером не менее 300x300 пикселей с соотношением сторон от 1:2,5 до 2,5:1. Аудиофайл должен быть длительностью от 2 до 300 секунд.

## Выходные параметры

Имя выхода| Описание| Тип данных  
---|---|---  
`output`| Сгенерированное цифровое видео с человеком.| VIDEO  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/KlingAvatarNode/ru.md)

* * *

**Source fingerprint (SHA-256):** `85793d3820a89ef98bb54cb930486847d4fd64cce5470ba34574ec319f8ea8c6`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/KlingAvatarNode.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/KlingAvatarNode)

[HitPaw Video Enhance](https://docs.comfy.org/ru/built-in-nodes/HitPawVideoEnhance)[Kling 3.0: Видео по первому и последнему кадру](https://docs.comfy.org/ru/built-in-nodes/KlingFirstLastFrameNode)
