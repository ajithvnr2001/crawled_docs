---
url: https://docs.comfy.org/ru/built-in-nodes/ConditioningCombine/
title: \u041a\u043e\u043d\u0434\u0438\u0446\u0438\u043e\u043d\u0438\u0440\u043e\u0432\u0430\u043d\u0438\u0435 (\u041e\u0431\u044a\u0435\u0434\u0438\u043d\u0435\u043d\u0438\u0435) - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:14.375298+00:00
---

# Кондиционирование (Объединение) - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/ConditioningCombine/

изображение

# Кондиционирование (Объединение) - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Этот узел объединяет два входа conditioning в один выход, эффективно объединяя их информацию.

Копировать страницуКопировать страницу

Этот узел объединяет два входа conditioning в один выход, эффективно объединяя их информацию. Два условия комбинируются с помощью конкатенации списков.

## Входы

Имя параметра| Описание| Тип данных  
---|---|---  
`условие_1`| Первый вход conditioning для объединения. Он имеет равную важность с `условие_2` в процессе комбинирования.| `CONDITIONING`  
`условие_2`| Второй вход conditioning для объединения. Он имеет равную важность с `условие_1` в процессе комбинирования.| `CONDITIONING`  
  
## Выходы

Имя параметра| Описание| Тип данных  
---|---|---  
`conditioning`| Результат объединения `условие_1` и `условие_2`, содержащий объединённую информацию.| `CONDITIONING`  
  
## Сценарии использования

Сравните две группы ниже: левая сторона использует узел ConditioningCombine, в то время как правая сторона показывает обычный выход. ![Сравнение](https://mintcdn.com/dripart/r1WgNOrRhVXUBgky/images/built-in-nodes/ConditioningCombine/compare.jpg?fit=max&auto=format&n=r1WgNOrRhVXUBgky&q=85&s=b12d255c2a5bc25704099f40aedabf0c) В этом примере два условия, используемые в `Conditioning Combine`, имеют одинаковую важность. Поэтому вы можете использовать разные текстовые кодировки для стиля изображения, характеристик объекта и т.д., что позволяет более полно выводить признаки промпта. Второй промпт использует объединённый полный промпт, но семантическое понимание может кодировать совершенно разные условия. Используя этот узел, вы можете достичь:

  * Базового объединения текста: Подключите выходы двух узлов `CLIP Text Encode` к двум входным портам `Conditioning Combine`
  * Комбинирования сложных промптов: Объедините позитивные и негативные промпты или отдельно кодируйте основные описания и описания стиля перед объединением
  * Цепочки комбинирования условий: Несколько узлов `Conditioning Combine` могут быть использованы последовательно для достижения постепенного объединения нескольких условий



> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/ConditioningCombine/ru.md)

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/ConditioningCombine.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/ConditioningCombine)

[Пакет изображений](https://docs.comfy.org/ru/built-in-nodes/BatchImagesNode)[Пустое изображение](https://docs.comfy.org/ru/built-in-nodes/EmptyImage)
