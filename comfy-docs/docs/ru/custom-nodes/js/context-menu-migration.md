---
url: https://docs.comfy.org/ru/custom-nodes/js/context-menu-migration/
title: \u041c\u0438\u0433\u0440\u0430\u0446\u0438\u044f \u043d\u0430 API \u043a\u043e\u043d\u0442\u0435\u043a\u0441\u0442\u043d\u043e\u0433\u043e \u043c\u0435\u043d\u044e ComfyUI: \u043c\u0435\u043d\u044e \u0445\u043e\u043b\u0441\u0442\u0430 \u0438 \u0443\u0437\u043b\u043e\u0432 - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-03T08:48:25.464542+00:00
---

# Миграция на API контекстного меню ComfyUI: меню холста и узлов - ComfyUI

> Source: https://docs.comfy.org/ru/custom-nodes/js/context-menu-migration/

## На этой странице

Наверх

  * Перенос меню холста
    * Старый подход (устаревший)
    * Новый подход (рекомендуется)
    * Ключевые различия
  * Мигрировать меню узлов
    * Старый подход (устаревший)
    * Новый подход (рекомендуется)
    * Ключевые различия
  * Общие шаблоны
    * Условные пункты меню
    * Добавление разделителей
    * Создание подменю
    * Доступ к состоянию
  * Устранение неполадок
    * Как определить использование устаревшего API
    * Понимание предупреждений об устаревании
    * Проверка успешности миграции
    * Полный пример миграции
  * Дополнительные ресурсы



Руководства по миграции

# Миграция на API контекстного меню ComfyUI: меню холста и узлов

Копировать страницуКопировать страницу

Мигрируйте расширения ComfyUI с устаревшего monkey-patching на API контекстного меню: меню холста и узлов, условные пункты, подменю и советы по отладке.

Копировать страницуКопировать страницу

Это руководство поможет вам мигрировать с устаревшего подхода с monkey-patching на новый API расширений контекстного меню. Старый подход с monkey-patching `LGraphCanvas.prototype.getCanvasMenuOptions` и `nodeType.prototype.getExtraMenuOptions` устарел:

Если вы видите в консоли браузера предупреждения об устаревании, ваше расширение использует старый API и его следует мигрировать.

## Перенос меню холста

### Старый подход (устаревший)

Старый подход изменял прототип во время настройки расширения:
    
    
    import { app } from "../../scripts/app.js"
    
    app.registerExtension({
      name: "MyExtension",
      async setup() {
        // ❌ СТАРЫЙ ПОДХОД: монки-патчинг прототипа
        const original = LGraphCanvas.prototype.getCanvasMenuOptions
        LGraphCanvas.prototype.getCanvasMenuOptions = function() {
          const options = original.apply(this, arguments)
    
          options.push(null) // разделитель
          options.push({
            content: "My Custom Action",
            callback: () => {
              console.log("Action triggered")
            }
          })
    
          return options
        }
      }
    })
    

### Новый подход (рекомендуется)

Новый подход использует отдельный хук расширения:
    
    
    import { app } from "../../scripts/app.js"
    
    app.registerExtension({
      name: "MyExtension",
      // ✅ НОВЫЙ ПОДХОД: используйте хук getCanvasMenuItems
      getCanvasMenuItems(canvas) {
        return [
          null, // разделитель
          {
            content: "My Custom Action",
            callback: () => {
              console.log("Action triggered")
            }
          }
        ]
      }
    })
    

### Ключевые различия

Старый подход| Новый подход  
---|---  
Изменялся в `setup()`| Использует хук `getCanvasMenuItems()`  
Оборачивает существующую функцию| Возвращает пункты меню напрямую  
Изменяет массив `options`| Возвращает новый массив  
Доступ к холсту через `this`| Холст передаётся параметром  
  
## Мигрировать меню узлов

### Старый подход (устаревший)

Старый подход изменял прототип типа узла:
    
    
    import { app } from "../../scripts/app.js"
    
    app.registerExtension({
      name: "MyExtension",
      async beforeRegisterNodeDef(nodeType, nodeData, app) {
        if (nodeType.comfyClass === "KSampler") {
          // ❌ СТАРЫЙ ПОДХОД: Монки-патчинг прототипа узла
          const original = nodeType.prototype.getExtraMenuOptions
          nodeType.prototype.getExtraMenuOptions = function(canvas, options) {
            original?.apply(this, arguments)
    
            options.push({
              content: "Randomize Seed",
              callback: () => {
                const seedWidget = this.widgets.find(w => w.name === "seed")
                if (seedWidget) {
                  seedWidget.value = Math.floor(Math.random() * 1000000)
                }
              }
            })
          }
        }
      }
    })
    

### Новый подход (рекомендуется)

Новый подход использует отдельный хук расширения:
    
    
    import { app } from "../../scripts/app.js"
    
    app.registerExtension({
      name: "MyExtension",
      // ✅ НОВЫЙ ПОДХОД: Используйте хук getNodeMenuItems
      getNodeMenuItems(node) {
        const items = []
    
        // Добавляйте пункты только для определённых типов узлов
        if (node.comfyClass === "KSampler") {
          items.push({
            content: "Randomize Seed",
            callback: () => {
              const seedWidget = node.widgets.find(w => w.name === "seed")
              if (seedWidget) {
                seedWidget.value = Math.floor(Math.random() * 1000000)
              }
            }
          })
        }
    
        return items
      }
    })
    

### Ключевые различия

