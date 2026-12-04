---
url: https://docs.comfy.org/ru/built-in-nodes/TripoRigCheckNode/
title: Tripo: \u041f\u0440\u043e\u0432\u0435\u0440\u043a\u0430 \u0440\u0438\u0433\u0430 - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:47:15.324700+00:00
---

# Tripo: Проверка рига - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/TripoRigCheckNode/

Tripo

# Tripo: Проверка рига - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Этот узел отправляет ID завершённой задачи Tripo 3D-модели в Tripo API и проверяет, можно ли для этой модели выполнить риггинг.

Копировать страницуКопировать страницу

Этот узел отправляет ID завершённой задачи Tripo 3D-модели в Tripo API и проверяет, можно ли для этой модели выполнить риггинг. Он ожидает завершения проверки, а затем возвращает результат «да/нет» и тип скелета, который Tripo рекомендует для модели.

> **Примечание:** Tripo хранит записи о задачах на своих серверах 7 дней (с 1 декабря 2026 г.). ID задачи, созданный раньше этого срока, больше не разрешается, поэтому повторный запуск сохранённого рабочего процесса после этого срока завершается ошибкой на этом узле. Чтобы продолжить, запустите предыдущий узел Tripo ещё раз, чтобы создать новый ID задачи, или повторно импортируйте уже загруженную модель с помощью **Tripo: Импорт модели**.

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`model_task_id`| ID задачи Tripo для модели, которую нужно проанализировать. Он идентифицирует модель, ранее сгенерированную, импортированную или иным способом созданную через задачу Tripo.| MODEL_TASK_ID| Да| N/A  
  
## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`riggable`| Можно ли выполнить риггинг модели.| BOOLEAN  
`rig_type`| Рекомендуемый скелет: biped, quadruped, hexapod, octopod, avian, serpentine или aquatic; ‘others’, если модель не поддаётся риггингу.| STRING  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/TripoRigCheckNode/ru.md)

* * *

**Source fingerprint (SHA-256):** `3aa0bc194e887804b92ca1f9f2b12997c73e111fb282c5de96e55f664c21545e`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/TripoRigCheckNode.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/TripoRigCheckNode)

[Tripo: Ретопология](https://docs.comfy.org/ru/built-in-nodes/TripoRetopologyNode)[Tripo: Риггинг модели](https://docs.comfy.org/ru/built-in-nodes/TripoRigNode)
