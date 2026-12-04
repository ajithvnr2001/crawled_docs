---
url: https://docs.comfy.org/de/development/run-workflows/overview/
title: ComfyUI-Workflows ausf\u00fchren: SDKs und Server-APIs - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:28.742861+00:00
---

# ComfyUI-Workflows ausführen: SDKs und Server-APIs - ComfyUI

> Source: https://docs.comfy.org/de/development/run-workflows/overview/

## Auf dieser Seite

Nach oben

  * Hier starten: die Comfy SDKs
  * Was womit funktioniert
  * Welche API sollten Sie verwenden?
  * Erste Schritte
  * Voraussetzungen



Workflows ausführen

# ComfyUI-Workflows ausführen: SDKs und Server-APIs

Seite kopierenSeite kopieren

Welcher Client zum Ausführen von ComfyUI-Workflows passt: Python- und TypeScript-SDK oder reine Server-API, samt Abdeckung je Deployment.

Seite kopierenSeite kopieren

Sobald ComfyUI [irgendwo bereitgestellt](https://docs.comfy.org/de/development/deploy/overview) ist, führt Ihre Anwendung dort Workflows aus: einen Workflow absenden, auf die Ausführung warten, die Ausgänge herunterladen. Diese Seite zeigt, welcher Client für welche Bereitstellung verwendet wird.

## Hier starten: die Comfy SDKs

Für eine neue Integration verwenden Sie die offiziellen **Comfy SDKs** (Python und TypeScript) und die [Comfy API v2](https://docs.comfy.org/de/api-reference/v2/overview), die sie aufrufen. Derselbe Code funktioniert mit jedem Bereitstellungsziel; nur die Basis-URL ändert sich.

## Comfy SDKs

Installieren Sie ein SDK, um Workflows aus Python oder TypeScript abzusenden und Ausgänge herunterzuladen.

## Was womit funktioniert

Bereitstellung| Comfy SDKs / API v2| Hinweise  
---|---|---  
**Comfy API-Bereitstellung**|  Ja| Richten Sie `COMFY_BASE_URL` auf `https://<deployment>.run.comfy.app` und Ihren API-Schlüssel aus  
**Comfy Cloud**|  Ja| Die standardmäßige Basis-URL. Erfordert einen API-Schlüssel und ein kostenpflichtiges Abonnement  
**Selbst gehostet**|  Ja, über den [API-Proxy](https://docs.comfy.org/de/development/comfyui-server/api-proxy)| Ein kleiner Dienst neben ComfyUI stellt die v2-API bereit  
  
Selbst gehostete Instanzen können das SDK auch ganz überspringen und die reine [ComfyUI Server API](https://docs.comfy.org/de/development/comfyui-server/comms_overview) (REST + WebSocket) verwenden. Sie stellt die vollständige lokale Oberfläche bereit, einschließlich Warteschlange und Node-Info, gibt aber keine Kompatibilitätsgarantie über Releases hinweg.

## Welche API sollten Sie verwenden?

| Comfy API v2 + SDKs| v1 Cloud API| ComfyUI Server API  
---|---|---|---  
**Wo sie läuft**|  Comfy API-Bereitstellungen, Comfy Cloud oder selbst gehostet über den API Proxy| Nur Comfy Cloud| Nur selbst gehostet  
**Kompatibilität**|  Versioniert, innerhalb von v2 nur additive Änderungen| Veraltet, Änderungen ohne Ankündigung möglich| Keine Garantie über Releases hinweg  
**Authentifizierung**| `Authorization: Bearer` bei Comfy Cloud und Comfy API-Bereitstellungen. Selbst gehostet: standardmäßig keiner, optional ein statischer Bearer-Token| `X-API-Key`-Header (Comfy-Cloud-Konto)| Keiner (lokal) oder API-Schlüssel für Partner-Nodes  
**Offizielle Clients**|  Python- und TypeScript-SDKs| Keine, Aufruf über HTTP| Keine, Aufruf über HTTP  
**Protokoll**|  REST + SSE| REST + WebSocket| REST + WebSocket  
**Umfang**|  Workflow ausführen und Ergebnisse abrufen| Vollständige Cloud-Oberfläche, einschließlich Modelle und Konto| Vollständige lokale Oberfläche, einschließlich Warteschlange und Node-Info  
**Am besten geeignet für**|  Neue Integrationen, die weiterhin funktionieren sollen| Bestehende Integrationen und Cloud-Funktionen, die v2 noch nicht abdeckt| Volle Kontrolle, eigene Tools für Ihre eigene Instanz  
  
Alle akzeptieren dasselbe Workflow-Format ([API-Format](https://docs.comfy.org/de/development/api-development/workflow-api-format)), sodass Sie Workflows lokal entwickeln und testen und ohne Änderungen in eine andere Bereitstellung verschieben können.

## Erste Schritte

## Comfy SDKs

Führen Sie Workflows aus Python oder TypeScript für jedes Bereitstellungsziel aus.

## API-Proxy für selbst gehostete Instanzen

Stellen Sie die v2-API vor Ihrem eigenen ComfyUI bereit, damit die SDKs darauf zugreifen können.

## Workflow-API-Format

Exportieren Sie Workflows im JSON-Format, das die APIs akzeptieren.

## ComfyUI Server API

Die direkte REST- und WebSocket-API einer selbst gehosteten Instanz.

## Voraussetzungen

  * Einen [API-Schlüssel](https://docs.comfy.org/de/development/api-development/getting-an-api-key) für alles, was Comfy Cloud, eine Comfy API-Bereitstellung oder Partner-Nodes betrifft. Ein rein lokales ComfyUI benötigt keinen.
  * Einen im [API-Format](https://docs.comfy.org/de/development/api-development/workflow-api-format) exportierten Workflow.



War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/development/run-workflows/overview.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/development/run-workflows/overview)

[API-Schlüssel-Integration](https://docs.comfy.org/de/development/comfyui-server/api-key-integration)[Erster Workflow](https://docs.comfy.org/de/development/api-development/quickstart)
