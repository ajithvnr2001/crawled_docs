---
url: https://docs.comfy.org/ru/built-in-nodes/EmptyAceStepLatentAudio/
title: EmptyAceStepLatentAudio - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:19.031798+00:00
---

# EmptyAceStepLatentAudio - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/EmptyAceStepLatentAudio/

Ace

# EmptyAceStepLatentAudio - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Узел Empty Ace Step 1.0 Latent Audio создаёт пустые латентные аудиосэмплы заданной длительности.

Копировать страницуКопировать страницу

Узел Empty Ace Step 1.0 Latent Audio создаёт пустые латентные аудиосэмплы заданной длительности. Он заполняет пакет беззвучных (полностью нулевых) аудиолатентов, длина которых рассчитывается из входного параметра `seconds` с использованием параметров обработки аудио. Обычно используется для инициализации аудиорабочих процессов, которым требуется латентное представление в качестве начальной точки.

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`секунды`| Длительность аудио в секундах (по умолчанию: 120.0, шаг: 0.1)| FLOAT| Да| 1.0 - 1000.0  
`размер_пакета`| Количество латентных изображений в пакете (по умолчанию: 1)| INT| Да| 1 - 4096  
  
## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`output`| Возвращает пустые латентные аудиосэмплы, заполненные нулями. Выход содержит тензор `samples` и поле `type`, установленное в “audio”.| LATENT  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/EmptyAceStepLatentAudio/ru.md)

* * *

**Source fingerprint (SHA-256):** `8268eb582a28c7acc495c52831cc6edd8f8fdd1b294857451ce94abc37ca0d14`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/EmptyAceStepLatentAudio.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/EmptyAceStepLatentAudio)

[EmptyAceStep1.5LatentAudio](https://docs.comfy.org/ru/built-in-nodes/EmptyAceStep1.5LatentAudio)[Применить операцию к латенту](https://docs.comfy.org/ru/built-in-nodes/LatentApplyOperation)
