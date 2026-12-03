---
url: https://docs.comfy.org/ru/tutorials/utility/moge/
title: MoGe \u0432 ComfyUI: \u0433\u043b\u0443\u0431\u0438\u043d\u0430, \u043a\u0430\u0440\u0442\u044b \u0442\u043e\u0447\u0435\u043a \u0438 \u0440\u0430\u0431\u043e\u0447\u0438\u0435 \u043f\u0440\u043e\u0446\u0435\u0441\u0441\u044b \u0441 3D-\u0441\u0435\u0442\u043a\u0430\u043c\u0438 - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-03T08:49:42.512932+00:00
---

# MoGe в ComfyUI: глубина, карты точек и рабочие процессы с 3D-сетками - ComfyUI

> Source: https://docs.comfy.org/ru/tutorials/utility/moge/

## На этой странице

Наверх

  * Введение в ComfyUI MoGe
  * Установить модель
  * Примеры рабочих процессов
    * MoGe: оценка глубины
    * 1.1 Шаги запуска
    * MoGe: оценка перспективной геометрии
    * 2.1 Шаги запуска
    * Moge: панорама в сетку
    * 3.1 Шаги запуска
    * MoGe 3: оценка геометрии
    * 4.1 Шаги запуска
  * Ресурсы сообщества



Глубина и 3D

# MoGe в ComfyUI: глубина, карты точек и рабочие процессы с 3D-сетками

Копировать страницуКопировать страницу

Используйте MoGe в ComfyUI для оценки монокулярной геометрии: метрическая глубина и карты точек, карты нормалей и сетка из одного изображения.

Копировать страницуКопировать страницу

# Введение в ComfyUI MoGe

