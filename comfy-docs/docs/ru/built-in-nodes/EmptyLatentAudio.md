---
url: https://docs.comfy.org/ru/built-in-nodes/EmptyLatentAudio/
title: \u041f\u0443\u0441\u0442\u043e\u0439 LatentAudio - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:19.629292+00:00
---

# Пустой LatentAudio - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/EmptyLatentAudio/

Latent

# Пустой LatentAudio - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Empty Latent Audio создает пустой тензор скрытого представления для обработки аудио.

Копировать страницуКопировать страницу

Empty Latent Audio создает пустой тензор скрытого представления для обработки аудио. Он генерирует пустое аудио-латентное представление с заданной длительностью и размером пакета, которое можно использовать в качестве отправной точки для рабочих процессов генерации или обработки аудио. Узел автоматически вычисляет соответствующие размерности латентного представления на основе длительности аудио и частоты дискретизации.

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`секунды`| Длительность аудио в секундах (по умолчанию: 47.6)| FLOAT| Да| 1.0 - 1000.0  
`размер_пакета`| Количество латентных изображений в пакете (по умолчанию: 1)| INT| Да| 1 - 4096  
  
## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`LATENT`| Возвращает пустой латентный тензор для обработки аудио с указанной длительностью и размером пакета. Тензор имеет форму [batch_size, 64, length], где length вычисляется из длительности аудио и частоты дискретизации. Выходные данные также содержат метаданные, указывающие, что тип — “audio”, и коэффициент временного понижения дискретизации 2048.| LATENT  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/EmptyLatentAudio/ru.md)

* * *

**Source fingerprint (SHA-256):** `6ca63d26febe2d87ff751a57044eb81b553b19756f4b3f9478ecb5a733ec0041`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/EmptyLatentAudio.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/EmptyLatentAudio)

[Пустое латентное аудио YuE2](https://docs.comfy.org/ru/built-in-nodes/EmptyYuE2LatentAudio)[Пустое латентное изображение](https://docs.comfy.org/ru/built-in-nodes/EmptyLatentImage)
