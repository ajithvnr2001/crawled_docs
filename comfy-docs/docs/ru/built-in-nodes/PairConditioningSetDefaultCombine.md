---
url: https://docs.comfy.org/ru/built-in-nodes/PairConditioningSetDefaultCombine/
title: \u0423\u0441\u0442\u0430\u043d\u043e\u0432\u0438\u0442\u044c \u0437\u043d\u0430\u0447\u0435\u043d\u0438\u0435 \u043f\u043e \u0443\u043c\u043e\u043b\u0447\u0430\u043d\u0438\u044e \u0434\u043b\u044f \u043e\u0431\u044a\u0435\u0434\u0438\u043d\u0435\u043d\u0438\u044f \u043f\u0430\u0440 \u043a\u043e\u043d\u0434\u0438\u0446\u0438\u043e\u043d\u0438\u0440\u043e\u0432\u0430\u043d\u0438\u044f - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:48.048393+00:00
---

# Установить значение по умолчанию для объединения пар кондиционирования - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/PairConditioningSetDefaultCombine/

Hooks

# Установить значение по умолчанию для объединения пар кондиционирования - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Узел PairConditioningSetDefaultAndCombine устанавливает значения кондиционирования по умолчанию и объединяет их с входными данными кондиционирования.

Копировать страницуКопировать страницу

Узел **PairConditioningSetDefaultAndCombine** устанавливает значения кондиционирования по умолчанию и объединяет их с входными данными кондиционирования. Он принимает положительные и отрицательные входы кондиционирования вместе с их версиями по умолчанию, затем обрабатывает их через систему хуков ComfyUI для получения итоговых выходов кондиционирования, включающих значения по умолчанию.

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`положительный`| Основной положительный вход кондиционирования для обработки| CONDITIONING| Да| -  
`отрицательный`| Основной отрицательный вход кондиционирования для обработки| CONDITIONING| Да| -  
`положительный_ПО_УМОЛЧАНИЮ`| Значения положительного кондиционирования по умолчанию, используемые как резервные| CONDITIONING| Да| -  
`отрицательный_ПО_УМОЛЧАНИЮ`| Значения отрицательного кондиционирования по умолчанию, используемые как резервные| CONDITIONING| Да| -  
`хуки`| Необязательная группа хуков для пользовательской логики обработки| HOOKS| Нет| -  
  
## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`positive`| Обработанное положительное кондиционирование с включенными значениями по умолчанию| CONDITIONING  
`negative`| Обработанное отрицательное кондиционирование с включенными значениями по умолчанию| CONDITIONING  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/PairConditioningSetDefaultCombine/ru.md)

* * *

**Source fingerprint (SHA-256):** `dfa47d0fe02e81db8b68d20ae9b765c2518773f4f7fc8caf774cb870267dbb21`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/PairConditioningSetDefaultCombine.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/PairConditioningSetDefaultCombine)

[Установить значение по умолчанию для объединения кондиционирования](https://docs.comfy.org/ru/built-in-nodes/ConditioningSetDefaultCombine)[DeprecatedCheckpointLoader](https://docs.comfy.org/ru/built-in-nodes/DeprecatedCheckpointLoader)
