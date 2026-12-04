---
url: https://docs.comfy.org/de/development/comfyui-server/api-proxy/
title: API-Proxy f\u00fcr selbst gehostetes ComfyUI - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:28.210922+00:00
---

# API-Proxy für selbst gehostetes ComfyUI - ComfyUI

> Source: https://docs.comfy.org/de/development/comfyui-server/api-proxy/

## Auf dieser Seite

Nach oben

  * Installieren und ausführen
  * SDK auf den Proxy ausrichten
  * Authentifizierung
  * Nächste Schritte



Workflows ausführen

# API-Proxy für selbst gehostetes ComfyUI

Seite kopierenSeite kopieren

Comfy API v2 vor Ihrem eigenen ComfyUI bereitstellen, damit die offiziellen SDKs Workflows dagegen ausführen

Seite kopierenSeite kopieren

Die [Comfy SDKs](https://docs.comfy.org/de/development/api-development/sdks) sprechen [Comfy API v2](https://docs.comfy.org/de/api-reference/v2/overview). Ein selbst gehostetes ComfyUI stellt v2 über [comfy-api-proxy](https://github.com/Comfy-Org/comfy-api-proxy) bereit, einen kleinen Open-Source-Dienst, der neben Ihrer Instanz läuft.

## Installieren und ausführen
    
    
    pip install comfy-api-proxy
    comfy-api-proxy
    

Standardmäßig leitet der Proxy Anfragen an das ComfyUI auf `127.0.0.1:8188` weiter und stellt die v2-API auf `127.0.0.1:8189` bereit. Mit `--comfyui` und `--port` ändern Sie beides. Starten Sie ihn mit `--comfyui-base-dir /path/to/ComfyUI`, wenn Sie auch Modelldateien in Ihre Installation hochladen möchten.

## SDK auf den Proxy ausrichten

Legen Sie die Basis-URL fest und erstellen Sie den Client wie gewohnt:
    
    
    export COMFY_BASE_URL="http://127.0.0.1:8189"
    

Python

TypeScript
    
    
    from comfy_sdk import Comfy
    
    client = Comfy()
    
    
    
    import { Comfy } from "@comfyorg/sdk";
    
    const client = new Comfy();
    

Alles im [SDK-Leitfaden](https://docs.comfy.org/de/development/api-development/sdks) funktioniert gegen den Proxy genauso wie gegen Comfy Cloud.

## Authentifizierung

Eine Authentifizierung ist standardmäßig nicht erforderlich. Wenn der Proxy mit einem statischen Bearer-Token konfiguriert ist, übergeben Sie dieses Token als API-Schlüssel des SDK: `Comfy(api_key="...")`.

Der Proxy bindet standardmäßig nur an das Loopback-Interface. Wenn Sie ihn über Loopback hinaus verfügbar machen, zum Beispiel vor einem ComfyUI auf einer gemieteten GPU, konfigurieren Sie ein Bearer-Token oder schalten Sie einen authentifizierenden Reverse-Proxy davor.

## Nächste Schritte

  * [Comfy SDKs](https://docs.comfy.org/de/development/api-development/sdks): der Leitfaden zum Client
  * [Comfy API v2-Referenz](https://docs.comfy.org/de/api-reference/v2/overview): der HTTP-Vertrag, den der Proxy bereitstellt
  * [Hosting-Optionen](https://docs.comfy.org/de/development/deploy/self-hosting): wo das ComfyUI dahinter läuft
  * [Designnotizen](https://docs.comfy.org/de/development/api-development/sdks-design#the-local-proxy): warum es den Proxy gibt



War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/development/comfyui-server/api-proxy.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/development/comfyui-server/api-proxy)

[SDKs](https://docs.comfy.org/de/development/api-development/sdks)[Workflow-API-Format](https://docs.comfy.org/de/development/api-development/workflow-api-format)
