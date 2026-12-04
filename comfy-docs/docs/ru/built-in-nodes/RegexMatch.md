---
url: https://docs.comfy.org/ru/built-in-nodes/RegexMatch/
title: \u0421\u043e\u0432\u043f\u0430\u0434\u0435\u043d\u0438\u0435 \u043f\u043e \u0440\u0435\u0433\u0443\u043b\u044f\u0440\u043d\u043e\u043c\u0443 \u0432\u044b\u0440\u0430\u0436\u0435\u043d\u0438\u044e - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:54.566013+00:00
---

# Совпадение по регулярному выражению - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/RegexMatch/

Text

# Совпадение по регулярному выражению - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Узел RegexMatch проверяет, содержит ли текстовая строка совпадение с заданным регулярным выражением.

Копировать страницуКопировать страницу

Узел RegexMatch проверяет, содержит ли текстовая строка совпадение с заданным регулярным выражением. Он ищет во входной строке и возвращает простой результат «да/нет», указывающий, был ли найден шаблон в тексте. Вы можете настроить поиск, включив такие опции, как игнорирование регистра или многострочный режим.

## Входные параметры

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`строка`| Текстовая строка для поиска совпадений| STRING| Да| -  
`регулярное_выражение`| Шаблон регулярного выражения для сопоставления со строкой| STRING| Да| -  
`без_учета_регистра`| Игнорировать ли регистр при сопоставлении (по умолчанию: True)| BOOLEAN| Нет| -  
`многострочный`| Включать ли многострочный режим для сопоставления регулярных выражений (по умолчанию: False)| BOOLEAN| Нет| -  
`dotall`| Включать ли режим dotall для сопоставления регулярных выражений (по умолчанию: False)| BOOLEAN| Нет| -  
  
## Выходные параметры

Имя выходного параметра| Описание| Тип данных  
---|---|---  
`matches`| Возвращает True, если шаблон регулярного выражения совпадает с любой частью входной строки, иначе False| BOOLEAN  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/RegexMatch/ru.md)

* * *

**Source fingerprint (SHA-256):** `b0ee05277edd8600d880051aa33a940c01abc170553515ab02960f25b1aec2be`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/RegexMatch.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/RegexMatch)

[Извлечение по регулярному выражению](https://docs.comfy.org/ru/built-in-nodes/RegexExtract)[Замена по регулярному выражению](https://docs.comfy.org/ru/built-in-nodes/RegexReplace)
