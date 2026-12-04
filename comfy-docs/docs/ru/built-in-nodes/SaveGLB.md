---
url: https://docs.comfy.org/ru/built-in-nodes/SaveGLB/
title: SaveGLB - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:47:03.199272+00:00
---

# SaveGLB - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/SaveGLB/

3d

# SaveGLB - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Узел SaveGLB сохраняет данные 3D-сетки или входные 3D-файлы в выходной каталог.

Копировать страницуКопировать страницу

Узел SaveGLB сохраняет данные 3D-сетки или входные 3D-файлы в выходной каталог. Он принимает данные сетки и распространённые форматы 3D-файлов (GLB, GLTF, OBJ, FBX, STL, USDZ, PLY, SPLAT, SPZ, KSPLAT) и экспортирует их с указанным префиксом имени файла. Входные данные сетки записываются в виде файлов GLB (по одному на элемент пакета), а входные 3D-файлы сохраняются в исходном формате.

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`сетка`| Сетка или 3D-файл для сохранения| MESH or FILE3D| Да| Mesh data  
GLB  
GLTF  
OBJ  
FBX  
STL  
USDZ  
PLY  
SPLAT  
SPZ  
KSPLAT  
Any splat format  
Any point cloud format  
Any 3D file format  
`префикс_имени_файла`| Префикс для имени выходного файла (по умолчанию: “3d/ComfyUI”). Префикс может содержать путь к вложенной папке, поэтому по умолчанию файлы сохраняются во вложенной папке “3d” выходного каталога| STRING| Нет| -  
  
Примечание: Если входной параметр `mesh` является 3D-файлом, узел сохраняет его с исходным расширением формата (если у файла нет формата, используется GLB). Если это данные сетки, каждый элемент пакета сохраняется как отдельный файл `.glb`; пустые элементы (без вершин или граней) пропускаются с предупреждением. Имена выходных файлов следуют шаблону `{filename_prefix}_{counter:05}_.{ext}` с увеличивающимся счётчиком. Метаданные рабочего процесса (prompt и дополнительная информация PNG) встраиваются в сохраняемые файлы, если метаданные включены.

## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`ui`| Отображает сохранённые 3D-файлы в пользовательском интерфейсе с информацией об имени файла, вложенной папке и типе| UI  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/SaveGLB/ru.md)

* * *

**Source fingerprint (SHA-256):** `366b56c4fd6e3c2f7783222990792a982857b3419a2becfa27ddfa37853bb22c`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/SaveGLB.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/SaveGLB)

[Сохранить Splat](https://docs.comfy.org/ru/built-in-nodes/SaveGaussianSplat)[Сохранить облако точек](https://docs.comfy.org/ru/built-in-nodes/SavePointCloud)
