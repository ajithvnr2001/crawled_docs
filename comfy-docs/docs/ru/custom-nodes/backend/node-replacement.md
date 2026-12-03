---
url: https://docs.comfy.org/ru/custom-nodes/backend/node-replacement/
title: \u0417\u0430\u043c\u0435\u043d\u0430 \u0443\u0437\u043b\u043e\u0432 ComfyUI: \u043c\u0438\u0433\u0440\u0430\u0446\u0438\u044f \u0443\u0441\u0442\u0430\u0440\u0435\u0432\u0448\u0438\u0445 \u0443\u0437\u043b\u043e\u0432 - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-03T08:48:24.368714+00:00
---

# Замена узлов ComfyUI: миграция устаревших узлов - ComfyUI

> Source: https://docs.comfy.org/ru/custom-nodes/backend/node-replacement/

## На этой странице

Наверх

  * Когда использовать
  * Где регистрировать замены
  * Полный пример
  * Основные примеры
    * Простое объединение узлов
    * Исправление опечатки
    * Переименование входов со значениями по умолчанию
    * Сопоставление входов Autogrow
  * Параметры NodeReplace
  * Сопоставление входов
  * Сопоставление выходов
  * Привязка идентификаторов виджетов
  * REST API
  * Поведение фронтенда



Руководства по миграции

# Замена узлов ComfyUI: миграция устаревших узлов

Копировать страницуКопировать страницу

Регистрируйте замены в пользовательском узле: интерфейс предложит обновление устаревших, переименованных или объединённых узлов и переназначит входы и выходы.

Копировать страницуКопировать страницу

API замены узлов позволяет разработчикам пользовательских узлов определять пути миграции от устаревших узлов к их новым аналогам. Когда вы обновляете или переименовываете узлы, пользователи могут автоматически обновлять свои рабочие процессы.

## Когда использовать

  * **Изменение имён классов узлов** : вы изменили имя класса узла (для изменения отображаемого имени используйте `DISPLAY_NAME`)
  * **Слияние узлов** : несколько узлов объединены в один (например, `Load3DAnimation` объединён в `Load3D`)
  * **Рефакторинг входов** : имена или типы входов изменились между версиями
  * **Исправление опечаток** : исправление имён узлов без нарушения работы существующих рабочих процессов



## Где регистрировать замены

Регистрируйте замены в хуке жизненного цикла `on_load` вашего расширения. Создайте отдельный файл (например, `node_replacements.py`) в вашем пакете пользовательских узлов:
    
    
    my_custom_nodes/
    ├── __init__.py
    ├── nodes.py
    └── node_replacements.py   # здесь регистрируются замены
    

## Полный пример

Вот полный пример, показывающий, как структурировать замены узлов в пакете пользовательских узлов:
    
    
    # node_replacements.py
    from comfy_api.latest import ComfyExtension, io, ComfyAPI
    
    api = ComfyAPI()
    
    
    async def register_my_replacements():
        """Register all node replacements for this package."""
        
        # простое переименование, входы менять не нужно
        await api.node_replacement.register(io.NodeReplace(
            new_node_id="MyNewNode",
            old_node_id="MyOldNode",
        ))
        
        # сложная замена с сопоставлением входов
        await api.node_replacement.register(io.NodeReplace(
            new_node_id="MyImprovedSampler",
            old_node_id="MyOldSampler",
            old_widget_ids=["steps", "cfg"],
            input_mapping=[
                {"new_id": "model", "old_id": "model"},
                {"new_id": "num_steps", "old_id": "steps"},
                {"new_id": "guidance", "old_id": "cfg"},
                {"new_id": "scheduler", "set_value": "normal"},  # новый вход со значением по умолчанию
            ],
            output_mapping=[
                {"new_idx": 0, "old_idx": 0},
            ],
        ))
    
    
    class MyExtension(ComfyExtension):
        async def on_load(self) -> None:
            await register_my_replacements()
    
        async def get_node_list(self) -> list[type[io.ComfyNode]]:
            return []  # узлы здесь не определяются, только замены
    
    
    async def comfy_entrypoint() -> MyExtension:
        return MyExtension()
    

## Основные примеры

