---
url: https://docs.comfy.org/ru/built-in-nodes/ConvertArrayToString/
title: \u041f\u0440\u0435\u043e\u0431\u0440\u0430\u0437\u043e\u0432\u0430\u0442\u044c \u043c\u0430\u0441\u0441\u0438\u0432 \u0432 \u0441\u0442\u0440\u043e\u043a\u0443 - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:17.311357+00:00
---

# Преобразовать массив в строку - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/ConvertArrayToString/

Text

# Преобразовать массив в строку - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Узел Convert Array to String принимает массив (список) элементов и преобразует его в форматированную JSON-строку.

Копировать страницуКопировать страницу

Узел Convert Array to String принимает массив (список) элементов и преобразует его в форматированную JSON-строку. Это полезно, когда необходимо сериализовать данные массива для отображения, записи в журнал или передачи в другие системы, ожидающие строковый ввод.

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`массив`| Массив для преобразования в JSON-строку| ARRAY| Да| -  
`отступ`| Количество пробелов на уровень отступа. Значение 0 создает компактную однострочную строку (по умолчанию: 2)| INT| Нет| от 0 до 8  
  
## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`STRING`| Массив, преобразованный в строку в формате JSON| STRING  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/ConvertArrayToString/ru.md)

* * *

**Source fingerprint (SHA-256):** `ac8397fed0336f546403ee3e1f17d7e8f5973190b102e74943f098bf6905f726`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/ConvertArrayToString.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/ConvertArrayToString)

[Конвертер регистра](https://docs.comfy.org/ru/built-in-nodes/CaseConverter)[Преобразовать словарь в строку](https://docs.comfy.org/ru/built-in-nodes/ConvertDictionaryToString)
