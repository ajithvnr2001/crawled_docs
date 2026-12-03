---
url: https://docs.comfy.org/ru/manager/legacy-ui/
title: \u0423\u043f\u0440\u0430\u0432\u043b\u0435\u043d\u0438\u0435 \u043f\u043e\u043b\u044c\u0437\u043e\u0432\u0430\u0442\u0435\u043b\u044c\u0441\u043a\u0438\u043c\u0438 \u0443\u0437\u043b\u0430\u043c\u0438 \u0441 \u043f\u043e\u043c\u043e\u0449\u044c\u044e ComfyUI-Manager (\u043a\u043b\u0430\u0441\u0441\u0438\u0447\u0435\u0441\u043a\u0438\u0439 \u0438\u043d\u0442\u0435\u0440\u0444\u0435\u0439\u0441) - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-03T08:49:14.820322+00:00
---

# Управление пользовательскими узлами с помощью ComfyUI-Manager (классический интерфейс) - ComfyUI

> Source: https://docs.comfy.org/ru/manager/legacy-ui/

## На этой странице

Наверх

  * Управление пользовательскими узлами ComfyUI
    * Установить узлы
    * Установить отсутствующие узлы
    * Обновить узлы
    * Удалить узлы
  * Менеджер снимков



Управление узлами

# Управление пользовательскими узлами с помощью ComfyUI-Manager (классический интерфейс)

Копировать страницуКопировать страницу

Классический интерфейс ComfyUI-Manager: установка, обновление и удаление пользовательских узлов, добавление отсутствующих, восстановление окружения из снимков.

Копировать страницуКопировать страницу

## Управление пользовательскими узлами ComfyUI

Узнайте, как устанавливать пользовательские узлы через менеджер

### Установить узлы

1

Нажмите кнопку Manager в интерфейсе ComfyUI

