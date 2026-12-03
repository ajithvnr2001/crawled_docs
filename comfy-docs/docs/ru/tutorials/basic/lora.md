---
url: https://docs.comfy.org/ru/tutorials/basic/lora/
title: \u041c\u043e\u0434\u0435\u043b\u0438 LoRA \u0432 ComfyUI: \u0443\u0441\u0442\u0430\u043d\u043e\u0432\u043a\u0430, \u0437\u0430\u0433\u0440\u0443\u0437\u043a\u0430 \u0438 \u043f\u0440\u0438\u043c\u0435\u043d\u0435\u043d\u0438\u0435 \u0441\u0442\u0438\u043b\u0435\u0439 - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-03T08:49:25.519041+00:00
---

# Модели LoRA в ComfyUI: установка, загрузка и применение стилей - ComfyUI

> Source: https://docs.comfy.org/ru/tutorials/basic/lora/

## На этой странице

Наверх

  * Установить необходимые модели
  * Файл рабочего процесса LoRA
  * Выполнить рабочий процесс по шагам
  * Введение в узел Load LoRA
    * Входы
    * Выходы
  * Попробовать самостоятельно



Базовые примеры

# Модели LoRA в ComfyUI: установка, загрузка и применение стилей

Копировать страницуКопировать страницу

Установите файл LoRA, загрузите его узлом Load LoRA и запустите рабочий процесс, который смешивает его стиль с базовым чекпойнтом.

Копировать страницуКопировать страницу

**LoRA (Low-Rank Adaptation)** — это эффективный метод дообучения больших генеративных моделей, таких как Stable Diffusion. Он добавляет в предварительно обученную модель обучаемые матрицы низкого ранга, изменяя лишь часть параметров вместо полного переобучения модели, что позволяет добиться оптимизации под конкретные задачи при меньших вычислительных затратах. По сравнению с базовыми моделями, такими как SD1.5, модели LoRA меньше по размеру и проще в обучении. ![Сравнение модели LoRA и базовой модели](https://mintcdn.com/dripart/OltlUSVBSNcJsDMs/images/tutorial/basic/lora/compare.png?fit=max&auto=format&n=OltlUSVBSNcJsDMs&q=85&s=742213e2c13c5be487ea3e9827630e5a) На изображении выше сравнивается генерация с одними и теми же параметрами при использовании [dreamshaper_8](https://civitai.com/models/4384?modelVersionId=128713) напрямую и при использовании модели LoRA [blindbox_V1Mix](https://civitai.com/models/25995/blindbox). Как видите, с помощью модели LoRA можно генерировать изображения в разных стилях, не изменяя базовую модель. Мы покажем, как использовать модель LoRA. Все варианты LoRA: Lycoris, loha, lokr, locon и т. д. — применяются одинаково. В этом примере мы научимся загружать и использовать модель LoRA в [ComfyUI](https://github.com/Comfy-Org/ComfyUI), рассмотрев следующие темы:

  1. Установка модели LoRA
  2. Генерация изображений с помощью модели LoRA
  3. Краткое знакомство с узлом `Load LoRA`



## Установить необходимые модели

Скачайте файл [dreamshaper_8.safetensors](https://civitai.com/api/download/models/128713?type=Model&format=SafeTensor&size=pruned&fp=fp16) и поместите его в папку `ComfyUI/models/checkpoints`. Скачайте файл [blindbox_V1Mix.safetensors](https://civitai.com/api/download/models/32988?type=Model&format=SafeTensor&size=full&fp=fp16) и поместите его в папку `ComfyUI/models/loras`.

## Файл рабочего процесса LoRA

Скачайте изображение ниже и **перетащите его в ComfyUI** , чтобы загрузить рабочий процесс. ![ComfyUI Workflow - LoRA](https://mintcdn.com/dripart/OltlUSVBSNcJsDMs/images/tutorial/basic/lora/lora.png?fit=max&auto=format&n=OltlUSVBSNcJsDMs&q=85&s=5f67dbeed58fd00da65100432c06edc7)

Изображения, содержащие JSON рабочего процесса в метаданных, можно напрямую перетащить в ComfyUI или загрузить через меню `Workflows` -> `Open (ctrl+o)`.

## Выполнить рабочий процесс по шагам

Следуйте шагам на схеме ниже, чтобы убедиться, что рабочий процесс выполняется корректно. ![ComfyUI Workflow - LoRA Flow Diagram](https://raw.githubusercontent.com/Comfy-Org/example_workflows/refs/heads/main/lora.png)

  1. Убедитесь, что `Load Checkpoint` загружает `dreamshaper_8.safetensors`
  2. Убедитесь, что `Load LoRA` загружает `blindbox_V1Mix.safetensors`
  3. Нажмите кнопку `Queue` или используйте сочетание клавиш `Ctrl(cmd) + Enter`, чтобы сгенерировать изображение



## Введение в узел Load LoRA

![Узел Load LoRA](https://mintcdn.com/dripart/Rig0_LOInmwVbVSB/images/comfy_core/loaders/load_lora.jpg?fit=max&auto=format&n=Rig0_LOInmwVbVSB&q=85&s=86dd2ba28327b5c6c182a9fb4f4404bb) ComfyUI обнаруживает модели в папке `ComfyUI\models\loras`, и их можно загрузить с помощью этого узла.

### Входы

Название параметра| Назначение  
---|---  
`model`| Подключение к базовой модели  
`clip`| Подключение к модели CLIP  
`lora_name`| Выбор модели LoRA для загрузки и использования  
`strength_model`| Определяет, насколько сильно LoRA влияет на веса модели. Чем выше значение, тем сильнее стиль LoRA  
`strength_clip`| Определяет, насколько сильно LoRA влияет на текстовые embedding-векторы CLIP  
  
### Выходы

Название параметра| Назначение  
---|---  
`model`| Выводит модель с применёнными корректировками LoRA  
`clip`| Выводит модель CLIP с применёнными корректировками LoRA  
  
Этот узел поддерживает цепочное подключение: несколько узлов `Load LoRA` можно соединить последовательно, чтобы применить несколько моделей LoRA. Подробнее см. в разделе [Пример использования нескольких LoRA в ComfyUI](https://docs.comfy.org/ru/tutorials/basic/multiple-loras). ![Цепочное подключение узлов LoRA](https://mintcdn.com/dripart/OltlUSVBSNcJsDMs/images/tutorial/basic/lora/chain_link.png?fit=max&auto=format&n=OltlUSVBSNcJsDMs&q=85&s=905ee3b2883bf67bd986989f57f62caf)

## Попробовать самостоятельно

  1. Попробуйте изменить промпт или настроить различные параметры узла `Load LoRA`, например `strength_model`, чтобы увидеть изменения в сгенерированных изображениях и лучше познакомиться с узлом `Load LoRA`.
  2. Перейдите на [CivitAI](https://civitai.com/models), чтобы скачать другие виды моделей LoRA и попробовать их использовать.



Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/tutorials/basic/lora.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/tutorials/basic/lora)

[Увеличение](https://docs.comfy.org/ru/tutorials/basic/upscale)[Несколько LoRA](https://docs.comfy.org/ru/tutorials/basic/multiple-loras)
