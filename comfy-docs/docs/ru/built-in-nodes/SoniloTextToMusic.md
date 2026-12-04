---
url: https://docs.comfy.org/ru/built-in-nodes/SoniloTextToMusic/
title: Sonilo: \u0422\u0435\u043a\u0441\u0442 \u0432 \u043c\u0443\u0437\u044b\u043a\u0443 - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:47:07.537470+00:00
---

# Sonilo: Текст в музыку - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/SoniloTextToMusic/

Sonilo

# Sonilo: Текст в музыку - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Узел Sonilo Text to Music генерирует музыку из текстового описания с помощью ИИ-модели Sonilo.

Копировать страницуКопировать страницу

Узел Sonilo Text to Music генерирует музыку из текстового описания с помощью ИИ-модели Sonilo. Вы предоставляете промпт, описывающий желаемую музыку, и узел отправляет запрос в сервис Sonilo для создания аудиофайла. Можно задать целевую длительность сгенерированного клипа.

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`prompt`| Текстовый промпт, описывающий музыку для генерации. После удаления пробелов в начале и конце должен содержать от 1 до 1000 символов.| STRING| Да| от 1 до 1000 символов  
`duration`| Целевая длительность в секундах. Максимум: 6 минут. По умолчанию: 30.| INT| Нет| от 1 до 360  
`seed`| Сид для воспроизводимости. В настоящее время игнорируется сервисом Sonilo, но сохранён для согласованности графа. По умолчанию: 0.| INT| Нет| от 0 до 18446744073709551615  
  
**Примечания:**

  * Вход `seed` предусмотрен для согласованности рабочего процесса, но в настоящее время не влияет на выход сервиса Sonilo.
  * Вход `prompt` обязателен и должен быть непустым; узел проверяет, что он содержит не менее 1 символа (после удаления пробелов в начале и конце) и не более 1000 символов.
  * Оплата взимается по тарифу $0.0025 за секунду запрошенной `duration`.



## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`audio`| Сгенерированная музыка в виде аудиофайла.| AUDIO  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/SoniloTextToMusic/ru.md)

* * *

**Source fingerprint (SHA-256):** `9dd1503428b0f23e0fb316ca97e3b64ddf11bcb4a82fc34fd248f481a60c1afe`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/SoniloTextToMusic.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/SoniloTextToMusic)

[HeyGen Text to Speech](https://docs.comfy.org/ru/built-in-nodes/HeyGenTextToSpeechNode)[Sonilo: Видео в музыку](https://docs.comfy.org/ru/built-in-nodes/SoniloVideoToMusic)
