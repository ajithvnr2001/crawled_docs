---
url: https://docs.comfy.org/ru/built-in-nodes/CaseConverter/
title: \u041a\u043e\u043d\u0432\u0435\u0440\u0442\u0435\u0440 \u0440\u0435\u0433\u0438\u0441\u0442\u0440\u0430 - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:12.310818+00:00
---

# Конвертер регистра - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/CaseConverter/

Text

# Конвертер регистра - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Узел Case Converter преобразует текстовые строки в различные форматы регистра букв.

Копировать страницуКопировать страницу

Узел Case Converter преобразует текстовые строки в различные форматы регистра букв. Он принимает входную строку и преобразует её в соответствии с выбранным режимом, возвращая выходную строку с применённым указанным форматированием регистра. Узел поддерживает четыре различных варианта преобразования регистра для изменения написания вашего текста.

## Входные параметры

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`строка`| Текстовая строка для преобразования в другой формат регистра| STRING| Да| -  
`режим`| Режим преобразования регистра (по умолчанию: `"UPPERCASE"`)| STRING| Да| `"UPPERCASE"`  
`"lowercase"`  
`"Capitalize"`  
`"Title Case"`  
  
## Выходные параметры

Имя выхода| Описание| Тип данных  
---|---|---  
`output`| Входная строка, преобразованная в указанный формат регистра| STRING  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/CaseConverter/ru.md)

* * *

**Source fingerprint (SHA-256):** `2493daccd5bdd86ce3fb24c6658057f5e50c2d6ed7616785f40806826f9a60dc`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/CaseConverter.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/CaseConverter)

[Создать JSON-промпт (Ideogram)](https://docs.comfy.org/ru/built-in-nodes/BuildJsonPromptIdeogram)[Преобразовать массив в строку](https://docs.comfy.org/ru/built-in-nodes/ConvertArrayToString)