[MoGe](https://github.com/microsoft/MoGe) (CVPR 2025, Microsoft Research) представляет собой мощную модель для восстановления 3D-геометрии по монокулярным изображениям произвольных сцен. Она оценивает метрические карты точек, метрические карты глубины, карты нормалей и угол обзора камеры: всё за один прямой проход. Ключевые возможности:

  * **Точная оценка 3D-геометрии** : карты точек, карты глубины и карты нормалей из одного изображения: одна модель, один прямой проход
  * **Метрический масштаб** (MoGe-2, MoGe-3): карты точек и карты глубины в реальном масштабе
  * **Гибкая поддержка разрешения** : работает с различными разрешениями и соотношениями сторон (от 2:1 до 1:2)
  * **Быстрый вывод** : ~60 мс на изображение на A100 / RTX 3090 (FP16, ViT-L)
  * **Генерация сетки** как для перспективных, так и для панорамных изображений

ComfyUI поставляется с чекпойнтами для трёх версий MoGe:

Файл| Версия| Метрический масштаб| Карты нормалей| Параметры  
---|---|---|---|---  
`moge_1_vitl_fp16`| **MoGe-1**|  -| -| 314M  
`moge_2_vitl_normal_fp16`| **MoGe-2**|  ✅| ✅| 331M  
`moge_3_vitl_fp16`| **MoGe-3**|  ✅| ✅| 370M  
`moge_3_vitg_fp16`| **MoGe-3**|  ✅| ✅| 1.25B  
  
> MoGe-2 добавляет метрический масштаб и высококачественную оценку карт нормалей с более резкими визуальными деталями и меньшей задержкой вывода. **MoGe-2 с нормалями (`moge_2_vitl_normal_fp16`) является рекомендуемым чекпойнтом.** MoGe-3 сохраняет архитектуру MoGe-2 и добавляет этап самоуправляемого разреженного объёмного уточнения (self-guided sparse volumetric refinement), что значительно улучшает мелкодетализированную геометрию карт точек. Он поставляется как чекпойнт ViT-L (`moge_3_vitl_fp16`) и более крупный чекпойнт ViT-g (`moge_3_vitg_fp16`).

  * Локальные пользователи

  * Пользователи Cloud




Убедитесь, что ваш ComfyUI обновлён.

  * [Скачать ComfyUI](https://www.comfy.org/download)
  * [Руководство по обновлению](https://docs.comfy.org/ru/installation/update_comfyui)

Рабочие процессы из этого руководства можно найти в [шаблонах рабочих процессов](https://docs.comfy.org/ru/interface/features/template). Если вы не можете найти их в шаблонах, возможно, ваш ComfyUI устарел.Если при загрузке рабочего процесса отсутствуют узлы, возможные причины:

  1. Вы используете не последнюю версию ComfyUI (ночную версию)
  2. Некоторые узлы не удалось импортировать при запуске



  * [Cloud](https://cloud.comfy.org) обновляется ПОСЛЕ выпуска стабильной версии ComfyUI.

Поэтому, если в этом документе отсутствует какой-либо встроенный узел, это может быть связано с тем, что новые встроенные узлы ещё не выпущены в последней стабильной версии. Пожалуйста, дождитесь следующего стабильного релиза.

ComfyUI теперь нативно поддерживает узлы MoGe. Перед началом убедитесь, что вы обновили [ComfyUI](https://github.com/Comfy-Org/ComfyUI) до последней версии.Сгенерированные модели в формате `.glb` будут сохранены в папку `ComfyUI/output/mesh`.

## Установить модель

Скачайте чекпойнт(ы) MoGe и сохраните их в соответствующую папку ComfyUI:

  * **MoGe-2 (рекомендуется)** : [moge_2_vitl_normal_fp16.safetensors](https://huggingface.co/Comfy-Org/MoGe/blob/main/geometry_estimation/moge_2_vitl_normal_fp16.safetensors)
  * **MoGe-1 (базовый)** : [moge_1_vitl_fp16.safetensors](https://huggingface.co/Comfy-Org/MoGe/blob/main/geometry_estimation/moge_1_vitl_fp16.safetensors)
  * **MoGe-3 (максимальная детализация)** : [moge_3_vitg_fp16.safetensors](https://huggingface.co/Comfy-Org/MoGe/blob/main/geometry_estimation/moge_3_vitg_fp16.safetensors) (1.25B) или [moge_3_vitl_fp16.safetensors](https://huggingface.co/Comfy-Org/MoGe/blob/main/geometry_estimation/moge_3_vitl_fp16.safetensors) (370M)


    
    
    ComfyUI/
    ├── models/
    │   ├── geometry_estimation/
    │   │   ├── moge_2_vitl_normal_fp16.safetensors
    │   │   ├── moge_1_vitl_fp16.safetensors
    │   │   ├── moge_3_vitg_fp16.safetensors
    │   │   └── moge_3_vitl_fp16.safetensors
    

Только для чекпойнтов MoGe-3: узлы `Run MoGe Inference` и `Run MoGe Panorama Inference` предоставляют расширенный элемент управления `refine_steps` (от 0 до 8, по умолчанию 3), который выполняет разреженные объёмные проходы уточнения по предсказанной глубине. `0` отключает уточнение, а большее число проходов повышает резкость мелких деталей и рёбер при примерно линейных затратах. Чекпойнты MoGe-1 и MoGe-2 игнорируют этот параметр.

## Примеры рабочих процессов

### MoGe: оценка глубины

Загрузите одно RGB-изображение и создайте цветной предпросмотр глубины и необработанную карту глубины. ![Превью рабочего процесса оценки глубины MoGe](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/utility_moge_depth_estimation-1.webp)

## Запустить в Comfy Cloud

Открыть в Comfy Cloud

## Скачать рабочий процесс

Скачайте JSON или найдите “MoGe: Depth Estimation” в Библиотеке шаблонов

**Входные материалы** Загрузите этот файл в соответствующий узел `LoadImage`:

## alien_world.png

узел `LoadImage` 9 · `alien_world.png`

### 1.1 Шаги запуска

  1. Убедитесь, что в узле `LoadMoGeModel` загружен чекпойнт MoGe.
  2. Загрузите изображение в узле `Load Image`.
  3. Нажмите `Queue` или используйте `Ctrl(cmd) + Enter`, чтобы запустить рабочий процесс.
  4. Рабочий процесс выводит цветной предпросмотр глубины, исходный предпросмотр глубины и маску.



### MoGe: оценка перспективной геометрии

Загрузите изображение, чтобы оценить его перспективную геометрию. Генерируйте 3D-карту глубины и нормали поверхности из входных данных, затем преобразуйте результат в текстурированную GLB-сетку. ![Предпросмотр рабочего процесса MoGe: перспектива в сетку](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/3d_moge_perspective_to_mesh-1.webp)

## Запустить в Comfy Cloud

Открыть в Comfy Cloud

## Скачать рабочий процесс

Скачайте JSON или найдите “MoGe: Perspective Geometry Estimation” в библиотеке шаблонов

**Входные материалы** Загрузите этот файл в соответствующий узел `LoadImage`:

## modern_living_room.png

Узел `LoadImage` 9 · `modern_living_room.png`

![Входное изображение](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/input/modern_living_room.png)

Это **монокулярная оценка геометрии** : перекрытые области и обратные стороны объектов будут отсутствовать или окажутся фрагментированными. Подход полезен для быстрого прототипирования сцены, получения референсной геометрии или визуализации глубины и нормалей в виде сетки, но он не заменяет многовидовую 3D-реконструкцию.

### 2.1 Шаги запуска

  1. Убедитесь, что в узле `LoadMoGeModel` загружен чекпойнт MoGe
  2. Загрузите фотографию в перспективе в узле `Load Image`
  3. (Необязательно) Просмотрите предпросмотр нормалей OpenGL и DirectX
  4. Нажмите `Queue` или используйте `Ctrl(cmd) + Enter`, чтобы запустить



### Moge: панорама в сетку

Загрузите эквиректангулярную панораму 360° и создайте текстурированную GLB-сетку с цветами вершин. ![Предпросмотр рабочего процесса MoGe «панорама в меш»](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/3d_moge_panorama_to_mesh-1.webp)

## Запустить в Comfy Cloud

Открыть в Comfy Cloud

## Скачать рабочий процесс

Скачайте JSON или найдите “Moge: Panorama to Mesh” в Библиотеке шаблонов

**Входные материалы** Загрузите этот файл в соответствующий узел `LoadImage`:

## lego_street_panorama.png

Узел `LoadImage` 28 · `lego_street_panorama.png`

![Входная панорама](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/input/lego_street_panorama.png)

Рабочий процесс использует `MoGePanoramaInference`, чтобы разделить панораму на 12 перспективных видов, выполнить оценку монокулярной геометрии для каждого вида независимо, а затем объединить их в единую сетку.

### 3.1 Шаги запуска

  1. Убедитесь, что узел `LoadMoGeModel` загрузил один из чекпойнтов MoGe
  2. Загрузите панорамное изображение в равнопромежуточной проекции (equirectangular) в узле `Load Image`
  3. Нажмите `Queue` или используйте `Ctrl(cmd) + Enter`, чтобы запустить



### MoGe 3: оценка геометрии

Оценивайте мелкодетализированную геометрию по одному изображению с помощью MoGe 3. Чекпойнты MoGe-3 переносят грубую карту точек на разреженную воксельную оболочку и уточняют глубину с помощью лёгких разреженных 3D-свёрток, что сохраняет тонкие структуры и разрывы глубины, которые размывают декодеры в пространстве изображения. ![Предпросмотр рабочего процесса оценки геометрии MoGe 3](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/utility_moge3_geometry_estimation-1.webp)

## Запустить в Comfy Cloud

Открыть в Comfy Cloud

## Скачать рабочий процесс

Скачать JSON или найдите “Geometry Estimation: MoGe 3” в Библиотеке шаблонов

**Входные материалы** Загрузите этот файл в соответствующий узел `LoadImage`:

## cosmic_suitcase.png

узел `LoadImage` 3 · `cosmic_suitcase.png`

### 4.1 Шаги запуска

  1. Убедитесь, что в подграфе `Geometry Estimation (MoGe 3)` выбран чекпойнт MoGe 3: шаблон поставляется с `moge_3_vitg_fp16.safetensors`, а `moge_3_vitl_fp16.safetensors` доступен в том же раскрывающемся списке
  2. Загрузите изображение в узле `Load Image`
  3. (Необязательно) Измените `output` на узле подграфа, чтобы отобразить другую карту: `mask` используется по умолчанию, другие варианты: `depth`, `depth_colored`, `normal_opengl` и `normal_directx`
  4. Нажмите `Queue` или используйте `Ctrl(cmd) + Enter`, чтобы запустить



* * *

## Ресурсы сообщества

  * [MoGe на GitHub (microsoft/MoGe)](https://github.com/microsoft/MoGe): научная статья и код
  * [Comfy-Org/MoGe](https://huggingface.co/Comfy-Org/MoGe): официальные веса модели для ComfyUI



Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/tutorials/utility/moge.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/tutorials/utility/moge)

[Depth Anything 3](https://docs.comfy.org/ru/tutorials/utility/depth-anything-3)[Интерполяция кадров](https://docs.comfy.org/ru/tutorials/utility/frame-interpolation)
