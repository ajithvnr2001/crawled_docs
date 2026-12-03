---
url: https://docs.comfy.org/ru/custom-nodes/js/javascript_bottom_panel_tabs/
title: API \u0432\u043a\u043b\u0430\u0434\u043e\u043a \u043d\u0438\u0436\u043d\u0435\u0439 \u043f\u0430\u043d\u0435\u043b\u0438 ComfyUI - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-03T08:48:25.610487+00:00
---

# API вкладок нижней панели ComfyUI - ComfyUI

> Source: https://docs.comfy.org/ru/custom-nodes/js/javascript_bottom_panel_tabs/

## На этой странице

Наверх

  * Базовое использование
  * Настройка вкладок
  * Интерактивные элементы
  * Использование React-компонентов
  * Отдельная регистрация



JavaScript (UI)

# API вкладок нижней панели ComfyUI

Копировать страницуКопировать страницу

Пользовательские вкладки в нижней панели ComfyUI через Bottom Panel Tabs API: интерактивные элементы, компоненты React и отдельная регистрация.

Копировать страницуКопировать страницу

Bottom Panel Tabs API позволяет расширениям добавлять пользовательские вкладки в нижнюю панель интерфейса ComfyUI. Это полезно для добавления таких функций, как логи, инструменты отладки или пользовательские панели.

## Базовое использование
    
    
    app.registerExtension({
      name: "MyExtension",
      bottomPanelTabs: [
        {
          id: "customTab",
          title: "Custom Tab",
          type: "custom",
          render: (el) => {
            el.innerHTML = '<div>This is my custom tab content</div>';
          }
        }
      ]
    });
    

## Настройка вкладок

Каждая вкладка требует `id`, `title` и `type`, а также функцию рендеринга:
    
    
    {
      id: string,              // Уникальный идентификатор вкладки
      title: string,           // Отображаемый заголовок на вкладке
      type: string,            // Тип вкладки (обычно "custom")
      icon?: string,           // Класс иконки (необязательно)
      render: (element) => void // Функция, заполняющая содержимое вкладки
    }
    

Функция `render` получает DOM-элемент, в который нужно вставить содержимое вкладки.

## Интерактивные элементы

Вы можете добавлять интерактивные элементы, например кнопки:
    
    
    app.registerExtension({
      name: "InteractiveTabExample",
      bottomPanelTabs: [
        {
          id: "controlsTab",
          title: "Controls",
          type: "custom",
          render: (el) => {
            el.innerHTML = `
              <div style="padding: 10px;">
                <button id="runBtn">Run Workflow</button>
              </div>
            `;
            
            // Добавьте обработчики событий
            el.querySelector('#runBtn').addEventListener('click', () => {
              app.queuePrompt();
            });
          }
        }
      ]
    });
    

## Использование React-компонентов

Вы можете монтировать React-компоненты во вкладках нижней панели:
    
    
    // Импортируйте зависимости React в вашем расширении
    import React from "react";
    import ReactDOM from "react-dom/client";
    
    // Простой React-компонент
    function TabContent() {
      const [count, setCount] = React.useState(0);
      
      return (
        <div style={{ padding: "10px" }}>
          <h3>React Component</h3>
          <p>Count: {count}</p>
          <button onClick={() => setCount(count + 1)}>Increment</button>
        </div>
      );
    }
    
    // Зарегистрируйте расширение с React-содержимым
    app.registerExtension({
      name: "ReactTabExample",
      bottomPanelTabs: [
        {
          id: "reactTab",
          title: "React Tab",
          type: "custom",
          render: (el) => {
            const container = document.createElement("div");
            container.id = "react-tab-container";
            el.appendChild(container);
            
            // Смонтируйте React-компонент
            ReactDOM.createRoot(container).render(
              <React.StrictMode>
                <TabContent />
              </React.StrictMode>
            );
          }
        }
      ]
    });
    

## Отдельная регистрация

Вы также можете регистрировать вкладки вне `registerExtension`:
    
    
    app.extensionManager.registerBottomPanelTab({
      id: "standAloneTab",
      title: "Stand-Alone Tab",
      type: "custom",
      render: (el) => {
        el.innerHTML = '<div>This tab was registered independently</div>';
      }
    });
    

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/custom-nodes/js/javascript_bottom_panel_tabs.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/custom-nodes/js/javascript_bottom_panel_tabs)

[Значки панели «О программе»](https://docs.comfy.org/ru/custom-nodes/js/javascript_about_panel_badges)[Вкладки боковой панели](https://docs.comfy.org/ru/custom-nodes/js/javascript_sidebar_tabs)