Ядро ComfyUI использует замену узлов для миграции встроенных узлов. Вот реальные примеры из [`comfy_extras/nodes_replacements.py`](https://github.com/Comfy-Org/ComfyUI/blob/master/comfy_extras/nodes_replacements.py):

### Простое объединение узлов

Когда `Load3DAnimation` объединили с `Load3D`:
    
    
    await api.node_replacement.register(io.NodeReplace(
        new_node_id="Load3D",
        old_node_id="Load3DAnimation",
    ))
    

### Исправление опечатки

Исправление опечатки в `SDV_img2vid_Conditioning` → `SVD_img2vid_Conditioning`:
    
    
    await api.node_replacement.register(io.NodeReplace(
        new_node_id="SVD_img2vid_Conditioning",
        old_node_id="SDV_img2vid_Conditioning",
    ))
    

### Переименование входов со значениями по умолчанию

Замена `ImageScaleBy` на `ResizeImageMaskNode`:
    
    
    await api.node_replacement.register(io.NodeReplace(
        new_node_id="ResizeImageMaskNode",
        old_node_id="ImageScaleBy",
        old_widget_ids=["upscale_method", "scale_by"],
        input_mapping=[
            {"new_id": "input", "old_id": "image"},
            {"new_id": "resize_type", "set_value": "scale by multiplier"},
            {"new_id": "resize_type.multiplier", "old_id": "scale_by"},
            {"new_id": "scale_method", "old_id": "upscale_method"},
        ],
    ))
    

### Сопоставление входов Autogrow

Для узлов с Autogrow (динамические входы) используйте точечную запись:
    
    
    await api.node_replacement.register(io.NodeReplace(
        new_node_id="BatchImagesNode",
        old_node_id="ImageBatch",
        input_mapping=[
            {"new_id": "images.image0", "old_id": "image1"},
            {"new_id": "images.image1", "old_id": "image2"},
        ],
    ))
    

## Параметры NodeReplace

Параметр| Тип| Описание  
---|---|---  
`new_node_id`| str| Имя класса узла-замены  
`old_node_id`| str| Имя класса устаревшего узла  
`old_widget_ids`| list[str] | None| Упорядоченный список, сопоставляющий идентификаторы виджетов с их относительными индексами  
`input_mapping`| list | None| Способ сопоставления входов старого узла с новым  
`output_mapping`| list | None| Способ сопоставления выходов старого узла с новым  
  
## Сопоставление входов

Каждая запись сопоставления входов определяет, как вход переносится со старого узла на новый. **Сопоставление со старого входа:**
    
    
    {"new_id": "model", "old_id": "model"}
    

**Установка фиксированного значения:**
    
    
    {"new_id": "scheduler", "set_value": "normal"}
    

**Сопоставление динамических входов Autogrow (используйте точечную запись):**
    
    
    {"new_id": "images.image0", "old_id": "image1"}
    

## Сопоставление выходов

В сопоставлении выходов используются ссылки по индексу:
    
    
    {"new_idx": 0, "old_idx": 0}  # сопоставление первого выхода
    {"new_idx": 1, "old_idx": 0}  # старый выход 0 -> новый выход 1
    

## Привязка идентификаторов виджетов

Поле `old_widget_ids` сопоставляет идентификаторы виджетов с их позиционными индексами. Это нужно потому, что JSON рабочего процесса хранит значения виджетов по позиции, а не по идентификатору.
    
    
    old_widget_ids=["steps", "cfg", "sampler"]
    # Widget at index 0 = "steps"
    # Widget at index 1 = "cfg"
    # Widget at index 2 = "sampler"
    

## REST API

Получить все зарегистрированные замены:
    
    
    GET /api/node_replacements
    

**Ответ:**
    
    
    {
      "OldSamplerNode": [
        {
          "new_node_id": "NewSamplerNode",
          "old_node_id": "OldSamplerNode",
          "old_widget_ids": ["num_steps", "cfg_scale", "sampler_name"],
          "input_mapping": [
            {"new_id": "model", "old_id": "model"},
            {"new_id": "steps", "old_id": "num_steps"},
            {"new_id": "scheduler", "set_value": "normal"}
          ],
          "output_mapping": [
            {"new_idx": 0, "old_idx": 0}
          ]
        }
      ]
    }
    

## Поведение фронтенда

Когда рабочий процесс содержит устаревший узел, фронтенд:

  1. Запрашивает замены через `GET /api/node_replacements`
  2. Обнаруживает узлы, соответствующие `old_node_id`
  3. Предлагает пользователю обновить
  4. Автоматически применяет сопоставления входов и выходов
  5. Сохраняет соединения и значения виджетов

См. реализацию во фронтенде:

  * [PR с бизнес-логикой #8364](https://github.com/Comfy-Org/ComfyUI_frontend/pull/8364)
  * [PR с дополнительной логикой #8483](https://github.com/Comfy-Org/ComfyUI_frontend/pull/8483)
  * [PR с представлениями UI #8604](https://github.com/Comfy-Org/ComfyUI_frontend/pull/8604)



Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/custom-nodes/backend/node-replacement.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/custom-nodes/backend/node-replacement)

[Удаление PrimeVue](https://docs.comfy.org/ru/custom-nodes/js/primevue-removal-migration)[Документация узла](https://docs.comfy.org/ru/custom-nodes/help_page)
