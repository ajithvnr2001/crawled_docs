---
url: https://docs.comfy.org/ru/custom-nodes/js/javascript_about_panel_badges/
title: API \u0437\u043d\u0430\u0447\u043a\u043e\u0432 \u043f\u0430\u043d\u0435\u043b\u0438 \u00ab\u041e \u043f\u0440\u043e\u0433\u0440\u0430\u043c\u043c\u0435\u00bb ComfyUI - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-03T08:48:25.339553+00:00
---

# API значков панели «О программе» ComfyUI - ComfyUI

> Source: https://docs.comfy.org/ru/custom-nodes/js/javascript_about_panel_badges/

## На этой странице

Наверх

  * Использование
  * Настройка значков
  * Параметры иконок
  * Пример



JavaScript (UI)

# API значков панели «О программе» ComfyUI

Копировать страницуКопировать страницу

Добавляйте пользовательские значки с подписями, ссылками и иконками в панель «О программе» ComfyUI с помощью About Panel Badges API.

Копировать страницуКопировать страницу

API значков панели «О программе» позволяет расширениям добавлять пользовательские значки на страницу «О программе» ComfyUI. Такие значки могут отображать сведения о вашем расширении и содержать ссылки на документацию, исходный код или другие ресурсы.

## Использование
    
    
    app.registerExtension({
      name: "MyExtension",
      aboutPageBadges: [
        {
          label: "Documentation",
          url: "https://example.com/docs",
          icon: "icon-[lucide--file]"
        },
        {
          label: "GitHub",
          url: "https://github.com/username/repo",
          icon: "icon-[lucide--github]"
        }
      ]
    });
    

## Настройка значков

Каждому значку требуются все перечисленные свойства:
    
    
    {
      label: string,           // Текст, отображаемый на значке
      url: string,             // URL, открываемый при нажатии на значок
      icon: string             // Класс иконки (например, "icon-[lucide--github]")
    }
    

## Параметры иконок

Иконки значков используют классы иконок [Lucide](https://lucide.dev/icons/) в формате `icon-[lucide--<icon-name>]`. Вот некоторые часто используемые иконки:

  * Документация: `icon-[lucide--file]` или `icon-[lucide--book-open]`
  * GitHub: `icon-[lucide--github]`
  * Внешняя ссылка: `icon-[lucide--external-link]`
  * Информация: `icon-[lucide--info]`
  * Скачать: `icon-[lucide--download]`
  * Веб-сайт: `icon-[lucide--globe]`

Фронтенд генерирует эти классы при сборке, поэтому доступны только те иконки Lucide, которые использует сам фронтенд. Если иконка не отображается, выберите другую иконку или определите собственный класс иконки в таблице стилей, которую загружает ваше расширение. Классы PrimeIcons, например `pi pi-file`, пока ещё отображаются, но постепенно выводятся из использования. Не используйте их в новом коде. См. [Миграция с PrimeVue](https://docs.comfy.org/ru/custom-nodes/js/primevue-removal-migration).

## Пример
    
    
    app.registerExtension({
      name: "BadgeExample",
      aboutPageBadges: [
        {
          label: "Website",
          url: "https://example.com",
          icon: "icon-[lucide--globe]"
        },
        {
          label: "Donate",
          url: "https://example.com/donate",
          icon: "icon-[lucide--heart]"
        },
        {
          label: "Documentation",
          url: "https://example.com/docs",
          icon: "icon-[lucide--book-open]"
        }
      ]
    });
    

Значки отображаются на панели «О программе» в диалоге настроек, который открывается по иконке шестерёнки в правом верхнем углу интерфейса ComfyUI.

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/custom-nodes/js/javascript_about_panel_badges.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/custom-nodes/js/javascript_about_panel_badges)

[Toast API](https://docs.comfy.org/ru/custom-nodes/js/javascript_toast)[Вкладки нижней панели](https://docs.comfy.org/ru/custom-nodes/js/javascript_bottom_panel_tabs)
