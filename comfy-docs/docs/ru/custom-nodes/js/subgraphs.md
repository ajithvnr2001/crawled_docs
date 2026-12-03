---
url: https://docs.comfy.org/ru/custom-nodes/js/subgraphs/
title: \u041f\u043e\u0434\u0433\u0440\u0430\u0444\u044b ComfyUI - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-03T08:48:27.795941+00:00
---

# Подграфы ComfyUI - ComfyUI

> Source: https://docs.comfy.org/ru/custom-nodes/js/subgraphs/

## На этой странице

Наверх

  * Обзор
  * Идентификаторы узлов
  * Обход узлов
    * Только текущий слой
    * Все узлы рекурсивно
  * Корневой и активный граф
  * События
    * События уровня подграфа
    * События уровня холста
    * Паттерн прослушивания
  * Продвижение виджета
  * Очистка
  * См. также



JavaScript (UI)

# Подграфы ComfyUI

Копировать страницуКопировать страницу

Работа с подграфами в расширениях ComfyUI: ID узлов, обход графа, события, продвижение виджетов и очистка.

Копировать страницуКопировать страницу

## Обзор

Подграфы позволяют пользователям объединять узлы в переиспользуемые вложенные компоненты. Каждый подграф представляет собой собственный `LGraph` с UUID. Руководство для пользователей см. в разделе [Подграфы](https://docs.comfy.org/ru/interface/features/subgraph).

## Идентификаторы узлов

ComfyUI использует три различных типа идентификаторов узлов. Использование неподходящего типа приводит к сбоям без сообщения об ошибке.

Тип| Формат| Для чего используется  
---|---|---  
`node.id`| `42` (число)| Локальный для своего уровня графа. `graph.getNodeById(id)`  
Execution ID| `"1:2:3"` (строка через двоеточие)| Сообщения о прогрессе бэкенда, `UNIQUE_ID`  
Locator ID| `"<uuid>:<localId>"` или `"<localId>"`| Состояние интерфейса: значки, ошибки, изображения  
  
Чтобы построить ID локатора узла из расширения:
    
    
    function getLocatorId(node) {
      const graphId = node.graph?.id
      return graphId ? `${graphId}:${node.id}` : String(node.id)
    }
    

## Обход узлов

### Только текущий слой
    
    
    for (const node of app.graph.nodes) {
      console.log(node.id, node.type)
    }
    

### Все узлы рекурсивно

Чтобы обойти вложенные подграфы, используйте рекурсивную вспомогательную функцию, которая вызывает колбэк для каждого узла:
    
    
    function walkGraph(graph, callback) {
      for (const node of graph.nodes ?? []) {
        callback(node, graph)
        if (node.subgraph) walkGraph(node.subgraph, callback)
      }
    }
    

Полный пример:
    
    
    import { app } from "../../scripts/app.js"
    
    function walkGraph(graph, callback) {
      for (const node of graph.nodes ?? []) {
        callback(node, graph)
        if (node.subgraph) walkGraph(node.subgraph, callback)
      }
    }
    
    app.registerExtension({
      name: "MyExtension.SubgraphWalker",
      async afterConfigureGraph() {
        walkGraph(app.graph, (node, graph) => {
          console.log(`[${graph.id ?? "root"}] node ${node.id}: ${node.type}`)
        })
      }
    })
    

## Корневой и активный граф

Что вы хотите сделать| Что использовать  
---|---  
Работать со всеми узлами рабочего процесса| `app.graph` (корень)  
Работать только с видимым слоем| `app.canvas?.graph`  
Получить доступ к конкретному подграфу| `someNode.subgraph`  
      
    
    // все узлы (включая вложенные подграфы)
    walkGraph(app.graph, (node) => { /* ... */ })
    
    // только узлы, которые пользователь видит сейчас
    for (const node of app.canvas?.graph?.nodes ?? []) { /* ... */ }
    

## События

### События уровня подграфа

Отправляется через `subgraph.events`:

Событие| Полезная нагрузка| Когда  
---|---|---  
`widget-promoted`| `{ widget, subgraphNode }`| Виджет повышен до родительского узла  
`widget-demoted`| `{ widget, subgraphNode }`| Виджет удалён из родительского узла  
`input-added`| `{ input }`| Добавлен входной слот  
`removing-input`| `{ input, index }`| Входной слот удаляется  
`output-added`| `{ output }`| Добавлен выходной слот  
`removing-output`| `{ output, index }`| Выходной слот удаляется  
`renaming-input`| `{ input, index, oldName, newName }`| Входной слот переименован  
`renaming-output`| `{ output, index, oldName, newName }`| Выходной слот переименован  
  
### События уровня холста

Отправляется на `app.canvas.canvas` (HTML-элемент canvas):

Событие| Полезная нагрузка| Когда  
---|---|---  
`subgraph-opened`| `{ subgraph, closingGraph, fromNode }`| Пользователь переходит в подграф  
`subgraph-converted`| `{ subgraphNode }`| Выделение преобразовано в подграф  
  
### Паттерн прослушивания
    
    
    import { app } from "../../scripts/app.js"
    
    app.registerExtension({
      name: "MyExtension.SubgraphEvents",
      async setup() {
        app.canvas.canvas.addEventListener("subgraph-opened", (e) => {
          const { subgraph, fromNode } = e.detail
          console.log(`Opened subgraph from node ${fromNode.id}`)
        })
      }
    })
    

## Продвижение виджета

Когда `SubgraphInput` подключается к виджету внутри подграфа, на родительском узле подграфа появляется копия этого виджета. Это вызывает событие `widget-promoted`. Удаление подключения вызывает событие `widget-demoted`.

Поведение продвижения виджетов всё ещё развивается и может измениться в будущих версиях.
    
    
    import { app } from "../../scripts/app.js"
    
    function walkGraph(graph, callback) {
      for (const node of graph.nodes ?? []) {
        callback(node, graph)
        if (node.subgraph) walkGraph(node.subgraph, callback)
      }
    }
    
    app.registerExtension({
      name: "MyExtension.WidgetPromotion",
      async afterConfigureGraph() {
        walkGraph(app.graph, (node) => {
          if (!node.subgraph) return
          if (node._promCleanup) node._promCleanup.abort()
          const controller = new AbortController()
          node._promCleanup = controller
          const { signal } = controller
    
          node.subgraph.events.addEventListener("widget-promoted", (e) => {
            console.log(`Widget "${e.detail.widget.name}" promoted`)
          }, { signal })
    
          node.subgraph.events.addEventListener("widget-demoted", (e) => {
            console.log(`Widget "${e.detail.widget.name}" demoted`)
          }, { signal })
    
          const origRemoved = node.onRemoved
          node.onRemoved = function () {
            controller.abort()
            origRemoved?.apply(this, arguments)
          }
        })
      }
    })
    

## Очистка

Используйте `AbortController`, чтобы очищать все обработчики событий при удалении узла.
    
    
    import { app } from "../../scripts/app.js"
    
    app.registerExtension({
      name: "MyExtension.Cleanup",
      async nodeCreated(node) {
        if (!node.subgraph) return
    
        const controller = new AbortController()
        const { signal } = controller
    
        node.subgraph.events.addEventListener("input-added", (e) => {
          console.log(`Input added: ${e.detail.input.name}`)
        }, { signal })
    
        node.subgraph.events.addEventListener("removing-input", (e) => {
          console.log(`Input removing: ${e.detail.input.name}`)
        }, { signal })
    
        const origRemoved = node.onRemoved
        node.onRemoved = function () {
          controller.abort()
          origRemoved?.apply(this, arguments)
        }
      }
    })
    

`onRemoved` может также срабатывать при преобразовании в подграф, а не только при удалении. Защитите логику очистки, если вам нужно сохранить состояние при перестройке.

## См. также

  * [Подграфы (руководство пользователя)](https://docs.comfy.org/ru/interface/features/subgraph)
  * [Хуки расширений](https://docs.comfy.org/ru/custom-nodes/js/javascript_hooks)



Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/custom-nodes/js/subgraphs.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/custom-nodes/js/subgraphs)

[API меню верхней панели](https://docs.comfy.org/ru/custom-nodes/js/javascript_topbar_menu)[API указателя холста](https://docs.comfy.org/ru/custom-nodes/js/canvas-pointer-api)
