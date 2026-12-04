---
url: https://docs.comfy.org/ru/built-in-nodes/StringTrim/
title: \u041e\u0431\u0440\u0435\u0437\u0430\u0442\u044c - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:47:10.047530+00:00
---

# Обрезать - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/StringTrim/

Text

# Обрезать - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Узел StringTrim удаляет пробельные символы из начала, конца или с обеих сторон текстовой строки.

Копировать страницуКопировать страницу

Узел StringTrim удаляет пробельные символы из начала, конца или с обеих сторон текстовой строки. Вы можете выбрать обрезку с левой стороны, правой стороны или с обеих сторон строки. Это полезно для очистки текстовых входных данных путем удаления нежелательных пробелов, табуляций или символов новой строки.

## Входные параметры

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`строка`| Текстовая строка для обработки. Поддерживает многострочный ввод.| STRING| Да| -  
`режим`| Указывает, с какой стороны(сторон) строки выполнять обрезку. “Both” удаляет пробелы с обоих концов, “Left” удаляет только с начала, “Right” удаляет только с конца.| COMBO| Да| ”Both"  
"Left"  
"Right”  
  
## Выходные параметры

Имя выхода| Описание| Тип данных  
---|---|---  
`output`| Обрезанная текстовая строка с удаленными пробельными символами в соответствии с выбранным режимом.| STRING  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/StringTrim/ru.md)

* * *

**Source fingerprint (SHA-256):** `29b4da100373585af8a672ccfbd4c0b597705c1d8c176b2f88f3e878c1192460`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/StringTrim.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/StringTrim)

[Подстрока](https://docs.comfy.org/ru/built-in-nodes/StringSubstring)[Удалить пробелы](https://docs.comfy.org/ru/built-in-nodes/StripWhitespace)
