---
url: https://docs.comfy.org/ru/built-in-nodes/MinimaxHailuo03MaxLipSyncNode/
title: MiniMax H3 Max: \u0441\u0438\u043d\u0445\u0440\u043e\u043d\u0438\u0437\u0430\u0446\u0438\u044f \u0433\u0443\u0431 - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:42.728134+00:00
---

# MiniMax H3 Max: синхронизация губ - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/MinimaxHailuo03MaxLipSyncNode/

Video

# MiniMax H3 Max: синхронизация губ - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Этот узел анимирует неподвижное изображение так, чтобы движения рта соответствовали переданной аудиодорожке.

Копировать страницуКопировать страницу

Этот узел анимирует неподвижное изображение так, чтобы движения рта соответствовали переданной аудиодорожке. Изображение и аудио загружаются, задание синхронизации губ Hailuo 03 Max опрашивается, и возвращается видео с говорящим человеком в выбранном вами разрешении. Длительность выходного видео равна длительности аудио.

## Входы

### Общие входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`модель`| Модель для генерации видео.| DYNAMIC_COMBO| Да| ”MiniMax H3 Max”  
  
### Входы MiniMax H3 Max

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`image`| Изображение для анимации, не менее 256x256 пикселей. Соотношение сторон должно быть от 0.4 до 2.5.| IMAGE| Да| Одно изображение  
`audio`| Аудио для синхронизации губ, длительностью от 5 до 899 секунд.| AUDIO| Да| от 5 до 899 секунд  
`resolution`| Выходное разрешение (по умолчанию: “768P”). Используется ближайшее поддерживаемое соотношение сторон к изображению.| COMBO| Да| ”480P"  
"768P"  
"1080P"  
"2K”  
`transcription`| Транскрибировать аудио, чтобы направлять синхронизацию губ (по умолчанию: false).| BOOLEAN| Нет| true  
false  
`seed`| Случайное зерно. Один и тот же запрос с одним и тем же зерном даёт похожие, но не гарантированно идентичные результаты (по умолчанию: 42).| INT| Да| от 0 до 2147483647  
  
## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`video`| Видео с говорящим человеком, длительностью как входное аудио.| VIDEO  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/MinimaxHailuo03MaxLipSyncNode/ru.md)

* * *

**Source fingerprint (SHA-256):** `0af4166f9f3237cacc3506d6c6544c0374a330cf998f8bd2ef1f4f7162e2f9ab`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/MinimaxHailuo03MaxLipSyncNode.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/MinimaxHailuo03MaxLipSyncNode)

[MiniMax H3 Max: вставка видео](https://docs.comfy.org/ru/built-in-nodes/MinimaxHailuo03MaxInsertVideoNode)[MiniMax H3 Max Recast](https://docs.comfy.org/ru/built-in-nodes/MinimaxHailuo03MaxRecastNode)
