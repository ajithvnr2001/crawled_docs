---
url: https://docs.comfy.org/ru/comfy-cli/troubleshooting/
title: \u0423\u0441\u0442\u0440\u0430\u043d\u0435\u043d\u0438\u0435 \u043d\u0435\u043f\u043e\u043b\u0430\u0434\u043e\u043a Comfy CLI: \u043d\u0430\u0441\u0442\u0440\u043e\u0439\u043a\u0430 \u0438 \u0443\u0441\u0442\u0430\u043d\u043e\u0432\u043a\u0430 - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-03T08:48:23.997091+00:00
---

# Устранение неполадок Comfy CLI: настройка и установка - ComfyUI

> Source: https://docs.comfy.org/ru/comfy-cli/troubleshooting/

## На этой странице

Наверх

  * Требования
  * Установить ComfyUI в виртуальное окружение
  * Установить сборку PyTorch, подходящую для вашей GPU
  * Настроить Comfy Cloud без браузера
  * Получить дополнительную помощь



Comfy CLI

# Устранение неполадок Comfy CLI: настройка и установка

Копировать страницуКопировать страницу

Решение проблем с Comfy CLI: отсутствие git, требования к Python и виртуальному окружению, авторизация в Comfy Cloud без браузера, установка GPU-библиотек.

Копировать страницуКопировать страницу

Большинство сбоев Comfy CLI связаны с отсутствующим требованием или пропущенным шагом настройки. Перед тем как сообщить о проблеме, проверьте пункты ниже.

## Требования

Comfy CLI требует установленного в системе [git](https://git-scm.com/downloads). Установите его заранее, чтобы `comfy install` и `comfy update` могли клонировать ComfyUI и его пользовательские узлы.

## Установить ComfyUI в виртуальное окружение

`comfy install` устанавливает ComfyUI в активное окружение Python, которое должно быть Python 3.10 или новее. Создайте и активируйте виртуальное окружение перед запуском:
    
    
    python3 -m venv comfy-env
    source comfy-env/bin/activate
    comfy install
    

## Установить сборку PyTorch, подходящую для вашей GPU

`comfy install` спрашивает, какая у вас GPU, и устанавливает подходящую сборку PyTorch. Ответьте на запрос или передайте флаг GPU, чтобы команда выполнилась без участия пользователя:

Платформа| Что устанавливает `comfy install`| Что ещё нужно  
---|---|---  
NVIDIA| PyTorch со средой выполнения CUDA (pip wheel)| Актуальный драйвер GPU (не полный CUDA Toolkit)  
AMD Linux| PyTorch wheels с ROCm| Драйвер и стек AMD с поддержкой ROCm для этих wheels  
AMD Windows| `torch-directml`| ComfyUI больше не поддерживает DirectML. Установите вместо этого сборку PyTorch с ROCm; для неё нужна AMD GPU RDNA 2 или новее (см. [системные требования](https://docs.comfy.org/ru/installation/system_requirements))  
Apple silicon| Ночные wheels PyTorch (индекс CPU; Metal/MPS)| macOS на Apple silicon  
Intel Arc| PyTorch wheels с XPU| Совместимая Intel Arc GPU / стек XPU  
CPU| PyTorch wheels для CPU| Дискретная GPU не требуется  
      
    
    comfy install --nvidia
    

Передайте `--skip-torch-or-directml`, если вы устанавливаете PyTorch самостоятельно. `comfy env` выводит окружение Python и рабочее пространство, которое использует ComfyUI.

## Настроить Comfy Cloud без браузера

`comfy setup` выполняет вход через браузер, поэтому не может завершиться в CI, devcontainer или на сервере без графического интерфейса. Передайте API-ключ и запустите в неинтерактивном режиме:
    
    
    comfy setup --where cloud --api-key comfyui-... --non-interactive
    

## Получить дополнительную помощь

  * [Начать работу с Comfy CLI](https://docs.comfy.org/ru/comfy-cli/getting-started) описывает установку, маршрутизацию и генерацию.
  * [Справочник команд Comfy CLI](https://docs.comfy.org/ru/comfy-cli/reference) перечисляет все команды и флаги.
  * Сообщить о воспроизводимой ошибке CLI можно в [репозитории comfy-cli](https://github.com/Comfy-Org/comfy-cli/issues).



Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/comfy-cli/troubleshooting.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/comfy-cli/troubleshooting)

[Справочник команд](https://docs.comfy.org/ru/comfy-cli/reference)[JSON рабочего процесса](https://docs.comfy.org/ru/specs/workflow_json)
