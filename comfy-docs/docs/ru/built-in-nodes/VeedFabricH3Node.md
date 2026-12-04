---
url: https://docs.comfy.org/ru/built-in-nodes/VeedFabricH3Node/
title: VeedFabricH3Node - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:47:19.035028+00:00
---

# VeedFabricH3Node - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/VeedFabricH3Node/

Video

# VeedFabricH3Node - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Превратите статичное изображение и речевую дорожку в говорящее видео с синхронизацией губ с помощью VEED Fabric H3.

Копировать страницуКопировать страницу

Превратите статичное изображение и речевую дорожку в говорящее видео с синхронизацией губ с помощью VEED Fabric H3. Промпт может задавать жесты, объекты, эмоции и движение камеры; видео сохраняет соотношение сторон изображения и имеет длительность, равную аудио.

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`image`| Изображение с чётко видимым лицом. Видео сохраняет его соотношение сторон.| IMAGE| Да| -  
`audio`| Речь для синхронизации губ, от 1 до 14 секунд. Задаёт длительность видео.| AUDIO| Да| от 1 до 14 секунд  
`prompt`| Необязательно. Опишите, что вы хотите увидеть: жесты, объекты, эмоции и одно движение камеры, например `Lifts the mug, takes a sip, then keeps talking. Static camera.` Не записывайте произносимые слова. (по умолчанию: `""`)| STRING| Да| -  
`seed`| Сид управляет тем, должен ли узел выполняться повторно; результаты недетерминированы независимо от сида. (по умолчанию: 42)| INT| Да| от 0 до 2147483647  
`resolution`| Короткая сторона видео. Модель рендерит в 768p; 1080p и 2k получаются из него апскейлингом. (по умолчанию: `"768p"`)| COMBO| Да| `"768p"`  
`"1080p"`  
`"2k"`  
  
**Ограничения:**

  * Изображение должно иметь не менее 128 пикселей по короткой стороне и соотношение сторон в диапазоне от 1:4 до 4:1.
  * Речевая дорожка должна иметь длительность от 1 до 14 секунд; она задаёт длительность видео.



## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`VIDEO`| Говорящее видео: входное изображение анимировано в соответствии с речевой дорожкой.| VIDEO  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/VeedFabricH3Node/ru.md)

* * *

**Source fingerprint (SHA-256):** `529b07cda009100b29bbc5bb3ee14fca2f8301eb51ddfc0f5f3fba5233eb0ec3`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/VeedFabricH3Node.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/VeedFabricH3Node)

[MAGI-2: референсы в видео](https://docs.comfy.org/ru/built-in-nodes/Magi2ReferenceToVideoApi)[Добавить префикс к тексту](https://docs.comfy.org/ru/built-in-nodes/AddTextPrefix)
