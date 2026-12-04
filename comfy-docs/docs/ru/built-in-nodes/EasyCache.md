---
url: https://docs.comfy.org/ru/built-in-nodes/EasyCache/
title: EasyCache - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:18.779111+00:00
---

# EasyCache - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/EasyCache/

Debug

# EasyCache - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Узел EasyCache добавляет в модель диффузии встроенную систему кэширования

Копировать страницуКопировать страницу

Узел EasyCache добавляет в модель диффузии встроенную систему кэширования, которая ускоряет сэмплирование за счёт повторного использования результатов ранее вычисленных шагов вместо пересчёта каждого шага. Он активируется только между настраиваемыми начальной и конечной точками процесса сэмплирования и пропускает шаги, когда оценённое изменение выходных данных остаётся ниже заданного пользователем порога. Это экспериментальный узел, предназначенный для продвинутой отладки.

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`модель`| Модель, к которой нужно добавить EasyCache.| MODEL| Да| -  
`порог_повторного_использования`| Порог для повторного использования кэшированных шагов (по умолчанию: 0.2).| FLOAT| Да| 0.0 - 3.0  
`начальный_процент`| Относительный шаг сэмплирования, с которого начинается использование EasyCache (по умолчанию: 0.15).| FLOAT| Да| 0.0 - 1.0  
`конечный_процент`| Относительный шаг сэмплирования, на котором заканчивается использование EasyCache (по умолчанию: 0.95).| FLOAT| Да| 0.0 - 1.0  
`подробный`| Нужно ли выводить подробную информацию в журнал (по умолчанию: False).| BOOLEAN| Да| -  
  
## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`model`| Модель с добавленной функциональностью EasyCache.| MODEL  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/EasyCache/ru.md)

* * *

**Source fingerprint (SHA-256):** `3e10ac65f8df58ce8649fdf599e62bfb86f2d4166840bed5622c0aa2c419cd38`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/EasyCache.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/EasyCache)

[VoxelToMeshBasic](https://docs.comfy.org/ru/built-in-nodes/VoxelToMeshBasic)[Ленивый кэш](https://docs.comfy.org/ru/built-in-nodes/LazyCache)
