---
url: https://docs.comfy.org/ru/built-in-nodes/RunwayFirstLastFrameNode/
title: Runway: \u041f\u0435\u0440\u0432\u044b\u0439-\u041f\u043e\u0441\u043b\u0435\u0434\u043d\u0438\u0439 \u043a\u0430\u0434\u0440 \u0432 \u0432\u0438\u0434\u0435\u043e - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:57.635178+00:00
---

# Runway: Первый-Последний кадр в видео - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/RunwayFirstLastFrameNode/

Runway

# Runway: Первый-Последний кадр в видео - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Узел Runway First-Last-Frame to Video генерирует видео, используя начальный кадр, конечный кадр и текстовый запрос.

Копировать страницуКопировать страницу

Узел Runway First-Last-Frame to Video генерирует видео, используя начальный кадр, конечный кадр и текстовый запрос. Он создаёт плавный переход между двумя заданными ключевыми кадрами с помощью модели gen3a_turbo от Runway. Узел особенно полезен для сложных переходов, когда конечный кадр полностью отличается от начального.

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`промпт`| Текстовый запрос для генерации (по умолчанию: пустая строка)| STRING| Да| Н/Д  
`начальный_кадр`| Начальный кадр, используемый для видео| IMAGE| Да| Н/Д  
`конечный_кадр`| Конечный кадр, используемый для видео. Поддерживается только для gen3a_turbo.| IMAGE| Да| Н/Д  
`продолжительность`| Продолжительность создаваемого видео в секундах. Большая длительность (10 с) даёт генерации больше времени для плавного перехода между начальным и конечным кадрами (по умолчанию: “5”).| COMBO| Да| `"5"`  
`"10"`  
`соотношение`| Соотношение сторон для создаваемого видео (по умолчанию: “768:1280”)| COMBO| Да| `"768:1280"`  
`"1280:768"`  
`сид`| Случайное зерно (seed) для генерации. Установите 0 для случайного зерна (по умолчанию: 0).| INT| Да| 0–4294967295  
  
**Ограничения параметров:**

  * Параметр `prompt` должен содержать не менее 1 символа
  * И `start_frame`, и `end_frame` должны иметь максимальные размеры 7999×7999 пикселей
  * И `start_frame`, и `end_frame` должны иметь соотношение сторон от 0,5 до 2,0
  * Параметр `end_frame` поддерживается только при использовании модели gen3a_turbo

**Примечания:**

  * Стоимость генерации зависит от выбранной длительности: 0,0715 USD за секунду (0,3575 USD за 5 секунд, 0,715 USD за 10 секунд)
  * Этот узел помечен как устаревший



## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`output`| Сгенерированное видео, переход между начальным и конечным кадрами| VIDEO  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/RunwayFirstLastFrameNode/ru.md)

* * *

**Source fingerprint (SHA-256):** `1d8720aba833348583d2aa37e13a1ad43d9055b0201c9cb6ad9c95dada7e5056`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/RunwayFirstLastFrameNode.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/RunwayFirstLastFrameNode)

[Runway Aleph2 Видео в Видео](https://docs.comfy.org/ru/built-in-nodes/RunwayAleph2VideoToVideoNode)[Runway: Изображение в видео (Gen3a Turbo)](https://docs.comfy.org/ru/built-in-nodes/RunwayImageToVideoNodeGen3a)
