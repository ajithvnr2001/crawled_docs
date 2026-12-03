---
url: https://docs.comfy.org/ru/custom-nodes/js/javascript_dialog/
title: API \u0434\u0438\u0430\u043b\u043e\u0433\u043e\u0432 ComfyUI - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-03T08:48:25.958022+00:00
---

# API диалогов ComfyUI - ComfyUI

> Source: https://docs.comfy.org/ru/custom-nodes/js/javascript_dialog/

## На этой странице

Наверх

  * Базовое использование
    * Диалог промпта
    * Диалог подтверждения
  * Справочник по API
    * Промпт
    * Подтверждение



JavaScript (UI)

# API диалогов ComfyUI

Копировать страницуКопировать страницу

Стандартизированные диалоги промпта и подтверждения в ComfyUI Dialog API для настольной версии и веба: примеры и справочник по API.

Копировать страницуКопировать страницу

Dialog API предоставляет стандартизированные диалоги, единообразно работающие в настольной и веб-средах. Авторам расширений наиболее полезны методы `prompt` и `confirm`.

## Базовое использование

### Диалог промпта
    
    
    // Показать диалог промпта
    app.extensionManager.dialog.prompt({
      title: "User Input",
      message: "Please enter your name:",
      defaultValue: "User"
    }).then(result => {
      if (result !== null) {
        console.log(`Input: ${result}`);
      }
    });
    

### Диалог подтверждения
    
    
    // Показать диалог подтверждения
    app.extensionManager.dialog.confirm({
      title: "Confirm Action",
      message: "Are you sure you want to continue?",
      type: "default"
    }).then(result => {
      console.log(result ? "User confirmed" : "User cancelled");
    });
    

## Справочник по API

### Промпт
    
    
    app.extensionManager.dialog.prompt({
      title: string,             // Заголовок диалога
      message: string,           // Сообщение или вопрос для отображения
      defaultValue?: string      // Начальное значение в поле ввода (необязательно)
    }).then((result: string | null) => {
      // result: введённый текст или null при отмене
    });
    

### Подтверждение
    
    
    app.extensionManager.dialog.confirm({
      title: string,             // Заголовок диалога
      message: string,           // Сообщение для отображения
      type?: "default" | "overwrite" | "delete" | "dirtyClose" | "reinstall", // Тип диалога (необязательно)
      itemList?: string[],       // Список элементов для отображения (необязательно)
      hint?: string              // Текст подсказки для отображения (необязательно)
    }).then((result: boolean | null) => {
      // result: true при подтверждении, false при отказе, null при отмене
    });
    

С другими специализированными диалогами, доступными в ComfyUI, авторы расширений могут ознакомиться в файле `dialogService.ts` в исходном коде.

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/custom-nodes/js/javascript_dialog.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/custom-nodes/js/javascript_dialog)

[API настроек](https://docs.comfy.org/ru/custom-nodes/js/javascript_settings)[Toast API](https://docs.comfy.org/ru/custom-nodes/js/javascript_toast)
