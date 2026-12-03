---
url: https://docs.comfy.org/ru/custom-nodes/js/javascript_toast/
title: ComfyUI Toast API - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-03T08:48:26.234490+00:00
---

# ComfyUI Toast API - ComfyUI

> Source: https://docs.comfy.org/ru/custom-nodes/js/javascript_toast/

## На этой странице

Наверх

  * Базовое использование
    * Простое всплывающее уведомление
    * Типы всплывающих уведомлений
    * Вспомогательный метод для Alert
  * Справочник по API
    * Сообщение Toast
    * Вспомогательный метод Alert
    * Дополнительные методы



JavaScript (UI)

# ComfyUI Toast API

Копировать страницуКопировать страницу

Toast API в ComfyUI для неблокирующих уведомлений: типы toast (success, warning, error), помощник alert и полный справочник API.

Копировать страницуКопировать страницу

Toast API предоставляет способ отображения неблокирующих уведомлений пользователям. Они полезны для обратной связи без прерывания рабочего процесса.

## Базовое использование

### Простое всплывающее уведомление
    
    
    // Показать простое информационное всплывающее уведомление
    app.extensionManager.toast.add({
      severity: "info",
      summary: "Information",
      detail: "Operation completed successfully",
      life: 3000
    });
    

### Типы всплывающих уведомлений
    
    
    // Уведомление об успехе
    app.extensionManager.toast.add({
      severity: "success",
      summary: "Success",
      detail: "Data saved successfully",
      life: 3000
    });
    
    // Уведомление-предупреждение
    app.extensionManager.toast.add({
      severity: "warn",
      summary: "Warning",
      detail: "This action may cause problems",
      life: 5000
    });
    
    // Уведомление об ошибке
    app.extensionManager.toast.add({
      severity: "error",
      summary: "Error",
      detail: "Failed to process request",
      life: 5000
    });
    

### Вспомогательный метод для Alert
    
    
    // Краткий способ создать alert-уведомление
    app.extensionManager.toast.addAlert("This is an important message");
    

## Справочник по API

### Сообщение Toast
    
    
    app.extensionManager.toast.add({
      severity?: "success" | "info" | "warn" | "error" | "secondary" | "contrast", // Уровень важности сообщения (по умолчанию: "info")
      summary?: string,         // Короткий заголовок для всплывающего сообщения
      detail?: any,             // Подробное содержимое сообщения
      closable?: boolean,       // Может ли пользователь закрыть всплывающее сообщение (по умолчанию: true)
      life?: number,            // Длительность в миллисекундах до автоматического закрытия
      group?: string,           // Идентификатор группы для управления связанными всплывающими сообщениями
      styleClass?: any,         // Класс стиля сообщения
      contentStyleClass?: any   // Класс стиля содержимого
    });
    

### Вспомогательный метод Alert
    
    
    app.extensionManager.toast.addAlert(message: string);
    

### Дополнительные методы
    
    
    // Удалить конкретное всплывающее сообщение
    app.extensionManager.toast.remove(toastMessage);
    
    // Удалить все всплывающие сообщения
    app.extensionManager.toast.removeAll();
    

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/custom-nodes/js/javascript_toast.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/custom-nodes/js/javascript_toast)

[API диалогов](https://docs.comfy.org/ru/custom-nodes/js/javascript_dialog)[Значки панели «О программе»](https://docs.comfy.org/ru/custom-nodes/js/javascript_about_panel_badges)
