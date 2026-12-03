---
url: https://docs.comfy.org/ru/interface/comfy-menu/
title: \u041c\u0435\u043d\u044e ComfyUI: \u043f\u0443\u043d\u043a\u0442\u044b File, Edit, View \u0438 Help - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-03T08:49:11.029141+00:00
---

# Меню ComfyUI: пункты File, Edit, View и Help - ComfyUI

> Source: https://docs.comfy.org/ru/interface/comfy-menu/

## На этой странице

Наверх

  * Пункты меню
    * File
    * Edit
    * View
    * Help
  * Освободить память без перезапуска
  * Чем отличается меню
  * Связанные страницы



Левая боковая панель

# Меню ComfyUI: пункты File, Edit, View и Help

Копировать страницуКопировать страницу

Справочник по меню Comfy в левой боковой панели: все пункты File, Edit, View и Help и команды освобождения памяти GPU без перезапуска.

Копировать страницуКопировать страницу

Меню Comfy открывается с логотипа Comfy в верхней части левой боковой панели. В нём собраны команды, для которых нет элементов управления на холсте: запуск и сохранение рабочих процессов, операции с буфером обмена, переключение видов, очистка памяти GPU и ссылки на справку. ![Меню Comfy, открытое с логотипа Comfy в верхней части левой боковой панели](https://mintcdn.com/dripart/zrLpE-zDJsjB7izy/images/interface/comfy-menu/comfy_menu.png?fit=max&auto=format&n=zrLpE-zDJsjB7izy&q=85&s=1ad1d09b4731a6dadfa9556bf6734315) Нажмите на логотип или на шеврон рядом с ним, чтобы открыть меню. Пункт с шевроном справа имеет подменю: наведите на него курсор, чтобы открыть.

## Пункты меню

Пункт| Что делает  
---|---  
**New**|  Открывает пустой рабочий процесс  
**File**|  Открывает, сохраняет и экспортирует рабочий процесс  
**Edit**|  Отмена и повтор, буфер обмена, Clipspace, определения узлов, память GPU  
**View**|  Нижняя панель, режим фокуса, мини-карта, связи узлов, масштаб  
**Theme**|  Подменю встроенных и пользовательских тем, активная отмечена  
**Nodes 2.0**|  Переключатель рендерера Nodes 2.0, см. [Nodes 2.0](https://docs.comfy.org/ru/interface/nodes-2)  
**Browse Templates**|  Открывает браузер шаблонов, см. [Шаблоны](https://docs.comfy.org/ru/interface/features/template)  
**Settings**|  Открывает диалог настроек, то же, что `Ctrl + ,`  
**Extensions**|  Открывает менеджер пользовательских узлов и расширений фронтенда  
**Help**|  Трекер проблем, документация, Discord, форум, About и поддержка  
  
### File

Пункт| Сочетание клавиш| Что делает  
---|---|---  
**Open**| `Ctrl + O`| Открывает рабочий процесс с диска  
**Save**| `Ctrl + S`| Сохраняет текущий рабочий процесс  
**Save As**| |  Сохраняет под новым именем  
**Export**| |  Скачивает рабочий процесс в формате JSON  
**Export (API)**| |  Скачивает промпт в формате API, см. [Формат API рабочего процесса](https://docs.comfy.org/ru/development/api-development/workflow-api-format)  
**Export (Workflow Image)**| |  Скачивает PNG холста со встроенным рабочим процессом. Требуется фронтенд 1.61.4 или новее, см. [Рабочие процессы](https://docs.comfy.org/ru/basic-concepts/workflow)  
  
### Edit

Пункт| Сочетание клавиш| Что делает  
---|---|---  
**Undo** / **Redo**| |  Шагает назад и вперёд по изменениям холста  
**Copy** / **Paste**| |  Дублирует выбранные узлы  
**Select All**| `Ctrl + A`| Выбирает все узлы на холсте  
**Clear Workflow**| |  Очищает холст. Сохранённые рабочие процессы остаются сохранёнными  
**Clipspace**| |  Открывает пространство буфера обмена для изображений и скопированных узлов  
**Refresh Node Definitions**| `R`| Перезагружает определения узлов без перезапуска ComfyUI  
**Unload Models**| |  Освобождает память GPU, занятую загруженными моделями  
**Unload Models and Execution Cache**| |  Также сбрасывает кэшированные результаты, поэтому при следующем запуске они пересчитываются  
  
![Подменю Edit с двумя пунктами выгрузки](https://mintcdn.com/dripart/zrLpE-zDJsjB7izy/images/interface/comfy-menu/comfy_menu_edit.png?fit=max&auto=format&n=zrLpE-zDJsjB7izy&q=85&s=7440f5b48363dc5f9e77512d2a7c49d9)

### View

Пункт| Сочетание клавиш| Что делает  
---|---|---  
**Bottom Panel**| |  Показывает или скрывает [нижнюю панель](https://docs.comfy.org/ru/interface/bottom-panel)  
**Browse Templates**| |  Открывает браузер шаблонов  
**Focus Mode**| |  Скрывает всё, кроме холста, см. [Управление холстом](https://docs.comfy.org/ru/interface/canvas-controls)  
**Canvas Performance**| |  Показывает или скрывает индикатор производительности холста  
**Minimap**| `Alt + Shift + M`| Показывает или скрывает мини-карту  
**Node Links**| |  Показывает или скрывает отрисовку связей  
**Zoom In** / **Zoom Out**| `Alt + =` / `Alt + -`| Масштабирует холст  
**Zoom to fit**| `.`| Подгоняет масштаб под выбранные узлы или под весь рабочий процесс, если ничего не выбрано  
  
### Help

Пункт| Что открывает  
---|---  
**ComfyUI Issues**|  Трекер проблем ComfyUI на GitHub  
**ComfyUI Docs**|  docs.comfy.org  
**Comfy-Org Discord**|  Сервер сообщества в Discord  
**ComfyUI Forum**|  Форум ComfyUI  
**About ComfyUI**|  Сведения о версии и системе, см. [О программе](https://docs.comfy.org/ru/interface/settings/about)  
**Contact Support**|  Форма поддержки  
  
## Освободить память без перезапуска

Два пункта меню Edit освобождают память во время сеанса:

  * **Unload Models** удаляет все загруженные чекпойнты, LoRA и VAE из памяти GPU.
  * **Unload Models and Execution Cache** также очищает кэшированные результаты выполнения, поэтому при следующем запуске они вычисляются заново, а не используются повторно.

Используйте первый пункт, если нужно загрузить другую модель, а второй, если файл модели на диске был изменён. Оба доступны только локально: в Comfy Cloud они скрыты, поскольку сервер управляет памятью моделей.

## Чем отличается меню

  * В **Comfy Cloud** скрыты два пункта выгрузки. Все остальные пункты работают так, как описано здесь.
  * В **Comfy Desktop** в подменю **Help** добавлены пункты: Руководство пользователя для Desktop, Открыть инструменты разработчика, подменю «Открыть папку», Проверить обновления и Переустановить.



## Связанные страницы

  * [Обзор интерфейса](https://docs.comfy.org/ru/interface/overview)
  * [Горячие клавиши](https://docs.comfy.org/ru/interface/shortcuts)
  * [Настройки ComfyUI](https://docs.comfy.org/ru/interface/settings/comfy)



Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/interface/comfy-menu.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/interface/comfy-menu)

[Обзор интерфейса](https://docs.comfy.org/ru/interface/overview)[Ассеты](https://docs.comfy.org/ru/interface/assets)
