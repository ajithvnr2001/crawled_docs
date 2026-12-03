---
url: https://docs.comfy.org/ru/custom-nodes/js/javascript_overview/
title: \u0420\u0430\u0441\u0448\u0438\u0440\u0435\u043d\u0438\u044f JavaScript \u0434\u043b\u044f \u0432\u0435\u0431-\u043a\u043b\u0438\u0435\u043d\u0442\u0430 ComfyUI - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-03T08:48:26.405063+00:00
---

# Расширения JavaScript для веб-клиента ComfyUI - ComfyUI

> Source: https://docs.comfy.org/ru/custom-nodes/js/javascript_overview/

## На этой странице

Наверх

  * Расширение клиента Comfy
    * Экспорт WEB_DIRECTORY
    * Включение файлов .js
    * Регистрация расширения



JavaScript (UI)

# Расширения JavaScript для веб-клиента ComfyUI

Копировать страницуКопировать страницу

Расширьте веб-клиент ComfyUI расширениями JavaScript: экспорт WEB_DIRECTORY, файлы .js и регистрация хуков через app.registerExtension.

Копировать страницуКопировать страницу

## Расширение клиента Comfy

Comfy можно модифицировать с помощью механизма расширений. Чтобы добавить расширение, необходимо:

  * Экспортировать `WEB_DIRECTORY` из вашего Python-модуля,
  * Поместить один или несколько файлов `.js` в этот каталог,
  * Использовать `app.registerExtension` для регистрации расширения.

Эти три шага описаны ниже. Когда вы узнаете, как добавить расширение, просмотрите доступные [хуки](https://docs.comfy.org/ru/custom-nodes/js/javascript_hooks), чтобы ваш код вызывался, описание различных [объектов Comfy](https://docs.comfy.org/ru/custom-nodes/js/javascript_objects_and_hijacking), которые могут вам понадобиться, или сразу перейдите к [примерам фрагментов кода](https://docs.comfy.org/ru/custom-nodes/js/javascript_examples).

### Экспорт `WEB_DIRECTORY`

Веб-клиент Comfy можно расширить, создав подкаталог в каталоге вашего пользовательского узла, обычно называемый `js`, и экспортировав `WEB_DIRECTORY`, поэтому ваш `__init_.py` будет содержать примерно следующее:
    
    
    WEB_DIRECTORY = "./js"
    __all__ = ["NODE_CLASS_MAPPINGS", "NODE_DISPLAY_NAME_MAPPINGS", "WEB_DIRECTORY"]
    

### Включение файлов `.js`

Все файлы JavaScript `.js` будут загружены браузером при загрузке веб-страницы Comfy. Вам не нужно указывать файл, в котором находится ваше расширение.

_Только_ файлы `.js` будут добавлены на веб-страницу. К другим ресурсам (например, файлам `.css`) можно получить доступ по пути `extensions/custom_node_subfolder/the_file.css` и добавить их программно.

Этот путь _не_ включает имя подпапки. Значение `WEB_DIRECTORY` вставляется сервером.

### Регистрация расширения

Базовая структура расширения следующая: импортировать основной объект `app` Comfy и вызвать `app.registerExtension`, передав словарь, содержащий уникальное `name` и одну или несколько функций, которые будут вызываться хуками в коде Comfy. Полное, тривиальное и раздражающее расширение может выглядеть так:
    
    
    import { app } from "../../scripts/app.js";
    app.registerExtension({ 
    	name: "a.unique.name.for.a.useless.extension",
    	async setup() { 
    		alert("Setup complete!")
    	},
    })
    

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/custom-nodes/js/javascript_overview.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/custom-nodes/js/javascript_overview)

[Модель выполнения](https://docs.comfy.org/ru/development/comfyui-server/execution_model_inversion_guide)[Хуки](https://docs.comfy.org/ru/custom-nodes/js/javascript_hooks)
