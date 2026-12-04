---
url: https://docs.comfy.org/ru/built-in-nodes/SenseNovaConditioning/
title: \u041a\u043e\u043d\u0434\u0438\u0446\u0438\u043e\u043d\u0438\u0440\u043e\u0432\u0430\u043d\u0438\u0435 SenseNova - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:47:05.856126+00:00
---

# Кондиционирование SenseNova - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/SenseNovaConditioning/

Sensenova

# Кондиционирование SenseNova - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Подготовьте conditioning SenseNova для генерации изображений или для чередующегося вывода текста и изображений.

Копировать страницуКопировать страницу

Подготовьте conditioning SenseNova для генерации изображений или для чередующегося вывода текста и изображений. Селектор `task` задает шаблон промпта и поведение остановки, а узел сообщает, требуется ли модели изображение, чтобы цикл знал, когда запускать сэмплер.

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`clip`| Модель SenseNova CLIP. Подключите CLIP-загрузчик, который также питает CLIP Text Encode; выход энкодера идёт в `conditioning`. Обязательна для каждой задачи, кроме случая, когда входящий conditioning пуст или уже завершен.| CLIP| Нет| -  
`кондиционирование`| Текстовый conditioning SenseNova из CLIP Text Encode.| CONDITIONING| Да| -  
`негативный`| Необязательный негативный conditioning. Обновляется и возвращается для задач `interleave` и `self-correction`.| CONDITIONING| Нет| -  
`задача`| Задача для выполнения. `"image"` кодирует промпт для стандартного сэмплера, `"image thinking"` позволяет модели подумать перед ответом, `"interleave"` создает текст и изображения за один проход, а `"self-correction"` позволяет модели исправить собственный предыдущий вывод.| DYNAMIC_COMBO| Да| `"image"`  
`"image thinking"`  
`"interleave"`  
`"self-correction"`  
`max_tokens`| Максимальное количество токенов, генерируемых за этот вызов. По умолчанию: 1024.| INT| Да| от 1 до 8192  
  
### Входы `interleave`

Эти входы появляются, когда для `task` задано значение `"interleave"`.

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`thinking`| Позволить модели подумать перед ответом. По умолчанию: True.| BOOLEAN| Да| True  
False  
`samples`| Предыдущий вывод сэмплера, подключаемый при продолжении после запроса изображения.| LATENT| Нет| -  
  
### Входы `self-correction`

Эти входы появляются, когда для `task` задано значение `"self-correction"`.

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`samples`| Предыдущий вывод сэмплера, подключаемый при продолжении после запроса изображения.| LATENT| Нет| -  
  
**Ограничения и поведение:**

  * Вход `clip` принимает саму модель SenseNova CLIP, а не выход CLIP Text Encode (это `CONDITIONING`). Если входящий conditioning пуст или уже завершен, узел возвращает результат, не используя `clip`; в остальных случаях отсутствующий `clip` или модель, не являющаяся SenseNova CLIP, — это ошибка.
  * `"image thinking"` требует ровно одну запись положительного conditioning; `"interleave"` и `"self-correction"` требуют одну положительную и одну отрицательную запись.
  * Когда модель ожидает изображение, подключите выход LATENT предыдущего сэмплера к `samples`. Передача сэмплов до запроса изображения является ошибкой.
  * Когда входящий conditioning уже завершен, узел возвращает его без изменений с пустым `generated_text` и `image_requested`, установленным в False.



## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`conditioning`| Conditioning для сэмплера, расширенный текстом, сгенерированным за этот вызов.| CONDITIONING  
`generated_text`| Текст, сгенерированный за этот вызов. Используйте SenseNova Interleave Decode для получения полного результата.| STRING  
`negative`| Обновленный негативный conditioning для задач `interleave` и `self-correction`.| CONDITIONING  
`image_requested`| True, когда модель запросила изображение: запустите сэмплер, затем передайте результат цикла обратно в этот узел.| BOOLEAN  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/SenseNovaConditioning/ru.md)

* * *

**Source fingerprint (SHA-256):** `97fcdc26ccf80f48c5628f695a4ae8231b065b67414c93dec9bced6bb8d4c77c`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/SenseNovaConditioning.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/SenseNovaConditioning)

[KSampler (Расширенный)](https://docs.comfy.org/ru/built-in-nodes/KSamplerAdvanced)[Декодирование чередования SenseNova](https://docs.comfy.org/ru/built-in-nodes/SenseNovaInterleaveDecode)
