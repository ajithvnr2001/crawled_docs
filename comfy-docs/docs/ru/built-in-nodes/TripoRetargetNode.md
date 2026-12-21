---
url: https://docs.comfy.org/ru/built-in-nodes/TripoRetargetNode/
title: Tripo: \u041f\u0435\u0440\u0435\u043f\u0440\u0438\u0432\u044f\u0437\u043a\u0430 \u0440\u0438\u0433\u043d\u0443\u0442\u043e\u0439 \u043c\u043e\u0434\u0435\u043b\u0438 - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-21T16:43:34.914600+00:00
---

# Tripo: Перепривязка ригнутой модели - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/TripoRetargetNode/

Tripo

# Tripo: Перепривязка ригнутой модели - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

TripoRetargetNode применяет предустановленную анимацию к существующей 3D-модели с ригом.

Копировать страницуКопировать страницу

TripoRetargetNode применяет предустановленную анимацию к существующей 3D-модели с ригом. Он принимает ID задачи модели, для которой ранее был создан риг, отправляет запрос на ретаргетинг в Tripo API и скачивает полученный анимированный файл. Анимированная модель может быть возвращена в формате GLB или FBX, с необязательной геометрией меша и необязательным воспроизведением на месте.

> **Примечание:** Tripo хранит записи о задачах на своих серверах 7 дней (с 1 декабря 2026 г.). ID задачи, созданный раньше этого срока, больше не разрешается, поэтому повторный запуск сохранённого рабочего процесса после этого срока завершается ошибкой на этом узле. Чтобы продолжить, запустите предыдущий узел Tripo ещё раз, чтобы создать новый ID задачи, или повторно импортируйте уже загруженную модель с помощью **Tripo: Импорт модели**.

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`идентификатор_задачи_исходной_модели`| ID задачи ранее оснащённой ригом 3D-модели для ретаргетинга. Указанная задача должна быть задачей создания рига.| RIG_TASK_ID| Да| -  
`анимация`| Предустановленная анимация для применения к модели с ригом. Анимации `preset:*` работают с обеими моделями рига. Анимации `preset:biped:*` созданы для ригов из модели v1.0-20240301; риг v2.5 принимает только chop, climb, dive, fall, hurt, idle, jump, run, shoot, slash, turn и walk.| COMBO| Да| `"preset:idle"`  
`"preset:walk"`  
`"preset:run"`  
`"preset:dive"`  
`"preset:climb"`  
`"preset:jump"`  
`"preset:slash"`  
`"preset:shoot"`  
`"preset:hurt"`  
`"preset:fall"`  
`"preset:turn"`  
`"preset:quadruped:walk"`  
`"preset:hexapod:walk"`  
`"preset:octopod:walk"`  
`"preset:serpentine:march"`  
`"preset:aquatic:march"`  
плюс дополнительные опции `"preset:biped:*"`, отображаемые в UI  
`out_format`| Формат выходного файла; результат поступает на соответствующий выход. (по умолчанию: glb)| COMBO| Нет| `"glb"`  
`"fbx"`  
`export_with_geometry`| Включать меш в экспорт; при выключении экспортируется только анимированный скелет. (по умолчанию: True)| BOOLEAN| Нет| True  
False  
`animate_in_place`| Воспроизводить анимацию на месте, без смещения корня. (по умолчанию: False)| BOOLEAN| Нет| True  
False  
`auth_token_comfy_org`| Токен аутентификации для доступа к API Comfy.org (скрытый параметр).| AUTH_TOKEN_COMFY_ORG| Нет| -  
`api_key_comfy_org`| Ключ API для доступа к сервису Comfy.org (скрытый параметр).| API_KEY_COMFY_ORG| Нет| -  
`unique_id`| Уникальный идентификатор для отслеживания операции (скрытый параметр).| UNIQUE_ID| Нет| -  
  
Примечание: Анимации из группы `preset:*` работают с обеими моделями рига. Анимации из группы `preset:biped:*` созданы для ригов из модели v1.0-20240301; риг v2.5 принимает только chop, climb, dive, fall, hurt, idle, jump, run, shoot, slash, turn и walk. Если указанный риг был создан по спецификации Mixamo и версии модели, начинающейся с `v1.0`, вызов ретаргетинга завершается ошибкой. Запрошенный выходной формат должен быть GLB или FBX; если сервис возвращает любой другой тип файла, узел выдаёт ошибку.

## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`файл модели`| Сгенерированный файл анимированной 3D-модели (только для обратной совместимости).| STRING  
`task_id ретаргетинга`| ID задачи для отслеживания операции ретаргетинга.| RETARGET_TASK_ID  
`GLB`| Анимированная 3D-модель в формате, заданном `out_format`. Выходы GLB и FBX содержат один и тот же файл.| FILE3DGLB  
`FBX`| Анимированная 3D-модель в формате, заданном `out_format`. Выходы GLB и FBX содержат один и тот же файл.| FILE3DFBX  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/TripoRetargetNode/ru.md)

* * *

**Source fingerprint (SHA-256):** `a710628f6149b0e6a951381992825b2d85ffd95779d37817ad8b0d09e9504a6b`

Последнее изменение 21 декабря 2026 г.

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/TripoRetargetNode.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/TripoRetargetNode)

[Tripo P2: Текст в модель](https://docs.comfy.org/ru/built-in-nodes/TripoPSeriesTextToModelNode)[Tripo: Ретопология](https://docs.comfy.org/ru/built-in-nodes/TripoRetopologyNode)
