---
url: https://docs.comfy.org/ru/built-in-nodes/EmptyAceMusicFlashLatentAudio/
title: \u041f\u0443\u0441\u0442\u043e\u0435 latent-\u0430\u0443\u0434\u0438\u043e ACE Music Flash - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-21T16:43:38.571745+00:00
---

# Пустое latent-аудио ACE Music Flash - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/EmptyAceMusicFlashLatentAudio/

Latent

# Пустое latent-аудио ACE Music Flash - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Создает пустой аудиолатент для модели ACE Music v1 Flash, размер которого соответствует запрошенному количеству секунд.

Копировать страницуКопировать страницу

Создает пустой аудиолатент для модели ACE Music v1 Flash, размер которого соответствует запрошенному количеству секунд. Подключите латент туда, где ожидается латент, а выход `seconds` узла ACE Music Flash Generate Music — к входу `seconds` этого узла, чтобы латент по-прежнему соответствовал песне, если она заканчивается раньше максимальной длительности.

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`seconds`| Длина аудиолатента в секундах (по умолчанию: 30).| FLOAT| Да| от 0.04 до 600 (шаг 0.04)  
`batch_size`| Количество латентных сэмплов в пакете (по умолчанию: 1).| INT| Да| от 1 до 4096  
  
## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`LATENT`| Пустой аудиолатент с 128 каналами и одним кадром на каждую 1/25 секунды аудио.| LATENT  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/EmptyAceMusicFlashLatentAudio/ru.md)

* * *

**Source fingerprint (SHA-256):** `4a22e55b49ddae5fd02170fb7a32fa9affa95b0a47f1dbe6a99b38bdd71bbb8d`

Последнее изменение 21 декабря 2026 г.

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/EmptyAceMusicFlashLatentAudio.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/EmptyAceMusicFlashLatentAudio)

[Latent-апскейл MiniMax H3 с моделью](https://docs.comfy.org/ru/built-in-nodes/MiniMaxH3LatentUpscaleWithModel)[Аудиоэнкодер - Загрузчик](https://docs.comfy.org/ru/built-in-nodes/AudioEncoderLoader)
