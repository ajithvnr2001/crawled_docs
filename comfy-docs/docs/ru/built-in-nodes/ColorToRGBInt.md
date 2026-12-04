---
url: https://docs.comfy.org/ru/built-in-nodes/ColorToRGBInt/
title: \u041f\u0440\u0435\u043e\u0431\u0440\u0430\u0437\u043e\u0432\u0430\u043d\u0438\u0435 \u0446\u0432\u0435\u0442\u0430 \u0432 RGB Int - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:12.800651+00:00
---

# Преобразование цвета в RGB Int - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/ColorToRGBInt/

Utilities

# Преобразование цвета в RGB Int - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Узел ColorToRGBInt преобразует цвет, заданный в шестнадцатеричном формате (например, FF5733), в одно целочисленное значение RGB.

Копировать страницуКопировать страницу

Узел **ColorToRGBInt** преобразует цвет, заданный в шестнадцатеричном формате (например, `#FF5733`), в одно целочисленное значение RGB. Он извлекает красную, зеленую и синюю компоненты из строки цвета, объединяет их в одно целое число, а также возвращает исходное шестнадцатеричное представление и значение альфа-канала (непрозрачности).

## Входы

Parameter| Description| Data Type| Required| Range  
---|---|---|---|---  
`цвет`| Значение цвета в шестнадцатеричном формате `#RRGGBB` или `#RRGGBBAA`. Должно содержать 7 или 9 символов и начинаться с `#`.| COLOR| Да| `#RRGGBB`  
`#RRGGBBAA`  
  
**Примечание:** Входная строка `color` должна соответствовать формату `#RRGGBB` или `#RRGGBBAA`. Если её длина не равна 7 или 9 символам, она не начинается с `#` или содержит недопустимые шестнадцатеричные символы, узел вызывает ошибку.

## Выходы

Output Name| Description| Data Type  
---|---|---  
`rgb_int`| Вычисленное целочисленное значение RGB, полученное по формуле: `(Red * 65536) + (Green * 256) + Blue`.| INT  
`hex`| Шестнадцатеричная строка цвета в формате `#RRGGBB`. Если во входных данных был альфа-канал, он удаляется из этого вывода.| COLOR  
`alpha`| Значение альфа-канала (непрозрачности) от 0.0 до 1.0. Равно 1.0, когда входное значение имеет формат `#RRGGBB`, или значению альфа-канала, делённому на 255, когда входное значение имеет формат `#RRGGBBAA`.| FLOAT  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/ColorToRGBInt/ru.md)

* * *

**Source fingerprint (SHA-256):** `4e64616d168beee73bca4364d47e2a089418b5046a76bfcfa061dfab9a5e49ed`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/ColorToRGBInt.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/ColorToRGBInt)

[Строка (многострочная)](https://docs.comfy.org/ru/built-in-nodes/PrimitiveStringMultiline)[Математическое выражение](https://docs.comfy.org/ru/built-in-nodes/ComfyMathExpression)
