---
url: https://docs.comfy.org/ru/built-in-nodes/VAESave/
title: \u0421\u043e\u0445\u0440\u0430\u043d\u0438\u0442\u044c VAE - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:47:18.238611+00:00
---

# Сохранить VAE - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/VAESave/

Merging

# Сохранить VAE - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Узел VAESave предназначен для сохранения VAE-моделей вместе с их метаданными, включая подсказки и дополнительную информацию PNG

Копировать страницуКопировать страницу

Узел VAESave предназначен для сохранения VAE-моделей вместе с их метаданными, включая подсказки и дополнительную информацию PNG, в указанную выходную директорию. Он инкапсулирует функциональность сериализации состояния модели и связанной информации в файл, что облегчает сохранение и обмен обученными моделями.

## Входные параметры

Параметр| Описание| Тип данных  
---|---|---  
`vae`| VAE-модель для сохранения. Этот параметр является ключевым, так как представляет модель, состояние которой подлежит сериализации и сохранению.| VAE  
`префикс_названия_файла`| Префикс для имени файла, под которым будут сохранены модель и её метаданные. Это позволяет организовать хранение и упрощает поиск моделей.| STRING  
  
## Выходные параметры

Узел не имеет выходных типов.

> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/VAESave/ru.md)

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/VAESave.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/VAESave)

[Сохранить веса LoRA](https://docs.comfy.org/ru/built-in-nodes/SaveLoRA)[Объединение моделей MiniMax H3](https://docs.comfy.org/ru/built-in-nodes/ModelMergeMiniMaxH3)
