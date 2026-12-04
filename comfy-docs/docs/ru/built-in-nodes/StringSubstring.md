---
url: https://docs.comfy.org/ru/built-in-nodes/StringSubstring/
title: \u041f\u043e\u0434\u0441\u0442\u0440\u043e\u043a\u0430 - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:47:09.951328+00:00
---

# Подстрока - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/StringSubstring/

Text

# Подстрока - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Узел StringSubstring извлекает часть текста из более длинной строки.

Копировать страницуКопировать страницу

Узел StringSubstring извлекает часть текста из более длинной строки. Он принимает начальную и конечную позиции, чтобы определить участок, который вы хотите извлечь, а затем возвращает текст между этими двумя позициями.

## Входные параметры

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`строка`| Входная текстовая строка, из которой производится извлечение. Поддерживает многострочный текст.| STRING| Да| -  
`начало`| Индекс начальной позиции для подстроки. Первый символ имеет индекс 0.| INT| Да| -  
`конец`| Индекс конечной позиции для подстроки. Символ на этой позиции не включается в результат.| INT| Да| -  
  
## Выходные данные

Имя выхода| Описание| Тип данных  
---|---|---  
`output`| Извлечённая подстрока из входного текста, содержащая все символы от позиции `начало` до (не включая) позиции `конец`.| STRING  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/StringSubstring/ru.md)

* * *

**Source fingerprint (SHA-256):** `962d0b19af88b6c95b5c9d374081ecd55ee8cffbfb638de7ed38e6e378b220c5`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/StringSubstring.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/StringSubstring)

[Заменить](https://docs.comfy.org/ru/built-in-nodes/StringReplace)[Обрезать](https://docs.comfy.org/ru/built-in-nodes/StringTrim)
