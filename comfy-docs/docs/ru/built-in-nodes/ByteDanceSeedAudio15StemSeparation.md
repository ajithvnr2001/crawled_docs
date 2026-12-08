---
url: https://docs.comfy.org/ru/built-in-nodes/ByteDanceSeedAudio15StemSeparation/
title: \u0420\u0430\u0437\u0434\u0435\u043b\u0435\u043d\u0438\u0435 \u043d\u0430 \u0441\u0442\u0435\u043c\u044b ByteDance Seed Audio 1.5 - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-08T19:24:06.473318+00:00
---

# Разделение на стемы ByteDance Seed Audio 1.5 - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/ByteDanceSeedAudio15StemSeparation/

Audio

# Разделение на стемы ByteDance Seed Audio 1.5 - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Разделите аудио на вокальную дорожку, дорожку звуковых эффектов и музыкальную дорожку с помощью ByteDance Seed Audio 1.5.

Копировать страницуКопировать страницу

Разделите аудио на вокальную дорожку, дорожку звуковых эффектов и музыкальную дорожку с помощью ByteDance Seed Audio 1.5. Лучше всего это работает с диалогами, фильмами и видео; песни часто отклоняются контент-фильтром ByteDance.

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`audio`| Аудио для разделения, от 2 секунд до 6 минут. Используется только первый канал многоканального входа.| AUDIO| Да| от 2 секунд до 6 минут  
`seed`| Seed управляет тем, должен ли узел выполняться повторно; результаты недетерминированы независимо от seed. (по умолчанию: 42)| INT| Да| от 0 до 2147483647  
  
**Ограничения:**

  * Длительность аудио должна быть от 2 секунд до 6 минут.
  * Многоканальное аудио перед загрузкой сводится к первому каналу; остальные каналы игнорируются.
  * Узел останавливается с ошибкой, когда сервис возвращает менее трёх дорожек; это происходит, когда контент-фильтр отклоняет входные данные, например для многих песен.



## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`vocals`| Изолированная вокальная дорожка (речь или пение).| AUDIO  
`effects`| Изолированная дорожка звуковых эффектов.| AUDIO  
`music`| Изолированная дорожка фоновой музыки.| AUDIO  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/ByteDanceSeedAudio15StemSeparation/ru.md)

* * *

**Source fingerprint (SHA-256):** `c07d4f3e6331bc6ae3ed6eaf1f34c9dba83031bda979ddf3b9f9cef40372fb26`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/ByteDanceSeedAudio15StemSeparation.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/ByteDanceSeedAudio15StemSeparation)

[ByteDance Seed Audio 1.5](https://docs.comfy.org/ru/built-in-nodes/ByteDanceSeedAudio15)[Видео в аудио ByteDance Seed Audio 1.5](https://docs.comfy.org/ru/built-in-nodes/ByteDanceSeedAudio15VideoToAudio)
