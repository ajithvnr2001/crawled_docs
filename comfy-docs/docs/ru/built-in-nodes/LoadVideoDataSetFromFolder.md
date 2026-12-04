---
url: https://docs.comfy.org/ru/built-in-nodes/LoadVideoDataSetFromFolder/
title: \u0417\u0430\u0433\u0440\u0443\u0437\u0438\u0442\u044c \u0412\u0438\u0434\u0435\u043e (\u0438\u0437 \u043f\u0430\u043f\u043a\u0438) - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:37.283172+00:00
---

# Загрузить Видео (из папки) - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/LoadVideoDataSetFromFolder/

Video

# Загрузить Видео (из папки) - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Загружает набор видео из выбранной папки внутри входной директории ComfyUI и возвращает их в виде списка ленивых ссылок на видео.

Копировать страницуКопировать страницу

Загружает набор видео из выбранной папки внутри входной директории ComfyUI и возвращает их в виде списка ленивых ссылок на видео. Этот узел загружает набор видео: кадры декодируются только тогда, когда они действительно нужны другому узлу. Поддерживаемые форматы: MP4, AVI, MOV, WEBM, MKV и FLV.

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`папка`| Папка, содержащая видеофайлы.| COMBO| Да| Все подпапки, доступные во входной директории ComfyUI (заполняется динамически)  
  
**Примечание:** Выбранная папка должна быть подпапкой входной директории ComfyUI и содержать хотя бы один поддерживаемый видеофайл. Поддерживаемые расширения: MP4, AVI, MOV, WEBM, MKV и FLV. Если не найдено ни одного поддерживаемого видеофайла или если путь к папке оказывается за пределами входной директории, узел выдаёт ошибку.

## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`videos`| Список ленивых ссылок на видео, по одной для каждого поддерживаемого видеофайла в выбранной папке, отсортированный по имени файла в алфавитном порядке. Кадры видео декодируются только тогда, когда выход используется другим узлом.| VIDEO (list)  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/LoadVideoDataSetFromFolder/ru.md)

* * *

**Source fingerprint (SHA-256):** `6a7e6115872bb994fa554bb9de84bcd419106485403a3d2db654cbdd6c72bbe5`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/LoadVideoDataSetFromFolder.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/LoadVideoDataSetFromFolder)

[Загрузить видео](https://docs.comfy.org/ru/built-in-nodes/LoadVideo)[Загрузить Видео-Текст (из папки)](https://docs.comfy.org/ru/built-in-nodes/LoadVideoTextDataSetFromFolder)