Нажмите кнопку **Manager** в главном меню (верхняя панель).![Кнопка Manager](https://mintcdn.com/dripart/H4QqpI0-Odea2uWk/images/manager/manager_button.jpg?fit=max&auto=format&n=H4QqpI0-Odea2uWk&q=85&s=e93af1b2171591cc6713a5dabdb4ea6a)

2

Выберите Install Nodes

![Пункт меню Manager](https://mintcdn.com/dripart/CxMos8ZkVvuvON40/images/manager/manager_entry.jpg?fit=max&auto=format&n=CxMos8ZkVvuvON40&q=85&s=a278016fa7a36ed7ea6d2911c98fa0cc)

3

Просмотрите список или найдите узел, который хотите установить

![Список узлов в менеджере](https://mintcdn.com/dripart/CxMos8ZkVvuvON40/images/manager/manager_list.jpg?fit=max&auto=format&n=CxMos8ZkVvuvON40&q=85&s=4dd474636f9f44bc951ee7acb69055d9)

4

Нажмите **Install** , чтобы установить узел

![Диалог установки узла](https://mintcdn.com/dripart/CxMos8ZkVvuvON40/images/manager/manager_install_node.jpg?fit=max&auto=format&n=CxMos8ZkVvuvON40&q=85&s=b70fd2859daa7effb3f82dc29565c0cc)

  1. Отдавайте предпочтение версии **latest** , если она доступна
  2. Нажмите **Select** , чтобы установить узел



  * Версии с цифрами в номере публикуют авторы в [реестре](https://registry.comfy.org/), они соответствуют стабильным релизам
  * nightly это последняя версия, которую авторы обновляют на GitHub; она соответствует версии для разработки, обычно не проходит проверку безопасности и содержит нестабильные изменения

Настройки безопасности ComfyUI по умолчанию не позволяют напрямую устанавливать версии **nightly**. Подробнее см. в разделе [Политика безопасности](https://docs.comfy.org/ru/manager/troubleshooting#%D0%BF%D0%BE%D0%BB%D0%B8%D1%82%D0%B8%D0%BA%D0%B0-%D0%B1%D0%B5%D0%B7%D0%BE%D0%BF%D0%B0%D1%81%D0%BD%D0%BE%D1%81%D1%82%D0%B8)

5

Дождитесь завершения установки зависимостей, затем перезапустите ComfyUI

После нажатия кнопки установки менеджер автоматически установит зависимости и по завершении установки предложит перезапустить ComfyUI![Перезапустите ComfyUI и обновите браузер после установки](https://mintcdn.com/dripart/EgZuQyCGLVUEw53Z/images/installation/custom_nodes/install-custom-nodes-by-manager-7.jpg?fit=max&auto=format&n=EgZuQyCGLVUEw53Z&q=85&s=0d0a41967984241d0cd9f91718142abc)![Перезапустите ComfyUI и обновите браузер после установки](https://mintcdn.com/dripart/EgZuQyCGLVUEw53Z/images/installation/custom_nodes/install-custom-nodes-by-manager-8.jpg?fit=max&auto=format&n=EgZuQyCGLVUEw53Z&q=85&s=4fabdae56e5d3dc110b9bc69a0dc78f8)

6

Проверьте, успешно ли установлен плагин

После перезапуска проверьте в ComfyUI Manager, успешно ли установлен соответствующий плагин и нет ли сообщений об ошибке `import failed`![Проверка успешной установки плагина](https://mintcdn.com/dripart/EgZuQyCGLVUEw53Z/images/installation/custom_nodes/install-custom-nodes-by-manager-9.jpg?fit=max&auto=format&n=EgZuQyCGLVUEw53Z&q=85&s=c1d9fa38bbfe862ae661177e2948599c)

### Установить отсутствующие узлы

Отсутствующие узлы часто встречаются при загрузке рабочих процессов. Обычно бывает два типа отсутствующих узлов:

  1. Отсутствует базовый узел: версия ComfyUI не является последней, обновите ComfyUI согласно разделу [Обновить ComfyUI](https://docs.comfy.org/ru/installation/update_comfyui)
  2. Отсутствует пользовательский узел: не хватает сторонних пользовательских узлов, установить их можно по этому руководству

После установки ComfyUI-Manager, если при импорте рабочих процессов обнаруживаются отсутствующие пользовательские узлы, вы получите предупреждение с информацией об этих узлах ![Предупреждение об отсутствующих узлах](https://mintcdn.com/dripart/CxMos8ZkVvuvON40/images/manager/manger_missing_nodes-1.jpg?fit=max&auto=format&n=CxMos8ZkVvuvON40&q=85&s=276f807577062ba0cd5017a20d2f1e69)

  1. Нажмите **Open Manager** , чтобы активировать соответствующий пункт

![Предупреждение об отсутствующих узлах](https://mintcdn.com/dripart/CxMos8ZkVvuvON40/images/manager/manger_missing_nodes-2.jpg?fit=max&auto=format&n=CxMos8ZkVvuvON40&q=85&s=4913285ef58667257877dbc51f308334) 2\. Нажмите **Install Missing Custom Nodes** в меню менеджера, чтобы открыть список отсутствующих узлов ![Предупреждение об отсутствующих узлах](https://mintcdn.com/dripart/CxMos8ZkVvuvON40/images/manager/manger_missing_nodes-3.jpg?fit=max&auto=format&n=CxMos8ZkVvuvON40&q=85&s=6b95d711cbbb211de0d9025b4fe75eba) 3\. Просмотрите список узлов и установите нужные узлы

Если в списке отсутствующих узлов не удаётся найти нужный узел, обычно это связано с несколькими причинами:

  1. Автор узла не отправил и не зарегистрировал пользовательский узел в [реестре](https://docs.comfy.org/ru/registry/overview)
  2. Соответствующий узел не имеет открытого исходного кода, это может быть ограниченный узел от определённых авторов или платформ
  3. Автор оригинала изменил версию и удалил соответствующий узел



### Обновить узлы

![Версия узла](https://mintcdn.com/dripart/CxMos8ZkVvuvON40/images/manager/manger_node_version.jpg?fit=max&auto=format&n=CxMos8ZkVvuvON40&q=85&s=cd663ba4db2aa4477a2784935317b8e8)

  1. Переключите фильтр на **Update** , чтобы в текущем списке узлов отобразить только те узлы, которые можно обновить
  2. Нажмите кнопку **Update** , чтобы обновить узел



### Удалить узлы

![Удаление узлов](https://mintcdn.com/dripart/CxMos8ZkVvuvON40/images/manager/manger_remove_nodes.jpg?fit=max&auto=format&n=CxMos8ZkVvuvON40&q=85&s=5bbc0ba5314820111faa0d366cedeafc)

  1. Выберите фильтр «Installed» в списке узлов, чтобы отобразить только установленные узлы
  2. Щёлкните нужный узел правой кнопкой мыши и выберите **Uninstall** , чтобы удалить его



> При удалении соответствующего узла его зависимости не удаляются

О других способах установки плагинов читайте в статье ниже

## Установить пользовательские узлы

Узнайте, как установить пользовательские узлы вручную

## Менеджер снимков

Снимки сохраняют текущее состояние установки и позволяют восстановить предыдущее состояние. ![Менеджер снимков](https://raw.githubusercontent.com/ltdrdata/ComfyUI-extension-tutorials/Main/ComfyUI-Manager/images/snapshot.jpg) Снимки сохраняются автоматически при нажатии **Save snapshot** или использовании **Update All**. Файлы снимков хранятся в: `<USER_DIRECTORY>/default/ComfyUI-Manager/snapshots` Чтобы восстановить: откройте Snapshot Manager, выберите снимок и нажмите **Restore**.

Восстановление вступает в силу при следующем запуске ComfyUI. Для пользовательских узлов, не управляемых через Git, поддержка снимков неполная.

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/manager/legacy-ui.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/manager/legacy-ui)

[Новый интерфейс](https://docs.comfy.org/ru/manager/pack-management)[Конфигурация](https://docs.comfy.org/ru/manager/configuration)
