---
url: https://docs.comfy.org/ru/built-in-nodes/Hunyuan3Dv2ConditioningMultiView/
title: Hunyuan3Dv2ConditioningMultiView - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:26.523438+00:00
---

# Hunyuan3Dv2ConditioningMultiView - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/Hunyuan3Dv2ConditioningMultiView/

Hunyuan 3d

# Hunyuan3Dv2ConditioningMultiView - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Узел Hunyuan3Dv2ConditioningMultiView объединяет выходы CLIP vision с максимум четырёх видов (спереди, слева

Копировать страницуКопировать страницу

Узел Hunyuan3Dv2ConditioningMultiView объединяет выходы CLIP vision с максимум четырёх видов (спереди, слева, сзади и справа) в единый многовидовой conditioning. Для каждого предоставленного вида к его эмбеддингу CLIP vision добавляется позиционное кодирование, а полученные эмбеддинги конкатенируются. Узел выводит положительный conditioning на основе объединённых эмбеддингов и отрицательный conditioning, заполненный нулями той же формы.

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`фронт`| Выход CLIP vision для вида спереди. Необязательный вход вида.| CLIP_VISION_OUTPUT| Нет| -  
`слева`| Выход CLIP vision для вида слева. Необязательный вход вида.| CLIP_VISION_OUTPUT| Нет| -  
`сзади`| Выход CLIP vision для вида сзади. Необязательный вход вида.| CLIP_VISION_OUTPUT| Нет| -  
`справа`| Выход CLIP vision для вида справа. Необязательный вход вида.| CLIP_VISION_OUTPUT| Нет| -  
  
**Примечание:** Для работы узла должен быть предоставлен хотя бы один вход вида. Узел обрабатывает только виды, содержащие допустимые данные выхода CLIP vision, и пропускает неподключённые виды. Каждый вид получает фиксированное позиционное кодирование в зависимости от своего слота (`front`, `left`, `back`, `right`), а обработанные эмбеддинги из всех предоставленных видов объединяются по измерению последовательности.

## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`positive`| Положительный conditioning, содержащий объединённые многовидовые эмбеддинги с позиционным кодированием.| CONDITIONING  
`negative`| Отрицательный conditioning с нулевыми значениями, совпадающий по форме с положительным conditioning.| CONDITIONING  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/Hunyuan3Dv2ConditioningMultiView/ru.md)

* * *

**Source fingerprint (SHA-256):** `1492b51661d0bb8f2c142c1b1e8ef104beed1b9dae532a970e2928e27ad71d69`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/Hunyuan3Dv2ConditioningMultiView.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/Hunyuan3Dv2ConditioningMultiView)

[Hunyuan3Dv2Conditioning](https://docs.comfy.org/ru/built-in-nodes/Hunyuan3Dv2Conditioning)[Кодирование текста CLIP HunyuanDiT](https://docs.comfy.org/ru/built-in-nodes/CLIPTextEncodeHunyuanDiT)
