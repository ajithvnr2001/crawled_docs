---
url: https://docs.comfy.org/ru/custom-nodes/js/javascript_examples/
title: \u041f\u0440\u0438\u043c\u0435\u0440\u044b JavaScript \u0434\u043b\u044f \u043f\u043e\u043b\u044c\u0437\u043e\u0432\u0430\u0442\u0435\u043b\u044c\u0441\u043a\u0438\u0445 \u0443\u0437\u043b\u043e\u0432: \u043c\u0435\u043d\u044e, \u0441\u043e\u0431\u044b\u0442\u0438\u044f \u0438 \u0445\u0443\u043a\u0438 - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-03T08:48:25.680652+00:00
---

# Примеры JavaScript для пользовательских узлов: меню, события и хуки - ComfyUI

> Source: https://docs.comfy.org/ru/custom-nodes/js/javascript_examples/

## На этой странице

Наверх

  * Контекстные меню
    * Меню фона
    * Меню узлов
    * Подменю
  * Захват событий интерфейса
  * Обнаружение запуска рабочего процесса
  * Обнаружение прерванного рабочего процесса
  * Перехват кликов по вашему узлу



JavaScript (UI)

# Примеры JavaScript для пользовательских узлов: меню, события и хуки

Копировать страницуКопировать страницу

Примеры JavaScript для пользовательских узлов и UI ComfyUI: контекстные меню, подменю, события UI, хуки запуска и прерывания, клики по узлам.

Копировать страницуКопировать страницу

Растущая коллекция фрагментов примеров кода…

## Контекстные меню

### Меню фона

Основное фоновое меню (правый клик по холсту) генерируется вызовом `LGraphCanvas.getCanvasMenuOptions`. Стандартный способ изменить это: реализовать метод `getCanvasMenuItems` в вашем расширении:
    
    
    app.registerExtension({
      name: "MyExtension",
      getCanvasMenuItems(canvas) {
        const items = []
        items.push(null) // вставляет разделитель
        items.push({
          content: "The text for the menu",
          callback: async () => {
            // выполните нужные действия
          }
        })
        return items
      }
    });
    

### Меню узлов

При щелчке правой кнопкой мыши по узлу меню аналогичным образом формируется с помощью `node.getExtraMenuOptions`. Стандартный способ: реализовать метод `getNodeMenuItems` в вашем расширении:
    
    
    app.registerExtension({
      name: "MyExtension",
      getNodeMenuItems(node) {
        const items = []
    
        // При необходимости можно фильтровать по типу узла
        if (node.comfyClass === "MyNodeClass") {
          items.push({
            content: "Do something fun",
            callback: async () => {
              // весёлая штука
            }
          })
        }
    
        return items
      }
    });
    

### Подменю

Если вы хотите создать подменю, используйте свойство `submenu` с массивом `options`:
    
    
    app.registerExtension({
      name: "MyExtension",
      getCanvasMenuItems(canvas) {
        const items = []
        items.push({
          content: "Menu with options",
          submenu: {
            options: [
              {
                content: "option 1",
                callback: (v) => {
                  // сделать что-то с v
                }
              },
              {
                content: "option 2",
                callback: (v) => {
                  // сделать что-то с v
                }
              },
              {
                content: "option 3",
                callback: (v) => {
                  // сделать что-то с v
                }
              }
            ]
          }
        })
        return items
      }
    });
    

## Захват событий интерфейса

Это работает так, как вы и ожидаете: найдите элемент интерфейса в DOM и добавьте eventListener. `setup()` хорошо подходит для этого, так как страница уже полностью загружена. Например, чтобы отследить клик по кнопке «Queue»:
    
    
    function queue_button_pressed() { console.log("Queue button was pressed!") }
    document.getElementById("queue-button").addEventListener("click", queue_button_pressed);
    

## Обнаружение запуска рабочего процесса

Это одно из многих событий `api`:
    
    
    import { api } from "../../scripts/api.js";
    /* in setup() */
        function on_execution_start() { 
            /* do whatever */
        }
        api.addEventListener("execution_start", on_execution_start);
    

## Обнаружение прерванного рабочего процесса

**Устарело:** Показанный ниже шаблон перехвата API устарел и может быть изменён в любой момент в ближайшем будущем. Используйте официальные [хуки расширений](https://docs.comfy.org/ru/custom-nodes/js/javascript_hooks) и прослушиватели событий API, где они доступны.

Простой пример перехвата api:
    
    
    import { api } from "../../scripts/api.js";
    /* in setup() */
        const original_api_interrupt = api.interrupt;
        api.interrupt = function () {
            /* Do something before the original method is called */
            original_api_interrupt.apply(this, arguments);
            /* Or after */
        }
    

## Перехват кликов по вашему узлу

**Устарело:** Паттерн перехвата методов узла, показанный ниже, устарел и может быть изменён в любой момент в ближайшем будущем. Используйте официальные [хуки расширений](https://docs.comfy.org/ru/custom-nodes/js/javascript_hooks), где они доступны.

У метода `node` есть mouseDown, который можно перехватить. На этот раз мы аккуратно передаём возвращаемое значение дальше.
    
    
    async nodeCreated(node) {
        if (node?.comfyClass === "My Node Name") {
            const original_onMouseDown = node.onMouseDown;
            node.onMouseDown = function( e, pos, canvas ) {
                alert("ouch!");
                return original_onMouseDown?.apply(this, arguments);
            }        
        }
    }
    

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/custom-nodes/js/javascript_examples.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/custom-nodes/js/javascript_examples)

[API указателя холста](https://docs.comfy.org/ru/custom-nodes/js/canvas-pointer-api)[Поддержка i18n](https://docs.comfy.org/ru/custom-nodes/i18n)
