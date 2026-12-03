---
url: https://docs.comfy.org/ru/custom-nodes/js/javascript_sidebar_tabs/
title: API \u0432\u043a\u043b\u0430\u0434\u043e\u043a \u0431\u043e\u043a\u043e\u0432\u043e\u0439 \u043f\u0430\u043d\u0435\u043b\u0438 ComfyUI - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-03T08:48:26.947848+00:00
---

# API вкладок боковой панели ComfyUI - ComfyUI

> Source: https://docs.comfy.org/ru/custom-nodes/js/javascript_sidebar_tabs/

## На этой странице

Наверх

  * Базовое использование
  * Настройка вкладки
  * Параметры иконок
  * Пример вкладки с сохранением состояния
  * Использование компонентов React
  * Обновления динамического контента



JavaScript (UI)

# API вкладок боковой панели ComfyUI

Копировать страницуКопировать страницу

Добавьте пользовательские вкладки в боковую панель ComfyUI с помощью Sidebar Tabs API: настройка, иконки Lucide, компоненты React и содержимое с состоянием.

Копировать страницуКопировать страницу

API вкладок боковой панели позволяет расширениям добавлять пользовательские вкладки в боковую панель интерфейса ComfyUI. Это полезно для добавления функций, которым требуются постоянная видимость и быстрый доступ.

## Базовое использование
    
    
    app.extensionManager.registerSidebarTab({
      id: "customSidebar",
      icon: "icon-[lucide--compass]",
      title: "Custom Tab",
      tooltip: "My Custom Sidebar Tab",
      type: "custom",
      render: (el) => {
        el.innerHTML = '<div>This is my custom sidebar content</div>';
      }
    });
    

## Настройка вкладки

Для каждой вкладки нужно указать несколько свойств:
    
    
    {
      id: string,              // Уникальный идентификатор вкладки
      icon: string,            // Класс иконки для кнопки вкладки
      title: string,           // Текст заголовка вкладки
      tooltip?: string,        // Текст подсказки при наведении (необязательно)
      type: string,            // Тип вкладки (обычно "custom")
      render: (element) => void // Функция, заполняющая содержимое вкладки
    }
    

Функция `render` получает DOM-элемент, в который нужно вставить содержимое вкладки.

## Параметры иконок

Иконки вкладок боковой панели используют классы иконок [Lucide](https://lucide.dev/icons/) в формате `icon-[lucide--<icon-name>]` (например, `icon-[lucide--compass]`). Frontend генерирует эти классы при сборке, поэтому доступны только те иконки Lucide, которые использует сам frontend. Если иконка не отображается, выберите другую иконку или определите собственный класс иконки в таблице стилей, которую загружает ваше расширение. Классы PrimeIcons (`pi pi-*`) и Material Design Icons (`mdi mdi-*`) пока отображаются, но постепенно выводятся из использования. Не используйте их в новом коде. См. [Миграция после удаления PrimeVue](https://docs.comfy.org/ru/custom-nodes/js/primevue-removal-migration).

## Пример вкладки с сохранением состояния

Вы можете создавать вкладки, которые сохраняют состояние:
    
    
    app.extensionManager.registerSidebarTab({
      id: "statefulTab",
      icon: "icon-[lucide--list]",
      title: "Notes",
      type: "custom",
      render: (el) => {
        // создаём элементы
        const container = document.createElement('div');
        container.style.padding = '10px';
        
        const notepad = document.createElement('textarea');
        notepad.style.width = '100%';
        notepad.style.height = '200px';
        notepad.style.marginBottom = '10px';
        
        // загружаем сохранённый контент, если он есть
        const savedContent = localStorage.getItem('comfyui-notes');
        if (savedContent) {
          notepad.value = savedContent;
        }
        
        // автосохранение контента
        notepad.addEventListener('input', () => {
          localStorage.setItem('comfyui-notes', notepad.value);
        });
        
        // собираем интерфейс
        container.appendChild(notepad);
        el.appendChild(container);
      }
    });
    

## Использование компонентов React

Вы можете монтировать компоненты React во вкладках боковой панели:
    
    
    // Импортируйте зависимости React в своём расширении
    import React from "react";
    import ReactDOM from "react-dom/client";
    
    // Зарегистрируйте вкладку боковой панели с содержимым React
    app.extensionManager.registerSidebarTab({
      id: "reactSidebar",
      icon: "icon-[lucide--blocks]",
      title: "React Tab",
      type: "custom",
      render: (el) => {
        const container = document.createElement("div");
        container.id = "react-sidebar-container";
        el.appendChild(container);
        
        // Определите простой компонент React
        function SidebarContent() {
          const [count, setCount] = React.useState(0);
          
          return (
            <div style={{ padding: "10px" }}>
              <h3>React Sidebar</h3>
              <p>Count: {count}</p>
              <button onClick={() => setCount(count + 1)}>
                Increment
              </button>
            </div>
          );
        }
        
        // Смонтируйте компонент React
        ReactDOM.createRoot(container).render(
          <React.StrictMode>
            <SidebarContent />
          </React.StrictMode>
        );
      }
    });
    

Пример реального приложения React, интегрированного как вкладка боковой панели, вы найдёте в [проекте ComfyUI-Copilot на GitHub](https://github.com/AIDC-AI/ComfyUI-Copilot).

## Обновления динамического контента

Вы можете обновлять содержимое боковой панели в ответ на изменения графа:
    
    
    app.extensionManager.registerSidebarTab({
      id: "dynamicSidebar",
      icon: "icon-[lucide--activity]",
      title: "Stats",
      type: "custom",
      render: (el) => {
        const container = document.createElement('div');
        container.style.padding = '10px';
        el.appendChild(container);
        
        // функция обновления статистики
        function updateStats() {
          const stats = {
            nodes: app.graph._nodes.length,
            connections: Object.keys(app.graph.links).length
          };
          
          container.innerHTML = `
            <h3>Workflow Stats</h3>
            <ul>
              <li>Nodes: ${stats.nodes}</li>
              <li>Connections: ${stats.connections}</li>
            </ul>
          `;
        }
        
        // первичное обновление
        updateStats();
        
        // отслеживаем изменения графа
        const api = app.api;
        api.addEventListener("graphChanged", updateStats);
        
        // снимаем обработчики при уничтожении вкладки
        return () => {
          api.removeEventListener("graphChanged", updateStats);
        };
      }
    });
    

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/custom-nodes/js/javascript_sidebar_tabs.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/custom-nodes/js/javascript_sidebar_tabs)

[Вкладки нижней панели](https://docs.comfy.org/ru/custom-nodes/js/javascript_bottom_panel_tabs)[Selection Toolbox](https://docs.comfy.org/ru/custom-nodes/js/javascript_selection_toolbox)
