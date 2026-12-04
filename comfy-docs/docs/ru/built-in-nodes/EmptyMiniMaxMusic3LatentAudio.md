---
url: https://docs.comfy.org/ru/built-in-nodes/EmptyMiniMaxMusic3LatentAudio/
title: \u041f\u0443\u0441\u0442\u043e\u0439 latent-\u0430\u0443\u0434\u0438\u043e MiniMax Music3 - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:19.833961+00:00
---

# Пустой latent-аудио MiniMax Music3 - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/EmptyMiniMaxMusic3LatentAudio/

Minimax Music

# Пустой latent-аудио MiniMax Music3 - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Этот узел создаёт пустой (заполненный нулями) звуковой латент для модели MiniMax Music3.

Копировать страницуКопировать страницу

Этот узел создаёт пустой (заполненный нулями) звуковой латент для модели MiniMax Music3. Он преобразует запрошенную длительность в секундах в соответствующее количество звуковых кадров и создаёт пустой латентный тензор нужного размера, готовый к использованию в качестве отправной точки для генерации музыки.

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`seconds`| Длительность звукового латента в секундах (по умолчанию: 120.0). Значение преобразуется в звуковые кадры и ограничивается поддерживаемыми моделью пределами длительности.| FLOAT| Да| 0.04 до (MAX_AUDIO_FRAMES / AUDIO_FRAMES_PER_SECOND), шаг 0.04  
`batch_size`| Количество звуковых латентов для генерации в одном пакете (по умолчанию: 1).| INT| Да| 1 до 4096  
  
Примечание: Значение `seconds` округляется до ближайшего звукового кадра и ограничивается минимумом в 1 кадр и максимумом в `MAX_AUDIO_FRAMES` кадров, поэтому фактическая длина латента может немного отличаться от введённого точного значения.

## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`LATENT`| Звуковой латентный тензор, заполненный нулями, формы (batch_size, 128, latent_length). Включает метаданные, которые помечают образец как звуковые данные с коэффициентом временного уменьшения 512.| LATENT  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/EmptyMiniMaxMusic3LatentAudio/ru.md)

* * *

**Source fingerprint (SHA-256):** `77e6a69702a837c958c2954bba061c979152f034bc7774a5b6c97ea8d57bda4b`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/EmptyMiniMaxMusic3LatentAudio.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/EmptyMiniMaxMusic3LatentAudio)

[Пустой MiniMax H3 AV латент](https://docs.comfy.org/ru/built-in-nodes/EmptyMiniMaxH3LatentAV)[Пустой MochiLatentVideo](https://docs.comfy.org/ru/built-in-nodes/EmptyMochiLatentVideo)
