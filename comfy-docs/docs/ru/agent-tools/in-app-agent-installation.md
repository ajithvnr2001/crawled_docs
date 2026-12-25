---
url: https://docs.comfy.org/ru/agent-tools/in-app-agent-installation/
title: \u041d\u0430\u0447\u0430\u0442\u044c \u0440\u0430\u0431\u043e\u0442\u0443 \u0441 Comfy Agent - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-25T14:35:54.772915+00:00
---

# Начать работу с Comfy Agent - ComfyUI

> Source: https://docs.comfy.org/ru/agent-tools/in-app-agent-installation/

## На этой странице

Наверх

  * Выберите вариант установки
    * Comfy Desktop
    * Git или портативная версия ComfyUI
  * Создать первое изображение
    * Открыть Agent
    * Собрать рабочий процесс
    * Сгенерировать изображение
    * Внести изменение
  * Как отключить агента
  * Устранение неполадок
    * Кнопка Агент отсутствует
    * Агент недоступен при первом запуске
    * Агент не редактирует нужный рабочий процесс
    * Агент запрашивает входные данные
    * Не удаётся найти локальный диалог в Cloud
  * Следующие шаги



Comfy Agent

# Начать работу с Comfy Agent

Копировать страницуКопировать страницу

Откройте Comfy Agent в Comfy Cloud или Comfy Desktop.

Копировать страницуКопировать страницу

## Выберите вариант установки

