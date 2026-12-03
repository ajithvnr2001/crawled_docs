---
url: https://docs.comfy.org/ru/custom-nodes/js/javascript_topbar_menu/
title: API \u043c\u0435\u043d\u044e \u0432\u0435\u0440\u0445\u043d\u0435\u0439 \u043f\u0430\u043d\u0435\u043b\u0438 ComfyUI - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-03T08:48:26.474427+00:00
---

# API меню верхней панели ComfyUI - ComfyUI

> Source: https://docs.comfy.org/ru/custom-nodes/js/javascript_topbar_menu/

## На этой странице

Наверх

  * Базовое использование
  * Конфигурация команд
  * Настройка меню
  * Примеры меню
    * Добавление в существующие меню
    * Создание структуры подменю
    * Добавление команды в несколько меню



JavaScript (UI)

# API меню верхней панели ComfyUI

Копировать страницуКопировать страницу

Добавляйте команды в меню верхней панели ComfyUI: в существующие меню, подменю и сразу в несколько мест.

Копировать страницуКопировать страницу

API меню верхней панели позволяет расширениям добавлять пользовательские пункты меню в верхнюю панель меню ComfyUI. Это полезно для предоставления доступа к расширенным функциям или реже используемым командам.

## Базовое использование
    
    
    app.registerExtension({
      name: "MyExtension",
      // Определить команды
      commands: [
        { 
          id: "myCommand", 
          label: "My Command", 
          function: () => { alert("Command executed!"); } 
        }
      ],
      // Добавить команды в меню
      menuCommands: [
        { 
          path: ["Extensions", "My Extension"], 
          commands: ["myCommand"] 
        }
      ]
    });
    

Определения команд следуют тому же шаблону, что и в [API команд и горячих клавиш](https://docs.comfy.org/ru/custom-nodes/js/javascript_commands_keybindings). Дополнительную информацию об определении команд см. на этой странице.

## Конфигурация команд

Для каждой команды требуются `id`, `label` и `function`:
    
    
    {
      id: string,              // уникальный идентификатор команды
      label: string,           // отображаемое имя команды
      function: () => void     // функция, выполняемая при срабатывании команды
    }
    

## Настройка меню

Массив `menuCommands` определяет, где размещать команды в структуре меню:
    
    
    {
      path: string[],          // Массив, представляющий иерархию меню
      commands: string[]       // Массив идентификаторов команд для добавления в это место
    }
    

Массив `path` задаёт иерархию меню. Например, `["File", "Export"]` добавит команды в подменю “Export” меню “File”.

## Примеры меню

### Добавление в существующие меню
    
    
    app.registerExtension({
      name: "MenuExamples",
      commands: [
        { 
          id: "saveAsImage", 
          label: "Save as Image", 
          function: () => { 
            // Код для сохранения холста как изображения
          } 
        },
        { 
          id: "exportWorkflow", 
          label: "Export Workflow", 
          function: () => { 
            // Код для экспорта рабочего процесса
          } 
        }
      ],
      menuCommands: [
        // Добавить в меню File
        { 
          path: ["File"], 
          commands: ["saveAsImage", "exportWorkflow"] 
        }
      ]
    });
    

### Создание структуры подменю
    
    
    app.registerExtension({
      name: "SubmenuExample",
      commands: [
        { 
          id: "option1", 
          label: "Option 1", 
          function: () => { console.log("Option 1"); } 
        },
        { 
          id: "option2", 
          label: "Option 2", 
          function: () => { console.log("Option 2"); } 
        },
        { 
          id: "suboption1", 
          label: "Sub-option 1", 
          function: () => { console.log("Sub-option 1"); } 
        }
      ],
      menuCommands: [
        // Создать вложенную структуру меню
        { 
          path: ["Extensions", "My Tools"], 
          commands: ["option1", "option2"] 
        },
        { 
          path: ["Extensions", "My Tools", "Advanced"], 
          commands: ["suboption1"] 
        }
      ]
    });
    

### Добавление команды в несколько меню

Вы можете добавить одну и ту же команду в несколько меню:
    
    
    app.registerExtension({
      name: "MultiLocationExample",
      commands: [
        { 
          id: "helpCommand", 
          label: "Get Help", 
          function: () => { window.open("https://docs.example.com", "_blank"); } 
        }
      ],
      menuCommands: [
        // Добавить в меню Help
        { 
          path: ["Help"], 
          commands: ["helpCommand"] 
        },
        // Также добавить в меню Extensions
        { 
          path: ["Extensions"], 
          commands: ["helpCommand"] 
        }
      ]
    });
    

Команды могут работать и с другими API ComfyUI, например с настройками. Подробнее об API настроек см. в документации [Settings API](https://docs.comfy.org/ru/custom-nodes/js/javascript_settings).

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/custom-nodes/js/javascript_topbar_menu.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/custom-nodes/js/javascript_topbar_menu)

[Команды и горячие клавиши](https://docs.comfy.org/ru/custom-nodes/js/javascript_commands_keybindings)[Подграфы](https://docs.comfy.org/ru/custom-nodes/js/subgraphs)
