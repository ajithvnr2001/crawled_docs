---
url: https://docs.comfy.org/de/development/cloud/openapi/
title: OpenAPI-Spezifikation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:44:55.413499+00:00
---

# OpenAPI-Spezifikation - ComfyUI

> Source: https://docs.comfy.org/de/development/cloud/openapi/

## Auf dieser Seite

Nach oben

  * Comfy Cloud API-Spezifikation
  * Interaktive API-Referenz
  * Die Spezifikation verwenden
  * Herunterladen
  * Authentifizierung
    * API-Schlüssel erhalten
    * API-Schlüssel verwenden
  * Basis-URL
  * WebSocket-Verbindung



v1 Cloud API (veraltet)

# OpenAPI-Spezifikation

Seite kopierenSeite kopieren

Maschinenlesbare OpenAPI-Spezifikation für die Comfy Cloud API

Seite kopierenSeite kopieren

**Veraltet:** Die v1 Cloud API ist zugunsten der [Comfy API v2](https://docs.comfy.org/de/api-reference/v2/overview) veraltet. Endpunkte, Anfrage- und Antwortformate sowie das Verhalten können ohne vorherige Ankündigung geändert werden.

# Comfy Cloud API-Spezifikation

Diese Seite bietet die vollständige OpenAPI 3.0-Spezifikation für die Comfy Cloud API.

**Abonnement erforderlich:** Das Ausführen von Workflows über die API erfordert ein aktives Comfy Cloud-Abonnement. Weitere Informationen finden Sie unter [Preispläne](https://www.comfy.org/cloud/pricing?utm_source=docs&utm_campaign=cloud-api).

## Interaktive API-Referenz

Erkunden Sie die gesamte API mit der interaktiven Dokumentation:

## Cloud API-Referenz

Endpunkte durchsuchen, Schemas anzeigen und Anfragen ausprobieren

## Die Spezifikation verwenden

Die OpenAPI-Spezifikation können Sie für folgende Zwecke nutzen:

  * **Client-Bibliotheken generieren** in jeder Sprache mit Tools wie [OpenAPI Generator](https://openapi-generator.tech/)
  * **In API-Tools importieren** wie Postman, Insomnia oder Paw
  * **Dokumentation generieren** mit Tools wie Redoc oder Swagger UI
  * **Anfragen validieren** in Ihrer Anwendung



## Herunterladen

Sie können die reine OpenAPI-Spezifikationsdatei herunterladen:

## openapi-cloud.yaml

Laden Sie die OpenAPI 3.0-Spezifikation herunter

## Authentifizierung

Alle API-Anfragen erfordern einen API-Schlüssel, der im Header `X-API-Key` übergeben wird.

### API-Schlüssel erhalten

Schritt-für-Schritt-Anweisungen mit Screenshots finden Sie unter [API-Schlüssel erhalten](https://docs.comfy.org/de/development/api-development/getting-an-api-key).

### API-Schlüssel verwenden
    
    
    X-API-Key: your-api-key
    

## Basis-URL

Umgebung| URL  
---|---  
Produktion| `https://cloud.comfy.org`  
  
## WebSocket-Verbindung

Für Echtzeit-Aktualisierungen stellen Sie eine Verbindung zum WebSocket-Endpunkt her:
    
    
    wss://cloud.comfy.org/ws?clientId={uuid}&token={api_key}
    

Nachrichtentypen und deren Verarbeitung finden Sie in der [Cloud API-Referenz](https://docs.comfy.org/de/development/cloud/api-reference#websocket-for-real-time-progress).

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/development/cloud/openapi.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/development/cloud/openapi)

[Codebeispiele](https://docs.comfy.org/de/development/cloud/api-reference)[Get information about current prompt executions](https://docs.comfy.org/de/api-reference/cloud/workflow/get-information-about-current-prompt-executions)
