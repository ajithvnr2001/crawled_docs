---
url: https://docs.comfy.org/ru/agent-tools/skills/
title: Comfy Skills \u0434\u043b\u044f \u0430\u0433\u0435\u043d\u0442\u043e\u0432 \u043f\u0440\u043e\u0433\u0440\u0430\u043c\u043c\u0438\u0440\u043e\u0432\u0430\u043d\u0438\u044f - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-17T14:02:08.118100+00:00
---

# Comfy Skills для агентов программирования - ComfyUI

> Source: https://docs.comfy.org/ru/agent-tools/skills/

# Comfy Skills для агентов программирования

Копировать страницуКопировать страницу

Навыки агентов и плагины для Comfy, опубликованные в репозитории Comfy Skills.

Копировать страницуКопировать страницу

[**Comfy Skills**](https://github.com/Comfy-Org/comfy-skills) объединяет навыки и плагины для агентов программирования. Навыки представляют собой упакованные знания, которые агент загружает по запросу: рекомендации по моделям, шаблоны рабочих процессов и готовые команды. В маркетплейсе три плагина:

Плагин| Что добавляет  
---|---  
**comfy-cloud**|  Хостинговое подключение Comfy Cloud MCP, а также Agent Skills для чата, Cowork и Claude Code и слэш-команды `/comfy-cloud:*`.  
**comfy-local**|  stdio-подключение MCP к вашей собственной установке ComfyUI, запускаемое через `comfy-cli`, плюс слэш-команды для генерации изображений и видео, поиска шаблонов, моделей и нод и отчёта о состоянии проекта `comfy-cli`.  
**comfy-sdk**|  Руководство по созданию приложений с Comfy SDK и Comfy Router. Без MCP-сервера.  
  
Установите нужные плагины в Claude Code:
    
    
    /plugin marketplace add Comfy-Org/comfy-skills
    /plugin install comfy-cloud@comfy-skills
    /plugin install comfy-local@comfy-skills
    /plugin install comfy-sdk@comfy-skills
    

**comfy-local** запускает сервер через `uvx`, поэтому `uv` должен быть в PATH, и ему нужен уже запущенный ComfyUI: ComfyUI сам не запускается. Если ComfyUI находится на этом компьютере, запустите его командой `comfy launch` или попросите агента вызвать `launch_comfyui`, и подтвердите готовность через `server_info` перед запуском. `comfy launch` и `launch_comfyui` запускают только локальный ComfyUI. Если ComfyUI удалённый (`COMFYUI_URL` или `COMFYUI_HOST`), запустите его на самом удалённом хосте. В этом случае `server_info` только сообщает цель, не проверяя её. Задания на этом ComfyUI выполняются на этом удалённом ComfyUI, а не на вашей машине. Вызовы партнёрских моделей по-прежнему расходуют кредиты. В репозитории также есть **навыки агентов** (специализированные инструкции для конкретных задач, например актуальные рекомендации по моделям и приёмы построения рабочих процессов) и **вклад сообщества**. Слэш-команды плагина comfy-cloud и подробности настройки см. в [Comfy MCP](https://docs.comfy.org/ru/agent-tools/mcp); список инструментов локального сервера в разделе [локальное подключение Comfy MCP](https://docs.comfy.org/ru/agent-tools/mcp#%D0%BB%D0%BE%D0%BA%D0%B0%D0%BB%D1%8C%D0%BD%D0%BE%D0%B5-%D0%BF%D0%BE%D0%B4%D0%BA%D0%BB%D1%8E%D1%87%D0%B5%D0%BD%D0%B8%D0%B5-comfy-mcp).

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/agent-tools/skills.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/agent-tools/skills)

[Данные и конфиденциальность](https://docs.comfy.org/ru/agent-tools/in-app-agent-data-privacy)
