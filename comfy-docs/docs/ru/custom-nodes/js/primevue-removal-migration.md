---
url: https://docs.comfy.org/ru/custom-nodes/js/primevue-removal-migration/
title: \u041c\u0438\u0433\u0440\u0430\u0446\u0438\u044f \u0440\u0430\u0441\u0448\u0438\u0440\u0435\u043d\u0438\u0439 \u0444\u0440\u043e\u043d\u0442\u0435\u043d\u0434\u0430 \u043f\u043e\u0441\u043b\u0435 \u0443\u0434\u0430\u043b\u0435\u043d\u0438\u044f PrimeVue - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-03T08:48:26.771196+00:00
---

# Миграция расширений фронтенда после удаления PrimeVue - ComfyUI

> Source: https://docs.comfy.org/ru/custom-nodes/js/primevue-removal-migration/

## На этой странице

Наверх

  * Расширения, которые рендерят компоненты PrimeVue
  * Расширения, которые читают переменные --p-*
  * Подсказки
  * Устаревшие имена переменных



Руководства по миграции

# Миграция расширений фронтенда после удаления PrimeVue

Копировать страницуКопировать страницу

Замените $primevue, компоненты PrimeVue, CSS-переменные —p-* и селекторы всплывающих подсказок PrimeVue после удаления PrimeVue из фронтенда ComfyUI.

Копировать страницуКопировать страницу

Фронтенд ComfyUI больше не устанавливает PrimeVue. Хост-приложение не вызывает `app.use(PrimeVue)`, поэтому расширения лишаются трёх вещей, на которые они могли полагаться:

  * глобального свойства `$primevue` в хост-приложении Vue;
  * таблицы стилей темы PrimeVue, поэтому компоненты PrimeVue, которые расширение отображает внутри хост-приложения, отображаются без стилей; и
  * всех глобальных CSS-переменных `--p-*`, таких как `--p-primary-color`, `--p-surface-*`, `--p-text-color`, `--p-content-background` и `--p-form-field-border-color`.



## Расширения, которые рендерят компоненты PrimeVue

Не полагайтесь на экземпляр PrimeVue хост-приложения. Замените компоненты PrimeVue собственной разметкой или создайте собственное приложение Vue для вашего интерфейса и установите PrimeVue и его тему в этом приложении.

## Расширения, которые читают переменные `--p-*`

Замените их переменными темы дизайн-системы: они следуют активной светлой или тёмной теме и активной цветовой палитре:

Переменная PrimeVue| Переменная темы  
---|---  
`--p-primary-color`| `--primary`  
`--p-text-color`| `--foreground`  
`--p-text-muted-color`| `--muted-foreground`  
`--p-content-background`| `--background`  
`--p-surface-*` (панели, приподнятые области)| `--secondary`  
`--p-content-border-color`, `--p-form-field-border-color`| `--border`  
  
## Подсказки

Глобальная директива `v-tooltip` удалена, и подсказки больше не рендерят DOM PrimeVue:

  * `.p-tooltip` и `.p-tooltip-text`
  * атрибут `data-pd-tooltip`
  * свойства элемента `$_ptooltip*`

Открытая подсказка теперь рендерит один элемент с `data-slot="tooltip-content"`, который порталируется в конец `document.body`. Он существует только пока подсказка открыта. Расширения, скрывающие подсказки во время работы собственного интерфейса, должны нацеливаться на `[data-slot="tooltip-content"]` вместо `.p-tooltip`. Переменные CSS `--node-component-tooltip*` также удалены из таблицы стилей дизайн-системы. Вместо них используйте переменные темы: `--background`, `--foreground` и `--border`. Старые имена `--base-background`, `--base-foreground` и `--border-default` устарели; см. Устаревшие имена переменных.

## Устаревшие имена переменных

Ранее в этих заметках использовались старые имена дизайн-системы. Они всё ещё работают, но считаются устаревшими и будут удалены в одном из будущих выпусков. Переходите на переменные темы:

Устаревшее имя| Переменная темы  
---|---  
`--base-background`| `--background`  
`--base-foreground`| `--foreground`  
`--border-default`| `--border`  
`--primary-background`| `--primary`  
`--secondary-background`| `--secondary`  
`--component-node-background`| `--node`  
  
PrimeIcons по-прежнему загружаются, поэтому существующие классы иконок `pi pi-*` продолжают работать, но постепенно выводятся из использования. Не используйте их в новом коде.

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/custom-nodes/js/primevue-removal-migration.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/custom-nodes/js/primevue-removal-migration)

[Миграция геометрии узлов](https://docs.comfy.org/ru/custom-nodes/js/node-geometry-migration)[Замена узлов](https://docs.comfy.org/ru/custom-nodes/backend/node-replacement)
