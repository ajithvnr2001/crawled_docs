---
url: https://docs.comfy.org/ru/built-in-nodes/Get3DComponents/
title: \u041f\u043e\u043b\u0443\u0447\u0438\u0442\u044c 3D-\u043a\u043e\u043c\u043f\u043e\u043d\u0435\u043d\u0442\u044b - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:23.901509+00:00
---

# Получить 3D-компоненты - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/Get3DComponents/

3d

# Получить 3D-компоненты - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Get3DComponents разбирает файл 3D-модели (GLB, GLTF, OBJ или STL) в редактируемый меш, который можно использовать в узлах обработки меша, таких как decimate

Копировать страницуКопировать страницу

Get3DComponents разбирает файл 3D-модели (GLB, GLTF, OBJ или STL) в редактируемый меш, который можно использовать в узлах обработки меша, таких как decimate, remesh, UV unwrap и bake. Все узлы сцены и примитивы объединяются в один меш с применением их трансформаций, а текстуры и настройки материала берутся из первого материала. Он является парным узлом для MeshToFile3D.

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`model_3d`| Файл 3D-модели из Load 3D или другого 3D-узла. FBX/USDZ не поддерживаются — сначала преобразуйте в GLB.| File3DGLB  
File3DGLTF  
File3DOBJ  
File3DSTL  
File3DAny| Да| GLB  
GLTF  
OBJ  
STL  
  
Примечание: файлы FBX и USDZ не поддерживаются и вызывают ошибку; сначала преобразуйте их в GLB или GLTF. Если формат файла не удаётся распознать как GLB, GLTF, OBJ или STL, узел вызывает ошибку со списком поддерживаемых форматов. Если glTF-сцена не содержит треугольной геометрии или если файл содержит индексы граней, указывающие за пределы списка вершин (признак повреждённого файла), узел вызывает ошибку. Если 3D-файл содержит несколько материалов, сохраняются только текстуры и коэффициенты материала первого материала (в журнал записывается предупреждение). Все примитивы сцены объединяются в один меш с применением их трансформаций. Этот узел является экспериментальным.

## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`mesh`| Редактируемый меш, содержащий вершины, грани, UV-координаты, цвета вершин, нормали и тангенсы, а также информацию о материале, взятую из файла (текстура, metallic-roughness, карта нормалей, цвет эмиссии, флаг unlit, флаг occlusion-in-metallic-roughness и данные материала).| MESH  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/Get3DComponents/ru.md)

* * *

**Source fingerprint (SHA-256):** `f2cdc9767a50503988484f09d2b3d110caf086b8cd84f65034a4a1e17a94405e`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/Get3DComponents.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/Get3DComponents)

[Создать орбиту камеры](https://docs.comfy.org/ru/built-in-nodes/CreateCameraOrbit)[Загрузить 3D](https://docs.comfy.org/ru/built-in-nodes/Load3D)