Вам нужна учётная запись Comfy.

  * **Comfy Cloud:** [Войдите в Cloud](https://cloud.comfy.org). Локальная установка не требуется.
  * **Comfy Desktop:** Доступно на Windows и Mac с Apple Silicon.
  * **Git или портативная версия ComfyUI:** Включите панель Агента с помощью флага запуска.



### Comfy Desktop

  1. [Обновите Comfy Desktop](https://docs.comfy.org/ru/installation/update_comfyui) до версии 1.2.4 или новее.
  2. Выберите **Agent** в правом верхнем углу.
  3. Прочитайте уведомление **Meet Comfy Agent** и выберите **Agree and continue with sign in**.
  4. Войдите в свою учётную запись Comfy.

![Уведомление Meet Comfy Agent: 1 Agree and continue with sign in, 2 Skip for now](https://mintcdn.com/dripart/v88Xazxcam8csYfZ/images/agent_tools/agent_consent.png?fit=max&auto=format&n=v88Xazxcam8csYfZ&q=85&s=c6688a5d16a7574762ff91b28a800051)

  1. **Agree and continue with sign in** : принимает уведомление и выполняет вход в учётную запись Comfy.
  2. **Skip for now** : закрывает уведомление без входа.

Агент пока недоступен на Mac с процессорами Intel, на Windows на ARM и на ПК с Windows, где включён Smart App Control. В более старых версиях ComfyUI его нет. Запросы локального Агента расходуют ваши кредиты Comfy. См. [Сколько это стоит](https://docs.comfy.org/ru/agent-tools/in-app-agent#%D1%81%D0%BA%D0%BE%D0%BB%D1%8C%D0%BA%D0%BE-%D1%8D%D1%82%D0%BE-%D1%81%D1%82%D0%BE%D0%B8%D1%82).

### Git или портативная версия ComfyUI

Для установки из Git выполните эти команды из папки ComfyUI, в том окружении Python, которое вы используете для ComfyUI:
    
    
    git fetch --tags && git checkout v0.47.2
    pip install -r requirements.txt
    pip install "comfy-agent[go-nonfree]"
    python main.py --enable-agent
    

Для портативной сборки Windows обновите её до v0.47.2 или новее, затем выполните эти команды из папки портативной сборки:
    
    
    python_embeded\python.exe -m pip install "comfy-agent[go-nonfree]"
    python_embeded\python.exe -s ComfyUI\main.py --enable-agent
    

Оставьте extra `[go-nonfree]`. Без него Агент показывает **Агент недоступен**. Откройте ComfyUI в браузере, откройте панель Агента и войдите.

## Создать первое изображение

### Открыть Agent

Откройте пустой рабочий процесс, затем выберите **Agent** в крайней правой части панели вкладок, рядом с вашим аватаром. Прочитайте уведомление о согласии и примите его, если появится запрос. В панели Agent используйте **Choose a workflow** , чтобы выбрать пустой рабочий процесс. ![Панель Comfy Agent рядом с пустым холстом: 1 кнопка Agent, 2 поле сообщения, 3 Run permissions, 4 Отправить](https://mintcdn.com/dripart/v88Xazxcam8csYfZ/images/agent_tools/agent_panel_open.png?fit=max&auto=format&n=v88Xazxcam8csYfZ&q=85&s=25e8e0f063cf6bf5a12a691f6e41594a)

  1. **Agent** (справа вверху, рядом с аватаром): открывает панель Agent.
  2. **Поле сообщения** : опишите рабочий процесс, который нужно создать или изменить.
  3. **Run permissions** : выберите, спрашивать ли подтверждение перед запуском.
  4. **Отправить** : отправляет запрос агенту.



### Собрать рабочий процесс

Отправьте это сообщение:

> Создайте рабочий процесс «текст в изображение» для красного кроссовка на нейтральном сером фоне. Используйте доступную модель и включите узел Save Image. Проверьте рабочий процесс на ошибки, но пока не запускайте его.

Agent создаёт рабочий процесс на холсте, заполняет промпт и настройки модели, а также проверяет соединения узлов и обязательные входы. Вы должны увидеть рабочий процесс, в котором все узлы соединены и который заканчивается узлом **Save Image**. Если Agent сообщает об отсутствующей модели или файле, предоставьте их или попросите альтернативу, доступную в вашей установке. Попросите его снова проверить рабочий процесс, прежде чем продолжить.

### Сгенерировать изображение

Откройте **Run permissions** рядом с полем сообщения и выберите **Ask**. Выберите **Save changes** , если она появится. ![Меню Run permissions: 1 Ask before a workflow runs, 2 Auto-run without approval](https://mintcdn.com/dripart/v88Xazxcam8csYfZ/images/agent_tools/agent_run_permissions.png?fit=max&auto=format&n=v88Xazxcam8csYfZ&q=85&s=45b4cb932b9fbfe3f2e7950a4dfd1aba)

  1. **Ask before a workflow runs** : агент спрашивает подтверждение перед каждым запуском.
  2. **Auto-run without approval** : запускает рабочие процессы без запроса.

Отправьте «Запустите этот рабочий процесс». Когда Agent запросит подтверждение, выберите **Run**. Если вы не хотите начинать этот запуск, вместо этого выберите **Cancel**. Когда генерация завершится, Agent вернёт результат в диалоге. Изображение также появится в узле **Save Image**. Щёлкните по изображению там правой кнопкой мыши, чтобы сохранить его на компьютер.

### Внести изменение

Отправьте «Измените фон на белый и оставьте модель и другие настройки». Agent обновляет существующий рабочий процесс. Попросите Agent запустить рабочий процесс ещё раз, чтобы сравнить результат.

## Как отключить агента

  * **Comfy Desktop 1.2.5 или новее:** откройте [**Desktop settings**](https://docs.comfy.org/ru/installation/desktop/usage/settings#preferences) и на вкладке **Preferences** в разделе **App behavior** выключите **Comfy Agent**. Изменение вступит в силу при следующем запуске ComfyUI. Включить агента снова можно там же.
  * **ComfyUI из Git или портативная версия:** запускайте ComfyUI без `--enable-agent`.
  * **Comfy Cloud:** переключателя для отключения нет. Агент работает только тогда, когда вы отправляете ему сообщение.

![Desktop settings на вкладке Preferences: 1 Preferences, 2 App behavior, 3 Comfy Agent](https://mintcdn.com/dripart/IWV5s0YqavgW30CO/images/agent_tools/desktop_settings_agent_toggle.png?fit=max&auto=format&n=IWV5s0YqavgW30CO&q=85&s=103d96300309c3625910a58048cd415e)

  1. **Desktop settings** : открывает окно настроек.
  2. Вкладка **Preferences** , раздел **App behavior** : здесь находится переключатель агента.
  3. **Comfy Agent** : выключите его здесь; изменение вступит в силу при следующем запуске ComfyUI.



## Устранение неполадок

### Кнопка Агент отсутствует

Войдите в свою учётную запись Comfy. В Comfy Desktop [обновите приложение](https://docs.comfy.org/ru/installation/update_comfyui) и перезапустите его. Проверьте, что ваш компьютер не входит в список неподдерживаемых в разделе Comfy Desktop. Если кнопка по-прежнему отсутствует, обратитесь в [поддержку](https://docs.comfy.org/ru/support/contact-support).

### Агент недоступен при первом запуске

Возможно, загрузка Агента не завершилась. Полностью выйдите из Comfy Desktop и откройте его снова. При установке из Git или портативной версии проверьте, что установлен `comfy-agent[go-nonfree]`.

### Агент не редактирует нужный рабочий процесс

Выберите нужный рабочий процесс на панели Агента, затем отправьте сообщение снова. См. [Выбор рабочего процесса для редактирования](https://docs.comfy.org/ru/agent-tools/in-app-agent#%D0%B2%D1%8B%D0%B1%D1%80%D0%B0%D1%82%D1%8C-%D1%80%D0%B0%D0%B1%D0%BE%D1%87%D0%B8%D0%B9-%D0%BF%D1%80%D0%BE%D1%86%D0%B5%D1%81%D1%81-%D0%B4%D0%BB%D1%8F-%D1%80%D0%B5%D0%B4%D0%B0%D0%BA%D1%82%D0%B8%D1%80%D0%BE%D0%B2%D0%B0%D0%BD%D0%B8%D1%8F).

### Агент запрашивает входные данные

Выберите **Прикрепить файл** или перетащите запрошенный файл в поле сообщения, затем попросите Агента продолжить.

### Не удаётся найти локальный диалог в Cloud

Локальная история и история Cloud хранятся отдельно. См. [Данные и конфиденциальность](https://docs.comfy.org/ru/agent-tools/in-app-agent-data-privacy#%D0%B8%D1%81%D1%82%D0%BE%D1%80%D0%B8%D1%8F-%D1%87%D0%B0%D1%82%D0%BE%D0%B2-%D0%B8-%D1%81%D0%B8%D0%BD%D1%85%D1%80%D0%BE%D0%BD%D0%B8%D0%B7%D0%B0%D1%86%D0%B8%D1%8F).

## Следующие шаги

## Редактировать существующий рабочий процесс

Измените промпты, модели или шаги обработки.

## Сохранить переиспользуемый навык

Запоминайте инструкции для будущих запросов.

См. раздел [Данные и конфиденциальность](https://docs.comfy.org/ru/agent-tools/in-app-agent-data-privacy), чтобы узнать, где хранятся сообщения, файлы и беседы.

Последнее изменение 10 декабря 2026 г.

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/agent-tools/in-app-agent-installation.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/agent-tools/in-app-agent-installation)

[Обзор](https://docs.comfy.org/ru/agent-tools/in-app-agent)[Навыки агента](https://docs.comfy.org/ru/agent-tools/in-app-agent-skills)
