---
url: https://docs.comfy.org/ru/built-in-nodes/ConvertDictionaryToString/
title: \u041f\u0440\u0435\u043e\u0431\u0440\u0430\u0437\u043e\u0432\u0430\u0442\u044c \u0441\u043b\u043e\u0432\u0430\u0440\u044c \u0432 \u0441\u0442\u0440\u043e\u043a\u0443 - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:15.745505+00:00
---

# Преобразовать словарь в строку - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/ConvertDictionaryToString/

Text

# Преобразовать словарь в строку - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Этот узел преобразует словарь (набор пар “ключ-значение”) в текстовую строку, обычно в формате JSON.

Копировать страницуКопировать страницу

Этот узел преобразует словарь (набор пар “ключ-значение”) в текстовую строку, обычно в формате JSON. Вы можете управлять уровнем отступа, чтобы сделать вывод более читаемым или компактным.

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`словарь`| Словарь для преобразования в строку| DICT| Да| -  
`отступ`| Количество пробелов на уровень отступа. Значение 0 создает компактную однострочную строку (по умолчанию: 2)| INT| Нет| от 0 до 8  
  
## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`STRING`| Словарь, преобразованный в строку в формате JSON| STRING  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/ConvertDictionaryToString/ru.md)

* * *

**Source fingerprint (SHA-256):** `ae4e9889d5347acfc69166bac66f2ba63f5cd37dafab25a9e0aff6bfe7381219`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/ConvertDictionaryToString.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/ConvertDictionaryToString)

[Преобразовать массив в строку](https://docs.comfy.org/ru/built-in-nodes/ConvertArrayToString)[Извлечь строку из JSON](https://docs.comfy.org/ru/built-in-nodes/JsonExtractString)
