---
url: https://docs.comfy.org/ru/installation/system_requirements/
title: \u0421\u0438\u0441\u0442\u0435\u043c\u043d\u044b\u0435 \u0442\u0440\u0435\u0431\u043e\u0432\u0430\u043d\u0438\u044f ComfyUI: \u041e\u0421, Python \u0438 GPU - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-03T08:49:10.392256+00:00
---

# Системные требования ComfyUI: ОС, Python и GPU - ComfyUI

> Source: https://docs.comfy.org/ru/installation/system_requirements/

## На этой странице

Наверх

  * Поддерживаемые операционные системы
  * Версия Python
  * Требования к браузеру
  * Поддерживаемое оборудование
  * Зависимости
  * Частые вопросы



Портативная версия (свой хостинг)

# Системные требования ComfyUI: ОС, Python и GPU

Копировать страницуКопировать страницу

Что нужно для работы ComfyUI: поддерживаемые ОС, рекомендуемые версии Python, версия браузера и GPU-бэкенды по производителям.

Копировать страницуКопировать страницу

В этом руководстве мы расскажем о системных требованиях для установки ComfyUI. Так как ComfyUI обновляется часто, этот документ может обновляться с задержкой. Актуальные инструкции смотрите в репозитории [ComfyUI](https://github.com/Comfy-Org/ComfyUI). Независимо от того, какую версию ComfyUI вы используете, она работает в отдельном окружении Python.

### Поддерживаемые операционные системы

Сейчас поддерживаются следующие операционные системы:

  * Windows
  * Linux
  * macOS (поддерживается Apple Silicon, например серия M)

Инструкции по установке для вашей ОС и конфигурации смотрите по ссылкам ниже.

Comfy Desktop

Comfy Desktop поддерживает автономную установку на **Windows** , **macOS (Apple Silicon)** и **Linux** (AppImage и `.deb`).

  * Исходный код находится на [GitHub](https://github.com/Comfy-Org/Comfy-Desktop)



При установке десктопной версии по умолчанию используется **stable** -релиз ComfyUI. Если вам нужны все последние коммиты, используйте портативную версию или ручную установку через git, либо переключите канал обновления сборки на **Latest on GitHub**.

## Руководство по установке Comfy Desktop

Windows 10 или новее, macOS на Apple Silicon или Linux. В руководстве есть отдельная вкладка для каждой системы.

ComfyUI Portable (Windows, для опытных пользователей)

ComfyUI Portable представляет собой пакет для Windows с собственным встроенным окружением Python. Он предназначен для опытных пользователей, которым нужны последние коммиты и которые самостоятельно управляют обновлениями и зависимостями. Если вы впервые в ComfyUI и у вас GPU NVIDIA или AMD, установите вместо него Comfy Desktop.

## Руководство по установке ComfyUI Portable (Windows)

Пакеты для GPU **NVIDIA** , **AMD** и **Intel** на **Windows**. Для работы **только на CPU** запустите `advanced\run_cpu.bat` в папке пакета для NVIDIA. Распакуйте архив и запустите его. Установщик не требуется.

Ручная установка

## Руководство по ручной установке ComfyUI

Поддерживает все типы систем и GPU (Nvidia, AMD, Intel, Apple Silicon, Ascend NPU, Cambricon MLU).

### Версия Python

  * Рекомендуются **Python 3.12–3.14**
  * Python 3.15 работает, но с некоторыми зависимостями и пользовательскими узлами могут возникнуть проблемы



### Требования к браузеру

Для наилучшего результата используйте **Google Chrome версии 143 или новее**. В более ранних версиях Chrome (142 и ниже) есть известные проблемы, которые могут вызывать визуальные артефакты и снижение производительности в ComfyUI.

### Поддерживаемое оборудование

  * **NVIDIA GPU** : установите стабильный pytorch с CUDA 13.0: `pip install torch torchvision torchaudio --extra-index-url https://download.pytorch.org/whl/cu130`
  * **AMD GPU (Linux)** : ROCm 7.2, стабильная или ночная сборка
  * **AMD GPU (Windows)** : ROCm 10.0 через многоархитектурные пакеты PyTorch от AMD. Поддерживаются RDNA 2, RDNA 3, RDNA 3.5 и RDNA 4; отдельная установка HIP SDK не требуется
  * **Intel GPU** : серия Arc с нативной поддержкой torch.xpu в PyTorch
  * **Apple Silicon** : серии M1/M2/M3/M4 с ускорением Metal
  * **Ascend NPU** : через расширение torch_npu
  * **Cambricon MLU** : через расширение torch_mlu
  * **Iluvatar Corex** : через Iluvatar Extension for PyTorch
  * **CPU** : используйте параметр `--cpu` (медленнее)

Подробные шаги установки смотрите в разделе [ручной установки ComfyUI для Windows и Linux](https://github.com/Comfy-Org/ComfyUI?tab=readme-ov-file#manual-install-windows-linux).

Поддерживается PyTorch 2.7 и выше, но настоятельно рекомендуется использовать более новую версию. На видеокартах Nvidia 20-й серии и новее требуется версия PyTorch с cu130 или выше. Некоторые функции и оптимизации могут работать только на более новых версиях. Обычно мы рекомендуем последнюю мажорную версию PyTorch с последней версией CUDA, но не используйте версии, выпущенные меньше 2 недель назад.Портативная сборка для Windows сейчас поставляется с Python 3.13 и PyTorch CUDA 13.0. Если она не запускается, обновите драйверы Nvidia.

### Зависимости

  * Установите PyTorch (версию, подходящую для вашего оборудования)
  * Установите все зависимости из requirements.txt ComfyUI: `pip install -r requirements.txt`



## Ручная установка

Подробные шаги установки смотрите в разделе ручной установки.

## Частые вопросы

Поддерживает ли ComfyUI MLX (фреймворк машинного обучения от Apple)?

ComfyUI не использует MLX напрямую. На Mac с Apple Silicon (M1/M2/M3/M4) ComfyUI использует PyTorch с бэкендом **MPS (Metal Performance Shaders)** , который задействует графический фреймворк Metal от Apple для ускорения на GPU.MLX представляет собой отдельный фреймворк массивов для машинного обучения, созданный для Apple Silicon. Архитектура ComfyUI на основе PyTorch использует вместо него MPS.Чтобы проверить, что MPS работает на вашем Mac:
    
    
    python -c "import torch; print(torch.backends.mps.is_available())"
    

**Docker:** ComfyUI не предоставляет официальный Docker-образ. Если вы хотите запустить ComfyUI в контейнере, можно использовать образы, поддерживаемые сообществом, с [Docker Hub](https://hub.docker.com/search?q=comfyui). Эти образы **не поддерживаются официально Comfy-Org** , и команда ComfyUI их не поддерживает. Используйте их на свой страх и риск.

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/installation/system_requirements.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/installation/system_requirements)

[Portable (Local)](https://docs.comfy.org/ru/installation/comfyui_portable_windows)[Вручную (локально)](https://docs.comfy.org/ru/installation/manual_install)
