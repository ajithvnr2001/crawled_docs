---
url: https://docs.comfy.org/ru/built-in-nodes/DisableNoise/
title: \u041e\u0442\u043a\u043b\u044e\u0447\u0438\u0442\u044c \u0448\u0443\u043c - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:17.881318+00:00
---

# Отключить шум - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/DisableNoise/

Noise

# Отключить шум - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Этот узел предоставляет пустую конфигурацию шума, которая отключает генерацию шума во время сэмплирования.

Копировать страницуКопировать страницу

Этот узел предоставляет пустую конфигурацию шума, которая отключает генерацию шума во время сэмплирования. Он выводит специальный объект шума, не содержащий данных шума, поэтому любой подключенный к нему узел пропускает операции, связанные с шумом. Его также можно найти по псевдониму «zero noise».

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
 _Нет входных параметров_|  Этот узел не требует входных параметров.| -| -| -  
  
## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`NOISE`| Возвращает пустую конфигурацию шума, которую можно использовать для отключения генерации шума в процессах сэмплирования.| NOISE  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/DisableNoise/ru.md)

* * *

**Source fingerprint (SHA-256):** `b9edcda655dab3196233b6c66fdb41eb0585b153616b793016d532992b922934`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/DisableNoise.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/DisableNoise)

[Добавить шум](https://docs.comfy.org/ru/built-in-nodes/AddNoise)[Случайный шум](https://docs.comfy.org/ru/built-in-nodes/RandomNoise)
