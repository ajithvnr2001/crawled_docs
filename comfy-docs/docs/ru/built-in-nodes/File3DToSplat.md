---
url: https://docs.comfy.org/ru/built-in-nodes/File3DToSplat/
title: \u041f\u043e\u043b\u0443\u0447\u0438\u0442\u044c Splat - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:20.638432+00:00
---

# Получить Splat - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/File3DToSplat/

Splat

# Получить Splat - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Этот узел преобразует 3D-файл, содержащий данные гауссовых сплаттингов, в формат гауссова сплата, который можно использовать в графе узлов.

Копировать страницуКопировать страницу

Этот узел преобразует 3D-файл, содержащий данные гауссовых сплаттингов, в формат гауссова сплата, который можно использовать в графе узлов. Поддерживаются форматы PLY, SPLAT, KSPLAT и SPZ, при этом формат файла определяется автоматически по его содержимому.

## Входные параметры

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`model_3d`| 3D-файл гауссова сплата| FILE3D| Да| -  
  
Входной файл должен быть в одном из поддерживаемых форматов: PLY, SPLAT, KSPLAT или SPZ. Файлы PLY содержат полные данные сферических гармоник, в то время как другие форматы содержат только информацию об основном цвете. Формат определяется автоматически по содержимому файла.

## Выходные параметры

Имя выхода| Описание| Тип данных  
---|---|---  
`splat`| Гауссов сплат, содержащий данные о положении, масштабе, вращении, непрозрачности и сферических гармониках| SPLAT  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/File3DToSplat/ru.md)

* * *

**Source fingerprint (SHA-256):** `9f45210a1366e57a91de6e1251f0e2e09f39e6498dbec1db7bf9826ebedd167b`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/File3DToSplat.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/File3DToSplat)

[Объединить вершины](https://docs.comfy.org/ru/built-in-nodes/WeldVertices)[Получить количество сплатов](https://docs.comfy.org/ru/built-in-nodes/GetSplatCount)
