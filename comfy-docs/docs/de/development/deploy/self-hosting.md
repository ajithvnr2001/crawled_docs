---
url: https://docs.comfy.org/de/development/deploy/self-hosting/
title: ComfyUI selbst hosten: Bare Metal, GPU-Cloud und Docker - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:28.788185+00:00
---

# ComfyUI selbst hosten: Bare Metal, GPU-Cloud und Docker - ComfyUI

> Source: https://docs.comfy.org/de/development/deploy/self-hosting/

## Auf dieser Seite

Nach oben

  * Eigene Hardware
  * GPU-Cloud-Anbieter
  * Docker-Images aus der Community
  * Nächster Schritt: Workflows dagegen ausführen



Self-Hosting

# ComfyUI selbst hosten: Bare Metal, GPU-Cloud und Docker

Seite kopierenSeite kopieren

ComfyUI selbst betreiben und als API ansprechen: eigene Hardware, gemietete GPU-Pods von Runpod oder Vast.ai oder Community-Docker-Images.

Seite kopierenSeite kopieren

Selbst hosten bedeutet, ComfyUI selbst zu betreiben und als API anzusprechen. Sie verwalten die Hardware, die Modelle und die Custom Nodes und erhalten dafür die volle Kontrolle: jede GPU, jedes Modell, jedes Node-Paket, und Ihre Daten verlassen Ihre Infrastruktur nie. ComfyUI läuft standardmäßig als HTTP-Server, daher ist jede funktionierende Installation bereits ein API-Endpunkt. Die folgenden Optionen unterscheiden sich nur darin, wo diese Installation liegt.

## Eigene Hardware

Das einfachste Deployment ist der Rechner vor Ihnen. Installieren Sie ComfyUI, und es stellt sofort `http://127.0.0.1:8188` bereit:

  * [Manuelle Installation](https://docs.comfy.org/de/installation/manual_install) für Linux, macOS und Windows und die Standardwahl für Server
  * [Comfy Desktop](https://docs.comfy.org/de/installation/desktop/overview) oder der [portable Windows-Build](https://docs.comfy.org/de/installation/comfyui_portable_windows) für die lokale Entwicklung

Für den Headless-Betrieb (ohne Browser) oder um auf einer anderen als der Standardadresse zu lauschen, siehe die [Server-Startparameter](https://docs.comfy.org/de/development/comfyui-server/startup-flags). Zum Beispiel:
    
    
    python main.py --listen 0.0.0.0 --port 8188
    

Der ComfyUI-Server hat standardmäßig keine Authentifizierung. Binden Sie ihn nur in einem vertrauenswürdigen Netzwerk an eine Nicht-Loopback-Adresse, oder schalten Sie einen Reverse-Proxy mit Authentifizierung davor.

## GPU-Cloud-Anbieter

Wenn Sie keine eigene GPU besitzen, können Sie eine mieten und ComfyUI darauf betreiben. Häufig von der Community genutzte Anbieter sind:

  * **[Runpod](https://www.runpod.io)** : GPU-Pods mit vorkonfigurierten ComfyUI-Vorlagen aus der Community.
  * **[Vast.ai](https://vast.ai)** : ein GPU-Marktplatz; auch hier gibt es ComfyUI-Vorlagen aus der Community.

Bei diesen Anbietern starten Sie typischerweise von einer Vorlage oder einem Image aus der Community und fügen dann Ihre Modelle und Custom Nodes hinzu. Das Ergebnis ist ein normales selbst gehostetes ComfyUI mit einer öffentlichen URL oder einem SSH-Tunnel davor.

Diese Vorlagen werden von der Community gepflegt und nicht vom ComfyUI-Team veröffentlicht oder unterstützt. Prüfen Sie, was eine Vorlage installiert, bevor Sie Zugangsdaten oder private Modelle darauf verwenden.

Wenn Sie eine verwaltete Version dieses Workflows möchten, folgen Sie [Custom Builds](https://docs.comfy.org/de/development/deploy/cloud-custom-builds), um ihn auf Comfy Cloud zu erstellen und bereitzustellen.

## Docker-Images aus der Community

**Docker:** ComfyUI stellt kein offizielles Docker-Image bereit. Wenn Sie ComfyUI in einem Container ausführen möchten, können Sie von der Community gepflegte Images von [Docker Hub](https://hub.docker.com/search?q=comfyui) verwenden. Diese Images werden **nicht offiziell von Comfy-Org gepflegt** und vom ComfyUI-Team nicht unterstützt. Die Verwendung erfolgt auf eigenes Risiko.

Ein containerisiertes ComfyUI verhält sich wie jede andere selbst gehostete Installation: Geben Sie den Server-Port frei und sprechen Sie es wie gewohnt an.

## Nächster Schritt: Workflows dagegen ausführen

Ein selbst gehostetes Deployment lässt sich auf zwei Arten ansprechen:

## Comfy SDKs + API Proxy

Verwenden Sie die offiziellen SDKs mit Ihrer Instanz. Der API Proxy, ein kleiner Dienst, der neben ComfyUI läuft, stellt Comfy API v2 bereit.

## ComfyUI Server API

Rufen Sie die reine REST- und WebSocket-API direkt auf, ohne zusätzlichen Dienst. Voller lokaler Funktionsumfang, aber keine Kompatibilitätsgarantie über Releases hinweg.

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/development/deploy/self-hosting.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/development/deploy/self-hosting)

[Nutzung und Limits](https://docs.comfy.org/de/development/deploy/cloud-usage)[Hosting-Optionen](https://docs.comfy.org/de/development/deploy/self-hosting)
