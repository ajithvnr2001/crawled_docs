---
url: https://docs.comfy.org/ru/built-in-nodes/YuE2EncodeAceMusicFlashAudioCodes/
title: YuE2 \u041a\u043e\u0434\u0438\u0440\u043e\u0432\u0430\u043d\u0438\u0435 \u0430\u0443\u0434\u0438\u043e\u043a\u043e\u0434\u043e\u0432 ACE Music Flash - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2027-01-02T14:19:23.108246+00:00
---

# YuE2 Кодирование аудиокодов ACE Music Flash - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/YuE2EncodeAceMusicFlashAudioCodes/

Yue2

# YuE2 Кодирование аудиокодов ACE Music Flash - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Узел YuE2 Encode ACE Music Flash Audio Codes кодирует аудиокоды, созданные узлом ACE Music Flash Generate Music, с помощью текстового энкодера YuE2.

Копировать страницуКопировать страницу

Узел YuE2 Encode ACE Music Flash Audio Codes кодирует аудиокоды, созданные узлом ACE Music Flash Generate Music, с помощью текстового энкодера YuE2. Он токенизирует стиль и текст песни вместе с этими аудиокодами и возвращает кондиционирование YuE2, а также длительность в секундах, которую можно подключить к Empty YuE2 Latent Audio.

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`clip`| CLIP из чекпоинта YuE2.| CLIP| Да| Н/Д  
`обусловливание`| Кондиционирование от ACE Music Flash Generate Music.| CONDITIONING| Да| Н/Д  
`стиль`| Текстовое описание музыкального стиля. Поддерживает многострочный ввод и динамические промпты.| STRING| Да| Многострочный текст  
`текст песни`| Текст песни для кодирования. Поддерживает многострочный ввод и динамические промпты.| STRING| Да| Многострочный текст  
  
**Примечание:** Вход `conditioning` должен содержать ровно одну последовательность аудиокодов от ACE Music Flash Generate Music, а CLIP должен быть из чекпоинта YuE2; иначе узел выдаёт ошибку.

## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`CONDITIONING`| Кондиционирование YuE2, сформированное на основе стиля, текста песни и входных аудиокодов.| CONDITIONING  
`секунды`| Длительность закодированной музыки в секундах. Подключите её к Empty YuE2 Latent Audio.| FLOAT  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/YuE2EncodeAceMusicFlashAudioCodes/ru.md)

* * *

**Source fingerprint (SHA-256):** `cc0eef8a124e1c62db156bdc9a1434763b034de77e1671e909615aa12d82d8a8`

Последнее изменение 1 января 2027 г.

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/YuE2EncodeAceMusicFlashAudioCodes.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/YuE2EncodeAceMusicFlashAudioCodes)

[SheetSage2: аудио в ABC](https://docs.comfy.org/ru/built-in-nodes/SheetSage2AudioToABC)[YuE2: создать ABC](https://docs.comfy.org/ru/built-in-nodes/YuE2GenerateABC)
