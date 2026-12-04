---
url: https://docs.comfy.org/ru/built-in-nodes/LTXVConditioning/
title: \u041a\u043e\u043d\u0434\u0438\u0446\u0438\u043e\u043d\u0438\u0440\u043e\u0432\u0430\u043d\u0438\u0435 LTXV - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:33.078700+00:00
---

# Кондиционирование LTXV - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/LTXVConditioning/

Ltxv

# Кондиционирование LTXV - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Узел LTXVConditioning добавляет информацию о частоте кадров к положительным и отрицательным входам кондишининга для моделей генерации видео.

Копировать страницуКопировать страницу

Узел LTXVConditioning добавляет информацию о частоте кадров к положительным и отрицательным входам кондишининга для моделей генерации видео. Он принимает существующие данные кондишининга и применяет указанное значение частоты кадров к обоим наборам кондишининга, делая их пригодными для обработки видеомоделями.

## Входы

Параметр| Описание| Тип данных| Требуется| Диапазон  
---|---|---|---|---  
`положительный`| Положительный вход кондишининга, который получит информацию о частоте кадров| CONDITIONING| Да| -  
`отрицательный`| Отрицательный вход кондишининга, который получит информацию о частоте кадров| CONDITIONING| Да| -  
`частота_кадров`| Значение частоты кадров, применяемое к обоим наборам кондишининга (по умолчанию: 25.0)| FLOAT| Да| 0.0 - 1000.0  
  
## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`положительный`| Положительный кондишининг с примененной информацией о частоте кадров| CONDITIONING  
`отрицательный`| Отрицательный кондишининг с примененной информацией о частоте кадров| CONDITIONING  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/LTXVConditioning/ru.md)

* * *

**Source fingerprint (SHA-256):** `c8546b691329f2934995f97a6db2e1393d2928bf1a7438fd079d52f87bee1c35`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/LTXVConditioning.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/LTXVConditioning)

[LTXV Добавить латентную направляющую](https://docs.comfy.org/ru/built-in-nodes/LTXVAddLatentGuide)[LTXVCropGuides](https://docs.comfy.org/ru/built-in-nodes/LTXVCropGuides)
