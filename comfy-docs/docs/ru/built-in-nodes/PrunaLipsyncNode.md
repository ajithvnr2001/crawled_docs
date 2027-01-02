---
url: https://docs.comfy.org/ru/built-in-nodes/PrunaLipsyncNode/
title: PrunaLipsyncNode - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2027-01-02T14:19:21.685527+00:00
---

# PrunaLipsyncNode - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/PrunaLipsyncNode/

Pruna

# PrunaLipsyncNode - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Синхронизируйте губы человека на видео с новой речью с помощью Pruna P-Video-2 Pro Lipsync.

Копировать страницуКопировать страницу

Синхронизируйте губы человека на видео с новой речью с помощью Pruna P-Video-2 Pro Lipsync. Речь становится звуковой дорожкой, а выходное видео рендерится с частотой 24 кадра/с.

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`video`| Видео с видимым лицом длительностью не менее 1 секунды и размером до 200 МБ в формате H.264 MP4. При наличии нескольких лиц синхронизируется только одно. Выходное видео — не более 1080p.| VIDEO| Да| Не менее 1 секунды; до 200 МБ в формате H.264 MP4  
`audio`| Новая речь длительностью не менее 1 секунды. Длительность выходного видео равна длительности более короткого из видео и аудио; как минимум одно из них должно быть не длиннее 60 секунд.| AUDIO| Да| Не менее 1 секунды  
`seed`| Сид для генерации (по умолчанию: 42). Одинаковый сид повторяет результат.| INT| Да| от 0 до 2147483647  
Шаг: 1  
  
**Примечания:**

  * Видео должно содержать видимое лицо и длиться не менее 1 секунды; аудио должно длиться не менее 1 секунды.
  * Длительность выходного видео равна длительности более короткого из видео и аудио, поэтому хотя бы одно из них должно быть не длиннее 60 секунд, иначе узел выдаст ошибку.
  * Видео может быть размером не более 200 МБ в формате H.264 MP4, а выходное видео — не более 1080p.



## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`video`| Видео с синхронизированными губами под новую речь.| VIDEO  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/PrunaLipsyncNode/ru.md)

* * *

**Source fingerprint (SHA-256):** `1869a471b1e7bff76e47850f73831b6e14c1f08c4ddcac5665d834d381040734`

Последнее изменение 1 января 2027 г.

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/PrunaLipsyncNode.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/PrunaLipsyncNode)

[Pruna P-Video-2: изображение в видео](https://docs.comfy.org/ru/built-in-nodes/PrunaImageToVideoNode)[PrunaReplaceNode](https://docs.comfy.org/ru/built-in-nodes/PrunaReplaceNode)
