---
url: https://docs.comfy.org/ru/built-in-nodes/PerpNeg/
title: PerpNeg (\u0423\u0421\u0422\u0410\u0420\u0415\u041b\u041e \u0438\u0437-\u0437\u0430 PerpNegGuider) - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:48.302122+00:00
---

# PerpNeg (УСТАРЕЛО из-за PerpNegGuider) - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/PerpNeg/

Experimental

# PerpNeg (УСТАРЕЛО из-за PerpNegGuider) - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Узел PerpNeg применяет перпендикулярное негативное управление к процессу сэмплирования модели.

Копировать страницуКопировать страницу

Узел PerpNeg применяет перпендикулярное негативное управление к процессу сэмплирования модели. Этот узел изменяет функцию конфигурации модели для корректировки предсказаний шума с использованием негативного кондиционирования и масштабирующих коэффициентов. Данный узел устарел и заменён узлом PerpNegGuider для улучшенной функциональности.

## Входные параметры

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`модель`| Модель, к которой применяется перпендикулярное негативное управление| MODEL| Да| -  
`пустое_условие`| Пустое кондиционирование, используемое для расчётов негативного управления| CONDITIONING| Да| -  
`масштаб_отриц`| Масштабирующий коэффициент для негативного управления (по умолчанию: 1.0)| FLOAT| Нет| 0.0 - 100.0  
  
## Выходные параметры

Имя выхода| Описание| Тип данных  
---|---|---  
`модель`| Модифицированная модель с применённым перпендикулярным негативным управлением| MODEL  
  
**Примечание** : Этот узел устарел и заменён узлом PerpNegGuider. Он помечен как экспериментальный и не должен использоваться в рабочих процессах.

> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/PerpNeg/ru.md)

* * *

**Source fingerprint (SHA-256):** `6be4ab03cfbda33ed3966ecd579c1a5e3242bdfb163fecefb9c80073a8827cae`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/PerpNeg.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/PerpNeg)

[Mahiro настолько мила, что заслуживает лучшей функции руководства!! (。・ω・。)](https://docs.comfy.org/ru/built-in-nodes/Mahiro)[PerpNegGuider](https://docs.comfy.org/ru/built-in-nodes/PerpNegGuider)
