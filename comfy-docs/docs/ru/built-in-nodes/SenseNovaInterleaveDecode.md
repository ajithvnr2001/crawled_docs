---
url: https://docs.comfy.org/ru/built-in-nodes/SenseNovaInterleaveDecode/
title: \u0414\u0435\u043a\u043e\u0434\u0438\u0440\u043e\u0432\u0430\u043d\u0438\u0435 \u0447\u0435\u0440\u0435\u0434\u043e\u0432\u0430\u043d\u0438\u044f SenseNova - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:47:05.898711+00:00
---

# Декодирование чередования SenseNova - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/SenseNovaInterleaveDecode/

Sensenova

# Декодирование чередования SenseNova - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Преобразуйте историю interleave, оставленную SenseNova Conditioning, в пригодный для использования текст, изображения и рассуждения.

Копировать страницуКопировать страницу

Преобразуйте историю interleave, оставленную SenseNova Conditioning, в пригодный для использования текст, изображения и рассуждения. Запустите этот узел в конце цикла при отключённой опции End Loop accumulate, чтобы собрать всё, что модель создала за один проход.

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`clip`| Модель SenseNova CLIP, используемая для декодирования сгенерированных токенов.| CLIP| Да| -  
`кондиционирование`| Interleave-кондиционирование от SenseNova Conditioning.| CONDITIONING| Да| -  
`сэмплы`| Последний пиксельный латент KSampler; нужен, когда цикл завершился на запросе изображения.| LATENT| Нет| -  
  
**Ограничения и поведение:**

  * Вход `conditioning` должен поступать из SenseNova Conditioning в задаче `interleave` или `self-correction`; в противном случае возникает ошибка.
  * Когда модель ожидает изображение, подключите выход LATENT сэмплера к `samples`.
  * Эталонные изображения, подключённые в начале запуска, исключаются из выходных данных; если изображение не было сгенерировано, потребители изображений пропускаются.



## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`text`| Текст, декодированный из истории interleave, где маркеры изображений заменены пустыми строками.| STRING  
`images`| Изображения, которые модель сгенерировала во время запуска.| IMAGE  
`thinking`| Текст рассуждений модели, если она его сформировала.| STRING  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/SenseNovaInterleaveDecode/ru.md)

* * *

**Source fingerprint (SHA-256):** `62c7ded50c1348e2242319209729a17d543d80e4d01ddf173cf8b77e4fd0be50`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/SenseNovaInterleaveDecode.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/SenseNovaInterleaveDecode)

[Кондиционирование SenseNova](https://docs.comfy.org/ru/built-in-nodes/SenseNovaConditioning)[Загрузить обучающий набор данных](https://docs.comfy.org/ru/built-in-nodes/LoadTrainingDataset)
