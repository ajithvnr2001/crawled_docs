---
url: https://docs.comfy.org/ru/custom-nodes/js/javascript_commands_keybindings/
title: API \u043a\u043e\u043c\u0430\u043d\u0434 \u0438 \u0433\u043e\u0440\u044f\u0447\u0438\u0445 \u043a\u043b\u0430\u0432\u0438\u0448 ComfyUI - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-03T08:48:25.807344+00:00
---

# API команд и горячих клавиш ComfyUI - ComfyUI

> Source: https://docs.comfy.org/ru/custom-nodes/js/javascript_commands_keybindings/

## На этой странице

Наверх

  * Базовое использование
  * Конфигурация команд
  * Настройка привязок клавиш
    * Специальные клавиши
  * Примеры команд
  * Примеры привязок клавиш
  * Примечания и ограничения



JavaScript (UI)

# API команд и горячих клавиш ComfyUI

Копировать страницуКопировать страницу

Регистрируйте в расширении ComfyUI пользовательские команды и горячие клавиши: синтаксис привязок, специальные клавиши, примеры команд и известные ограничения.

Копировать страницуКопировать страницу

API команд и горячих клавиш позволяет расширениям регистрировать пользовательские команды и связывать их с горячими клавишами. Это позволяет пользователям быстро запускать действия без использования мыши.

## Базовое использование
    
    
    app.registerExtension({
      name: "MyExtension",
      // регистрируем команды
      commands: [
        {
          id: "myCommand",
          label: "My Command",
          function: () => {
            console.log("Command executed!");
          }
        }
      ],
      // связываем сочетания клавиш с командами
      keybindings: [
        {
          combo: { key: "k", ctrl: true },
          commandId: "myCommand"
        }
      ]
    });
    

## Конфигурация команд

Каждая команда требует `id`, `label` и `function`:
    
    
    {
      id: string,              // уникальный идентификатор команды
      label: string,           // отображаемое имя команды
      function: () => void     // функция, выполняемая при срабатывании команды
    }
    

## Настройка привязок клавиш

Каждая привязка клавиш требует `combo` и `commandId`:
    
    
    {
      combo: {                 // Комбинация клавиш
        key: string,           // Основная клавиша (один символ или специальная клавиша)
        ctrl?: boolean,        // Требовать клавишу Ctrl (необязательно)
        shift?: boolean,       // Требовать клавишу Shift (необязательно)
        alt?: boolean,         // Требовать клавишу Alt (необязательно)
        meta?: boolean         // Требовать клавишу Meta/Command (необязательно)
      },
      commandId: string        // ID команды для запуска
    }
    

### Специальные клавиши

Для несимвольных клавиш используйте одно из следующих значений:

  * Стрелки: `"ArrowUp"`, `"ArrowDown"`, `"ArrowLeft"`, `"ArrowRight"`
  * Функциональные клавиши: `"F1"` … `"F12"`
  * Другие специальные клавиши: `"Escape"`, `"Tab"`, `"Enter"`, `"Backspace"`, `"Delete"`, `"Home"`, `"End"`, `"PageUp"`, `"PageDown"`



## Примеры команд
    
    
    app.registerExtension({
      name: "CommandExamples",
      commands: [
        {
          id: "runWorkflow",
          label: "Run Workflow",
          function: () => {
            app.queuePrompt();
          }
        },
        {
          id: "clearWorkflow",
          label: "Clear Workflow",
          function: () => {
            if (confirm("Clear the workflow?")) {
              app.graph.clear();
            }
          }
        },
        {
          id: "saveWorkflow",
          label: "Save Workflow",
          function: () => {
            app.graphToPrompt().then(workflow => {
              const blob = new Blob([JSON.stringify(workflow)], {type: "application/json"});
              const url = URL.createObjectURL(blob);
              const a = document.createElement("a");
              a.href = url;
              a.download = "workflow.json";
              a.click();
              URL.revokeObjectURL(url);
            });
          }
        }
      ]
    });
    

## Примеры привязок клавиш
    
    
    app.registerExtension({
      name: "KeybindingExamples",
      commands: [
        /* команды определены выше */
      ],
      keybindings: [
        // Ctrl+R для запуска рабочего процесса
        {
          combo: { key: "r", ctrl: true },
          commandId: "runWorkflow"
        },
        // Ctrl+Shift+C для очистки рабочего процесса
        {
          combo: { key: "c", ctrl: true, shift: true },
          commandId: "clearWorkflow"
        },
        // Ctrl+S для сохранения рабочего процесса
        {
          combo: { key: "s", ctrl: true },
          commandId: "saveWorkflow"
        },
        // F5 для запуска рабочего процесса (альтернатива)
        {
          combo: { key: "F5" },
          commandId: "runWorkflow"
        }
      ]
    });
    

## Примечания и ограничения

  * Расширения не могут переопределять горячие клавиши, заданные в ядре ComfyUI. Проверьте основные горячие клавиши в этих исходных файлах:
    * [Основные команды](https://github.com/Comfy-Org/ComfyUI_frontend/blob/e76e9ec61a068fd2d89797762f08ee551e6d84a0/src/composables/useCoreCommands.ts)
    * [Основные команды меню](https://github.com/Comfy-Org/ComfyUI_frontend/blob/e76e9ec61a068fd2d89797762f08ee551e6d84a0/src/constants/coreMenuCommands.ts)
    * [Основные горячие клавиши](https://github.com/Comfy-Org/ComfyUI_frontend/blob/e76e9ec61a068fd2d89797762f08ee551e6d84a0/src/constants/coreKeybindings.ts)
    * [Зарезервированные сочетания клавиш](https://github.com/Comfy-Org/ComfyUI_frontend/blob/e76e9ec61a068fd2d89797762f08ee551e6d84a0/src/constants/reservedKeyCombos.ts)
  * Некоторые сочетания клавиш зарезервированы браузером (например, Ctrl+F для поиска) и не могут быть переопределены.
  * Если несколько расширений регистрируют одну и ту же привязку клавиш, поведение не определено.



Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/custom-nodes/js/javascript_commands_keybindings.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/custom-nodes/js/javascript_commands_keybindings)

[Selection Toolbox](https://docs.comfy.org/ru/custom-nodes/js/javascript_selection_toolbox)[API меню верхней панели](https://docs.comfy.org/ru/custom-nodes/js/javascript_topbar_menu)
