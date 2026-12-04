---
url: https://docs.comfy.org/ru/built-in-nodes/ReplaceText/
title: \u0417\u0430\u043c\u0435\u043d\u0438\u0442\u044c \u0442\u0435\u043a\u0441\u0442 - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:55.567013+00:00
---

# Заменить текст - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/ReplaceText/

Text

# Заменить текст - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Узел “Replace Text” выполняет простую замену текста.

Копировать страницуКопировать страницу

Узел “Replace Text” выполняет простую замену текста. Он ищет указанный фрагмент текста во входных данных и заменяет каждое его вхождение новым текстом. Операция применяется ко всем текстовым входам, переданным узлу.

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`text`| Текст для обработки.| STRING| Да| -  
`find`| Текст для поиска (по умолчанию: пустая строка).| STRING| Да| -  
`replace`| Текст для замены (по умолчанию: пустая строка).| STRING| Да| -  
  
## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`texts`| Обработанный текст, в котором все вхождения текста `find` заменены на текст `replace`.| STRING  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/ReplaceText/ru.md)

* * *

**Source fingerprint (SHA-256):** `e9d4681e638c5ca2732ec254282243e9e9cdd01cc985af8bbfa41dea208cb7dd`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/ReplaceText.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/ReplaceText)

[Замена по регулярному выражению](https://docs.comfy.org/ru/built-in-nodes/RegexReplace)[Сохранить текст](https://docs.comfy.org/ru/built-in-nodes/SaveText)
