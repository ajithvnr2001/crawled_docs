---
url: https://docs.comfy.org/es/agent-tools/skills/
title: Comfy Skills para agentes de programaci\u00f3n - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-17T14:02:06.393143+00:00
---

# Comfy Skills para agentes de programación - ComfyUI

> Source: https://docs.comfy.org/es/agent-tools/skills/

# Comfy Skills para agentes de programación

Copiar páginaCopiar página

Habilidades y plugins para agentes de Comfy, publicados en el repositorio Comfy Skills.

Copiar páginaCopiar página

[**Comfy Skills**](https://github.com/Comfy-Org/comfy-skills) es el hogar de las habilidades y los plugins para agentes de programación. Las habilidades son conocimiento empaquetado que un agente carga bajo demanda: orientación sobre modelos, patrones de flujo de trabajo y comandos listos para usar. El marketplace incluye tres plugins:

Plugin| Qué añade  
---|---  
**comfy-cloud**|  La conexión MCP alojada de Comfy Cloud, además de Agent Skills para chat, Cowork y Claude Code, y los comandos de barra `/comfy-cloud:*`.  
**comfy-local**|  La conexión MCP stdio a tu propia instalación de ComfyUI, lanzada mediante `comfy-cli`, más comandos de barra para generar imágenes y vídeo, buscar plantillas, modelos y nodos, e informar del estado del proyecto de `comfy-cli`.  
**comfy-sdk**|  Orientación para crear aplicaciones con el Comfy SDK y Comfy Router. Sin servidor MCP.  
  
Instala los que necesites en Claude Code:
    
    
    /plugin marketplace add Comfy-Org/comfy-skills
    /plugin install comfy-cloud@comfy-skills
    /plugin install comfy-local@comfy-skills
    /plugin install comfy-sdk@comfy-skills
    

**comfy-local** inicia su servidor con `uvx`, así que `uv` debe estar en el PATH, y necesita un ComfyUI que ya esté en ejecución: ComfyUI no se inicia de forma implícita. Si el ComfyUI está en esta máquina, inícialo con `comfy launch`, o pide al agente que llame a `launch_comfyui`, y confírmalo con `server_info` antes de ejecutar nada. `comfy launch` y `launch_comfyui` solo inician el ComfyUI local. Si apuntas a un ComfyUI remoto con `COMFYUI_URL` o `COMFYUI_HOST`, inícialo en su propio host. En ese caso, `server_info` informa del destino sin comprobarlo. Los trabajos que se ejecutan en ese ComfyUI corren en ese ComfyUI remoto, no en tu propia máquina. Las llamadas a modelos de socios siguen consumiendo créditos. El repositorio también aloja **habilidades de agente** (instrucciones enfocadas en tareas concretas, como las recomendaciones actuales de modelos y el conocimiento para crear flujos de trabajo) y **contribuciones de la comunidad**. Para ver los comandos de barra del plugin comfy-cloud y los detalles de configuración, consulta [Comfy MCP](https://docs.comfy.org/es/agent-tools/mcp); para la lista de herramientas del servidor local, consulta la [conexión local de Comfy MCP](https://docs.comfy.org/es/agent-tools/mcp#conexi%C3%B3n-local-a-comfy-mcp).

¿Esta página le ayudó?

SíNo

[Sugerir cambios](https://github.com/comfy-org/docs/edit/main/es/agent-tools/skills.mdx)[Reportar problema](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/es/agent-tools/skills)

[Datos y privacidad](https://docs.comfy.org/es/agent-tools/in-app-agent-data-privacy)
