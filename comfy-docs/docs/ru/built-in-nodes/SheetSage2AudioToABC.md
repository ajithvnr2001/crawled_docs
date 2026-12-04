---
url: https://docs.comfy.org/ru/built-in-nodes/SheetSage2AudioToABC/
title: SheetSage2: \u0430\u0443\u0434\u0438\u043e \u0432 ABC - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:47:06.534786+00:00
---

# SheetSage2: аудио в ABC - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/SheetSage2AudioToABC/

Yue2

# SheetSage2: аудио в ABC - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Этот узел транскрибирует вокальные и инструментальные мелодии из музыки в ABC-нотацию — текстовый формат для записи музыкальных партитур.

Копировать страницуКопировать страницу

Этот узел транскрибирует вокальные и инструментальные мелодии из музыки в ABC-нотацию — текстовый формат для записи музыкальных партитур. Он анализирует подключённое аудио и возвращает полученную нотацию в виде текста, которую затем можно подать в узел YuE2 Generate Music, используя соответствующий режим.

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`audio_encoder`| Модель аудиоэнкодера, используемая для анализа аудио и создания ABC-нотации.| AUDIO_ENCODER| Да| -  
`audio`| Музыкальное аудио для транскрибирования в ABC-нотацию.| AUDIO| Да| -  
`mode`| Управляет тем, что транскрибируется. “full” создаёт мелодию и аккорды; “melody” создаёт только мелодию, рекомендуется для каверов.| COMBO| Да| `"melody"`  
`"full"`  
  
## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`abc`| Транскрибированная музыка в ABC-нотации, возвращаемая в виде списка строк. Подключите её к узлу YuE2 Generate Music и используйте соответствующий режим.| STRING  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/SheetSage2AudioToABC/ru.md)

* * *

**Source fingerprint (SHA-256):** `612d18dedd09b64210087c340b8f304ace8cd7b30b1a6e8e8ba7c749b355a497`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/SheetSage2AudioToABC.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/SheetSage2AudioToABC)

[WanИзображениеВВидео](https://docs.comfy.org/ru/built-in-nodes/WanImageToVideo)[YuE2: создать ABC](https://docs.comfy.org/ru/built-in-nodes/YuE2GenerateABC)
