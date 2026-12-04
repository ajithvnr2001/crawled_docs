---
url: https://docs.comfy.org/ru/built-in-nodes/CFGNorm/
title: CFGNorm - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:10.849117+00:00
---

# CFGNorm - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/CFGNorm/

Guidance

# CFGNorm - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

CFGNorm регулирует применение classifier-free guidance (CFG) в диффузионных моделях

Копировать страницуКопировать страницу

CFGNorm регулирует применение classifier-free guidance (CFG) в диффузионных моделях, сравнивая норму условного предсказания с предсказанием с guidance и изменяя масштаб результата. Значение `strength` управляет степенью применения корректировки. По умолчанию масштабирование только ослабляет выход guidance, тогда как включение `pre_cfg` изменяет масштаб объединённого шума ДО CFG-объединения сэмплера без ограничения, что может усилить результат.

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`модель`| Диффузионная модель, к которой применяется нормализация CFG| MODEL| Да| -  
`интенсивность`| Управляет интенсивностью эффекта нормализации, применяемого к масштабированию CFG (по умолчанию: 1.0)| FLOAT| Да| от 0.0 до 100.0 (шаг 0.01)  
`pre_cfg`| Если true, изменяет масштаб объединённого шума ДО CFG-объединения сэмплера, без ограничения (может усиливать). Соответствует CFG с масштабированием по норме, используемому в таких моделях, как Lens. Значение по умолчанию false сохраняет исходное поведение только ослабления в пространстве x0 после CFG. (по умолчанию: False)| BOOLEAN| Нет| true / false  
  
Примечание: этот узел помечен как экспериментальный.

## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`patched_model`| Возвращает изменённую модель с нормализацией CFG, применённой к процессу её сэмплирования| MODEL  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/CFGNorm/ru.md)

* * *

**Source fingerprint (SHA-256):** `427dda498ebda2642489aa2591f063355a77b1e064e0dc7fa8570ed8200c2734`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/CFGNorm.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/CFGNorm)

[Тип данных вычислений VAE](https://docs.comfy.org/ru/built-in-nodes/VAEComputeDtype)[CFGZeroStar](https://docs.comfy.org/ru/built-in-nodes/CFGZeroStar)
