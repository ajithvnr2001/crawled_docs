---
url: https://docs.comfy.org/ru/built-in-nodes/LumaRay32KeyframesToVideoNode/
title: Luma Ray 3.2: \u041a\u043b\u044e\u0447\u0435\u0432\u044b\u0435 \u043a\u0430\u0434\u0440\u044b \u0432 \u0432\u0438\u0434\u0435\u043e - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:38.746081+00:00
---

# Luma Ray 3.2: Ключевые кадры в видео - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/LumaRay32KeyframesToVideoNode/

Luma

# Luma Ray 3.2: Ключевые кадры в видео - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Этот узел генерирует видео, которое выполняет интерполяцию по последовательности опорных изображений

Копировать страницуКопировать страницу

Этот узел генерирует видео, которое выполняет интерполяцию по последовательности опорных изображений, каждое из которых привязано к определённой позиции на временной шкале, с использованием Luma Ray 3.2. Постройте последовательность ключевых кадров с помощью узлов Luma Ray 3.2 Keyframe, соединив как минимум 2 ключевых кадра для задания анимации.

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`prompt`| Текстовый промпт для генерации видео (по умолчанию: пустая строка).| STRING| Да| от 1 до 6000 символов  
`resolution`| Разрешение выходного видео (по умолчанию: “720p”).| STRING| Да| `"360p"`  
`"540p"`  
`"720p"`  
`"1080p"`  
`duration`| Длительность генерируемого видео (по умолчанию: “5s”).| STRING| Да| `"5s"`  
`"10s"`  
`seed`| Сид для генерации случайных чисел для управления воспроизводимостью.| INT| Да| от 0 до 4294967295  
`keyframes`| Последовательность ключевых кадров из узлов Luma Ray 3.2 Keyframe (не менее 2).| LUMA_RAY32_KEYFRAME| Да| от 2 до 64 ключевых кадров  
  
**Примечание:** Последовательность ключевых кадров должна содержать не менее 2 и не более 64 ключевых кадров. Каждый ключевой кадр должен иметь отдельную позицию на временной шкале. Позиции ключевых кадров преобразуются в индексы кадров выходного видео на основе выбранной длительности (120 кадров для 5s, 240 кадров для 10s). Позиции ключевых кадров в режиме секунд не должны превышать общую длительность видео.

## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`video`| Сгенерированный видеовыход.| VIDEO  
`generation_id`| Уникальный идентификатор запроса генерации.| STRING  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/LumaRay32KeyframesToVideoNode/ru.md)

* * *

**Source fingerprint (SHA-256):** `28099e5990942860a20e23cfd5c71a36b23a6264b44097ca617f8bdd06e7857a`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/LumaRay32KeyframesToVideoNode.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/LumaRay32KeyframesToVideoNode)

[Luma Ray 3.2 Ключевой кадр](https://docs.comfy.org/ru/built-in-nodes/LumaRay32KeyframeNode)[Luma Ray 3.2: Текст в видео](https://docs.comfy.org/ru/built-in-nodes/LumaRay32TextToVideoNode)
