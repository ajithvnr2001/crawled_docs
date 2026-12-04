---
url: https://docs.comfy.org/ru/built-in-nodes/MergeTextLists/
title: \u041e\u0431\u044a\u0435\u0434\u0438\u043d\u0438\u0442\u044c \u0441\u043f\u0438\u0441\u043a\u0438 \u0442\u0435\u043a\u0441\u0442\u043e\u0432 - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:40.379887+00:00
---

# Объединить списки текстов - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/MergeTextLists/

Text

# Объединить списки текстов - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Этот узел объединяет несколько текстовых списков в один комбинированный список.

Копировать страницуКопировать страницу

Этот узел объединяет несколько текстовых списков в один комбинированный список. Он предназначен для получения текстовых входных данных в виде списков и объединяет их в один. Узел регистрирует общее количество текстов в объединённом списке.

## Входные параметры

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`тексты`| Текстовые списки для объединения. К входу можно подключить несколько списков, и они будут объединены в один.| STRING| Да| Н/Д  
  
**Примечание:** Этот узел настроен как групповой процесс (`is_group_process = True`), что означает, что он автоматически обрабатывает несколько входных списков, объединяя их перед выполнением основной функции обработки.

## Выходные параметры

Имя выхода| Описание| Тип данных  
---|---|---  
`тексты`| Единый объединённый список, содержащий все входные тексты.| STRING  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/MergeTextLists/ru.md)

* * *

**Source fingerprint (SHA-256):** `043a39a373d03f1ff79dd0746070171bab4d5d915c985e4e64fd35f802b09f69`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/MergeTextLists.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/MergeTextLists)

[Извлечь строку из JSON](https://docs.comfy.org/ru/built-in-nodes/JsonExtractString)[Извлечение по регулярному выражению](https://docs.comfy.org/ru/built-in-nodes/RegexExtract)
