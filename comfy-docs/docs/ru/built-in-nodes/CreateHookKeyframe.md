---
url: https://docs.comfy.org/ru/built-in-nodes/CreateHookKeyframe/
title: \u0421\u043e\u0437\u0434\u0430\u0442\u044c \u043a\u043b\u044e\u0447\u0435\u0432\u043e\u0439 \u043a\u0430\u0434\u0440 \u0445\u0443\u043a\u0430 - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:16.161097+00:00
---

# Создать ключевой кадр хука - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/CreateHookKeyframe/

Scheduling

# Создать ключевой кадр хука - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Узел Create Hook Keyframe позволяет задавать конкретные точки в процессе генерации, в которых изменяется поведение хуков.

Копировать страницуКопировать страницу

Узел Create Hook Keyframe позволяет задавать конкретные точки в процессе генерации, в которых изменяется поведение хуков. Он создаёт ключевые кадры, изменяющие силу хуков на определённых процентах выполнения генерации. Эти ключевые кадры можно объединять в цепочки для создания сложных схем управления.

## Входные параметры

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`множитель_силы`| Множитель силы хука в этом ключевом кадре (по умолчанию: 1.0)| FLOAT| Да| -20.0 до 20.0  
`процент_начала`| Процентная точка в процессе генерации, в которой вступает в силу этот ключевой кадр (по умолчанию: 0.0)| FLOAT| Да| 0.0 до 1.0  
`предыдущий_hook_kf`| Необязательная предыдущая группа ключевых кадров хука, к которой нужно добавить этот ключевой кадр| HOOK_KEYFRAMES| Нет| -  
  
## Выходные параметры

Имя выходного параметра| Описание| Тип данных  
---|---|---  
`HOOK_KF`| Группа ключевых кадров хука, включающая только что созданный ключевой кадр| HOOK_KEYFRAMES  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/CreateHookKeyframe/ru.md)

* * *

**Source fingerprint (SHA-256):** `51893311a0623cafcf8c2d8af00e4005ca2fea2df9474e87d7d4b332b38435c3`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/CreateHookKeyframe.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/CreateHookKeyframe)

[Создать хук модели как LoRA (Только модель)](https://docs.comfy.org/ru/built-in-nodes/CreateHookModelAsLoraModelOnly)[Создать ключевые кадры хука из чисел с плавающей запятой](https://docs.comfy.org/ru/built-in-nodes/CreateHookKeyframesFromFloats)