Старый подход| Новый подход  
---|---  
Изменялся в `beforeRegisterNodeDef()`| Использует хук `getNodeMenuItems()`  
Зависит от типа через проверку `if`| Зависит от типа через проверку `if` в хуке  
Изменяет массив `options`| Возвращает новый массив  
Узел доступен через `this`| Узел передаётся как параметр  
  
## Общие шаблоны

### Условные пункты меню

Оба подхода поддерживают условные элементы, но новый API чище:
    
    
    // ✅ НОВОЕ: чистая условная логика
    getCanvasMenuItems(canvas) {
      const items = []
    
      if (canvas.selectedItems.size > 0) {
        items.push({
          content: `Process ${canvas.selectedItems.size} Selected Nodes`,
          callback: () => {
            // обрабатываем узлы
          }
        })
      }
    
      return items
    }
    

### Добавление разделителей

Разделители добавляются одинаковым способом в обоих подходах:
    
    
    getCanvasMenuItems(canvas) {
      return [
        null, // разделитель (горизонтальная линия)
        {
          content: "My Action",
          callback: () => {}
        }
      ]
    }
    

### Создание подменю

Рекомендуемый способ создания подменю: использовать декларативное свойство `submenu`:
    
    
    getNodeMenuItems(node) {
      return [
        {
          content: "Advanced Options",
          submenu: {
            options: [
              { content: "Option 1", callback: () => {} },
              { content: "Option 2", callback: () => {} }
            ]
          }
        }
      ]
    }
    

Такой декларативный подход чище и соответствует шаблонам, используемым во всей кодовой базе ComfyUI.

Подход на основе колбэков с `has_submenu: true` и `new LiteGraph.ContextMenu()` тоже поддерживается, но для простоты поддержки предпочтительнее декларативное свойство `submenu`.

### Доступ к состоянию
    
    
    // ✅ НОВОЕ: доступ к состоянию стал понятнее
    getCanvasMenuItems(canvas) {
      // доступ к свойствам холста
      const selectedCount = canvas.selectedItems.size
      const graphMousePos = canvas.graph_mouse
    
      return [/* menu items */]
    }
    
    getNodeMenuItems(node) {
      // доступ к свойствам узла
      const nodeType = node.comfyClass
      const isDisabled = node.mode === 2
      const widgets = node.widgets
    
      return [/* menu items */]
    }
    

## Устранение неполадок

### Как определить использование устаревшего API

Ищите эти шаблоны в своём коде:
    
    
    // ❌ Signs of old API:
    LGraphCanvas.prototype.getCanvasMenuOptions = function() { /* ... */ }
    nodeType.prototype.getExtraMenuOptions = function() { /* ... */ }
    

### Понимание предупреждений об устаревании

Если вы видите это предупреждение в консоли:
    
    
    [DEPRECATED] Monkey-patching getCanvasMenuOptions is deprecated. (Extension: "MyExtension")
    Please use the new context menu API instead.
    See: https://docs.comfy.org/custom-nodes/js/context-menu-migration
    

Ваше расширение использует устаревший подход, и его следует мигрировать.

### Проверка успешности миграции

После миграции:

  1. Удалите все модификации прототипа из `setup()` и `beforeRegisterNodeDef()`
  2. Добавьте хуки `getCanvasMenuItems()` и/или `getNodeMenuItems()`
  3. Проверьте, что пункты вашего меню по-прежнему отображаются корректно
  4. Убедитесь, что в консоли не появляются предупреждения об устаревании



### Полный пример миграции

**До:**
    
    
    app.registerExtension({
      name: "MyExtension",
      async setup() {
        const original = LGraphCanvas.prototype.getCanvasMenuOptions
        LGraphCanvas.prototype.getCanvasMenuOptions = function() {
          const options = original.apply(this, arguments)
          options.push({ content: "Action", callback: () => {} })
          return options
        }
      },
      async beforeRegisterNodeDef(nodeType) {
        if (nodeType.comfyClass === "KSampler") {
          const original = nodeType.prototype.getExtraMenuOptions
          nodeType.prototype.getExtraMenuOptions = function(_, options) {
            original?.apply(this, arguments)
            options.push({ content: "Node Action", callback: () => {} })
          }
        }
      }
    })
    

**После:**
    
    
    app.registerExtension({
      name: "MyExtension",
      getCanvasMenuItems(canvas) {
        return [
          { content: "Action", callback: () => {} }
        ]
      },
      getNodeMenuItems(node) {
        if (node.comfyClass === "KSampler") {
          return [
            { content: "Node Action", callback: () => {} }
          ]
        }
        return []
      }
    })
    

## Дополнительные ресурсы

  * [Примеры с комментариями](https://docs.comfy.org/ru/custom-nodes/js/javascript_examples) — больше примеров использования нового API
  * [Хуки расширений](https://docs.comfy.org/ru/custom-nodes/js/javascript_hooks) — полный список доступных хуков расширений
  * [Команды и горячие клавиши](https://docs.comfy.org/ru/custom-nodes/js/javascript_commands_keybindings) — добавьте горячие клавиши для действий меню



Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/custom-nodes/js/context-menu-migration.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/custom-nodes/js/context-menu-migration)

[Миграция пользовательских узлов ComfyUI на V3: переход со схемы V1 на V3](https://docs.comfy.org/ru/custom-nodes/v3_migration)[Миграция идентификаторов узлов](https://docs.comfy.org/ru/custom-nodes/js/node-id-migration)
