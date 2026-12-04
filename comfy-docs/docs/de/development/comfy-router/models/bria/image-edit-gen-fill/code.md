---
url: https://docs.comfy.org/de/development/comfy-router/models/bria/image-edit-gen-fill/code/
title: Image Edit Gen Fill mit Comfy Router verwenden - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:44:59.512528+00:00
---

# Image Edit Gen Fill mit Comfy Router verwenden - ComfyUI

> Source: https://docs.comfy.org/de/development/comfy-router/models/bria/image-edit-gen-fill/code/

## Auf dieser Seite

Nach oben

  * Schnellstart
  * Schema
    * Eingaben
    * Ausgaben
  * Beispiele
    * Eingaben
    * Ausgaben
  * Bevor Sie live gehen



Bria

# Image Edit Gen Fill mit Comfy Router verwenden

Seite kopierenSeite kopieren

Rufen Sie bria/image-edit-gen-fill über Comfy Router auf: Endpunkt, Anfrageform und die von Router zurückgegebene Antwort.

Seite kopierenSeite kopieren

API-Referenz für `bria/image-edit-gen-fill`, bereitgestellt von Comfy Router von Bria. **Eingabe:** Bild, Text · **Ausgabe:** Bild

## Schnellstart

Erstellen Sie einen Schlüssel in [Ihrem Comfy Workspace](https://platform.comfy.org/profile/api-keys?onboarding=router) und exportieren Sie ihn als `COMFY_API_KEY`. Die Python- und TypeScript-Snippets verwenden die Comfy SDKs (`pip install comfy-sdk` und `npm install @comfyorg/sdk`); das cURL-Snippet ist derselbe Aufruf über reines HTTP. **Modell-ID:** `bria/image-edit-gen-fill` **Endpunkt:** `POST https://api.comfy.org/v2/models/bria/image-edit-gen-fill`

  * Auf das Ergebnis warten

  * In die Warteschlange und später abholen




Python

TypeScript

cURL
    
    
    from comfy_sdk import Comfy
    
    # Liest COMFY_API_KEY aus der Umgebung.
    # Das SDK erstellt automatisch einen Idempotency-Key und verwendet ihn für automatische Wiederholungsversuche erneut.
    with Comfy() as client:
        result = client.models.run(
            "bria/image-edit-gen-fill",
            {
                "image": "iVBORw0KGgoAAAANSUhEUgAAAQAAAAEACAIAAADTED8xAAAC2klEQVR42u3TQQ0AQAgEMeTgX8W5gi8OjoROVgGhUdLhwgkEgASABIAEgASABIAEgASABIAEgASABIAEgASABIAEgASABIAEgASABIAEgASABIAEgASABIAEgASABIAEgASABIAEgASABIAEgASABIAEgASABIAEgASABIAEgASABIAEgASABIAAkACQAJAAkACQAJAAkACQAJAAkACQAFjSy7SPAwAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAADAAADAAADAAADAAADAAADAAADAAADAAADAAADAAADAAADAAADAAADAAADAAADAAADAAADAAADAAADAAADAAADAAADAAADAAADAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA8IIAAGAAAGAAAGAAAGAAAGAAAGAAAGAAAGAAAGAAAGAAAGAAAGAAAGAAAGAAAGAAAGAAAGAAAGAAAGAAAGAAAGAAAGAAAGAAAGAAAGAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAASABIAEgASABIAEgASABIAEgASABIAEgASABIAAgACQAJAAkACQAJAAkACQAJAAkACQAJAAkACQAJAAkACQAJAAkACQAJAAkACQAJAAkACQAJAAkACQAJAAkACQAJAAkACQAJAAkACQAJAAkACQAJAAkACQAJAAkACQAJAAkAadSRm+WukYdfewAAAABJRU5ErkJggg==",
                "mask": "iVBORw0KGgoAAAANSUhEUgAAAQAAAAEACAIAAADTED8xAAAB+klEQVR42u3TMQEAAAzCMPyb3l4c8CQa2gQAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAJg7phRoAANgAANgAANgAANgAANgAANgAANgAANgAANgAANgAANgAANgAANgAANgAANgAANgAANgAANgAANgAANgAANgAANgAANgAANgAANgAAMYAAMYAAMYAAMYAAMYAAMYAAMYAAMYAAMYAAMYAAMYAAMYAAMYAAMYAAMYAAMYAAMYAAMYAAMYAAMYAAMYAAMYAAMYAAMYAAMYAAMYwAAYwAAYwAAYwAAYwAAYwAAYwAAYwAAYwAAYwAAYwAAYwAAYwAAYwAAYwAAYwAAYwAAYwAAYwAAYwAAYwAAYwAAYwAAYwAAYwAAYwABI0AAGwAAGwAAGwAAGwAAGwAAGwAAGwAAGwAAGwAAGwAAGwAAGwAAGwAAGwAAGwAAGwAAGwAAGwAAGwAAGwAAGwAAGwAAGwAAGwAAGwAAGMAAGMAAGMAAGMAAGMAAGMAAGMAAGMAAGMAAGMAAGMAAGMAAGMAAGMAAGMAAGMAAGMAAGMAAGMAAGMAAGMAAGMAAGMAAGMAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAFAeuAhLMg9zyQgAAAAASUVORK5CYII=",
                "prompt": "a small green leaf",
            },
        )
    
    print(result)
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Liest COMFY_API_KEY aus der Umgebung.
    // Das SDK erstellt automatisch einen Idempotency-Key und verwendet ihn für automatische Wiederholungsversuche erneut.
    const { data } = await comfy.models.run("bria/image-edit-gen-fill", {
      image: "iVBORw0KGgoAAAANSUhEUgAAAQAAAAEACAIAAADTED8xAAAC2klEQVR42u3TQQ0AQAgEMeTgX8W5gi8OjoROVgGhUdLhwgkEgASABIAEgASABIAEgASABIAEgASABIAEgASABIAEgASABIAEgASABIAEgASABIAEgASABIAEgASABIAEgASABIAEgASABIAEgASABIAEgASABIAEgASABIAEgASABIAEgASABIAAkACQAJAAkACQAJAAkACQAJAAkACQAFjSy7SPAwAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAADAAADAAADAAADAAADAAADAAADAAADAAADAAADAAADAAADAAADAAADAAADAAADAAADAAADAAADAAADAAADAAADAAADAAADAAADAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA8IIAAGAAAGAAAGAAAGAAAGAAAGAAAGAAAGAAAGAAAGAAAGAAAGAAAGAAAGAAAGAAAGAAAGAAAGAAAGAAAGAAAGAAAGAAAGAAAGAAAGAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAASABIAEgASABIAEgASABIAEgASABIAEgASABIAAgACQAJAAkACQAJAAkACQAJAAkACQAJAAkACQAJAAkACQAJAAkACQAJAAkACQAJAAkACQAJAAkACQAJAAkACQAJAAkACQAJAAkACQAJAAkACQAJAAkACQAJAAkACQAJAAkAadSRm+WukYdfewAAAABJRU5ErkJggg==",
      mask: "iVBORw0KGgoAAAANSUhEUgAAAQAAAAEACAIAAADTED8xAAAB+klEQVR42u3TMQEAAAzCMPyb3l4c8CQa2gQAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAJg7phRoAANgAANgAANgAANgAANgAANgAANgAANgAANgAANgAANgAANgAANgAANgAANgAANgAANgAANgAANgAANgAANgAANgAANgAANgAANgAAMYAAMYAAMYAAMYAAMYAAMYAAMYAAMYAAMYAAMYAAMYAAMYAAMYAAMYAAMYAAMYAAMYAAMYAAMYAAMYAAMYAAMYAAMYAAMYAAMYAAMYwAAYwAAYwAAYwAAYwAAYwAAYwAAYwAAYwAAYwAAYwAAYwAAYwAAYwAAYwAAYwAAYwAAYwAAYwAAYwAAYwAAYwAAYwAAYwAAYwAAYwABI0AAGwAAGwAAGwAAGwAAGwAAGwAAGwAAGwAAGwAAGwAAGwAAGwAAGwAAGwAAGwAAGwAAGwAAGwAAGwAAGwAAGwAAGwAAGwAAGwAAGwAAGMAAGMAAGMAAGMAAGMAAGMAAGMAAGMAAGMAAGMAAGMAAGMAAGMAAGMAAGMAAGMAAGMAAGMAAGMAAGMAAGMAAGMAAGMAAGMAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAFAeuAhLMg9zyQgAAAAASUVORK5CYII=",
      prompt: "a small green leaf",
    });
    
    console.log(data);
    
    
    
    curl https://api.comfy.org/v2/models/bria/image-edit-gen-fill \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"image\": \"iVBORw0KGgoAAAANSUhEUgAAAQAAAAEACAIAAADTED8xAAAC2klEQVR42u3TQQ0AQAgEMeTgX8W5gi8OjoROVgGhUdLhwgkEgASABIAEgASABIAEgASABIAEgASABIAEgASABIAEgASABIAEgASABIAEgASABIAEgASABIAEgASABIAEgASABIAEgASABIAEgASABIAEgASABIAEgASABIAEgASABIAEgASABIAAkACQAJAAkACQAJAAkACQAJAAkACQAFjSy7SPAwAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAADAAADAAADAAADAAADAAADAAADAAADAAADAAADAAADAAADAAADAAADAAADAAADAAADAAADAAADAAADAAADAAADAAADAAADAAADAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA8IIAAGAAAGAAAGAAAGAAAGAAAGAAAGAAAGAAAGAAAGAAAGAAAGAAAGAAAGAAAGAAAGAAAGAAAGAAAGAAAGAAAGAAAGAAAGAAAGAAAGAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAASABIAEgASABIAEgASABIAEgASABIAEgASABIAAgACQAJAAkACQAJAAkACQAJAAkACQAJAAkACQAJAAkACQAJAAkACQAJAAkACQAJAAkACQAJAAkACQAJAAkACQAJAAkACQAJAAkACQAJAAkACQAJAAkACQAJAAkACQAJAAkAadSRm+WukYdfewAAAABJRU5ErkJggg==\", \"mask\": \"iVBORw0KGgoAAAANSUhEUgAAAQAAAAEACAIAAADTED8xAAAB+klEQVR42u3TMQEAAAzCMPyb3l4c8CQa2gQAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAJg7phRoAANgAANgAANgAANgAANgAANgAANgAANgAANgAANgAANgAANgAANgAANgAANgAANgAANgAANgAANgAANgAANgAANgAANgAANgAANgAAMYAAMYAAMYAAMYAAMYAAMYAAMYAAMYAAMYAAMYAAMYAAMYAAMYAAMYAAMYAAMYAAMYAAMYAAMYAAMYAAMYAAMYAAMYAAMYAAMYAAMYwAAYwAAYwAAYwAAYwAAYwAAYwAAYwAAYwAAYwAAYwAAYwAAYwAAYwAAYwAAYwAAYwAAYwAAYwAAYwAAYwAAYwAAYwAAYwAAYwAAYwABI0AAGwAAGwAAGwAAGwAAGwAAGwAAGwAAGwAAGwAAGwAAGwAAGwAAGwAAGwAAGwAAGwAAGwAAGwAAGwAAGwAAGwAAGwAAGwAAGwAAGwAAGMAAGMAAGMAAGMAAGMAAGMAAGMAAGMAAGMAAGMAAGMAAGMAAGMAAGMAAGMAAGMAAGMAAGMAAGMAAGMAAGMAAGMAAGMAAGMAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAFAeuAhLMg9zyQgAAAAASUVORK5CYII=\", \"prompt\": \"a small green leaf\"}"
    

Derselbe Body, gesendet an `POST https://api.comfy.org/v2/models/bria/image-edit-gen-fill/requests`. Router antwortet mit `201` und einer `request_id`, sobald der Lauf angenommen wird, und das Ergebnis wird abgeholt, sobald es bereit ist, aus diesem Prozess oder aus einem anderen. [Zustellung über die Warteschlange](https://docs.comfy.org/de/development/comfy-router/queue) beschreibt Status, Abbruch und Abholung im Einzelnen.

Python

TypeScript

cURL
    
    
    import asyncio
    from comfy_sdk import AsyncComfy
    
    # Liest COMFY_API_KEY aus der Umgebung.
    # Jeder submit()-Aufruf erzeugt seinen eigenen Idempotency-Key und verwendet ihn für automatische Wiederholungsversuche erneut.
    async def main():
        async with AsyncComfy() as client:
            handle = await client.models.submit(
                "bria/image-edit-gen-fill",
                {
                    "image": "iVBORw0KGgoAAAANSUhEUgAAAQAAAAEACAIAAADTED8xAAAC2klEQVR42u3TQQ0AQAgEMeTgX8W5gi8OjoROVgGhUdLhwgkEgASABIAEgASABIAEgASABIAEgASABIAEgASABIAEgASABIAEgASABIAEgASABIAEgASABIAEgASABIAEgASABIAEgASABIAEgASABIAEgASABIAEgASABIAEgASABIAEgASABIAAkACQAJAAkACQAJAAkACQAJAAkACQAFjSy7SPAwAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAADAAADAAADAAADAAADAAADAAADAAADAAADAAADAAADAAADAAADAAADAAADAAADAAADAAADAAADAAADAAADAAADAAADAAADAAADAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA8IIAAGAAAGAAAGAAAGAAAGAAAGAAAGAAAGAAAGAAAGAAAGAAAGAAAGAAAGAAAGAAAGAAAGAAAGAAAGAAAGAAAGAAAGAAAGAAAGAAAGAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAASABIAEgASABIAEgASABIAEgASABIAEgASABIAAgACQAJAAkACQAJAAkACQAJAAkACQAJAAkACQAJAAkACQAJAAkACQAJAAkACQAJAAkACQAJAAkACQAJAAkACQAJAAkACQAJAAkACQAJAAkACQAJAAkACQAJAAkACQAJAAkAadSRm+WukYdfewAAAABJRU5ErkJggg==",
                    "mask": "iVBORw0KGgoAAAANSUhEUgAAAQAAAAEACAIAAADTED8xAAAB+klEQVR42u3TMQEAAAzCMPyb3l4c8CQa2gQAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAJg7phRoAANgAANgAANgAANgAANgAANgAANgAANgAANgAANgAANgAANgAANgAANgAANgAANgAANgAANgAANgAANgAANgAANgAANgAANgAANgAAMYAAMYAAMYAAMYAAMYAAMYAAMYAAMYAAMYAAMYAAMYAAMYAAMYAAMYAAMYAAMYAAMYAAMYAAMYAAMYAAMYAAMYAAMYAAMYAAMYAAMYwAAYwAAYwAAYwAAYwAAYwAAYwAAYwAAYwAAYwAAYwAAYwAAYwAAYwAAYwAAYwAAYwAAYwAAYwAAYwAAYwAAYwAAYwAAYwAAYwAAYwABI0AAGwAAGwAAGwAAGwAAGwAAGwAAGwAAGwAAGwAAGwAAGwAAGwAAGwAAGwAAGwAAGwAAGwAAGwAAGwAAGwAAGwAAGwAAGwAAGwAAGwAAGMAAGMAAGMAAGMAAGMAAGMAAGMAAGMAAGMAAGMAAGMAAGMAAGMAAGMAAGMAAGMAAGMAAGMAAGMAAGMAAGMAAGMAAGMAAGMAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAFAeuAhLMg9zyQgAAAAASUVORK5CYII=",
                    "prompt": "a small green leaf",
                },
            )
            print("request_id:", handle.request_id)  # zusammen mit der Modell-ID alles, was ein anderer Prozess benötigt
    
            # Abfragen, bis die Anfrage abgeschlossen ist, und dabei die vom Server genannte Retry-After-Zeit abwarten.
            async for update in handle.iter_events():
                print(update.status, update.queue_position)
    
            # Die eigene Payload des Anbieters, derselbe Wert, den models.run() zurückgibt.
            # Eine fehlgeschlagene oder abgebrochene Anfrage löst hier den typisierten Router-Fehler aus.
            result = await handle.get()
    
        print(result)
    
    asyncio.run(main())
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Liest COMFY_API_KEY aus der Umgebung.
    // Jeder submit()-Aufruf erzeugt seinen eigenen Idempotency-Key und verwendet ihn für automatische Wiederholungsversuche erneut.
    const handle = await comfy.models.submit("bria/image-edit-gen-fill", {
      image: "iVBORw0KGgoAAAANSUhEUgAAAQAAAAEACAIAAADTED8xAAAC2klEQVR42u3TQQ0AQAgEMeTgX8W5gi8OjoROVgGhUdLhwgkEgASABIAEgASABIAEgASABIAEgASABIAEgASABIAEgASABIAEgASABIAEgASABIAEgASABIAEgASABIAEgASABIAEgASABIAEgASABIAEgASABIAEgASABIAEgASABIAEgASABIAAkACQAJAAkACQAJAAkACQAJAAkACQAFjSy7SPAwAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAADAAADAAADAAADAAADAAADAAADAAADAAADAAADAAADAAADAAADAAADAAADAAADAAADAAADAAADAAADAAADAAADAAADAAADAAADAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA8IIAAGAAAGAAAGAAAGAAAGAAAGAAAGAAAGAAAGAAAGAAAGAAAGAAAGAAAGAAAGAAAGAAAGAAAGAAAGAAAGAAAGAAAGAAAGAAAGAAAGAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAASABIAEgASABIAEgASABIAEgASABIAEgASABIAAgACQAJAAkACQAJAAkACQAJAAkACQAJAAkACQAJAAkACQAJAAkACQAJAAkACQAJAAkACQAJAAkACQAJAAkACQAJAAkACQAJAAkACQAJAAkACQAJAAkACQAJAAkACQAJAAkAadSRm+WukYdfewAAAABJRU5ErkJggg==",
      mask: "iVBORw0KGgoAAAANSUhEUgAAAQAAAAEACAIAAADTED8xAAAB+klEQVR42u3TMQEAAAzCMPyb3l4c8CQa2gQAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAJg7phRoAANgAANgAANgAANgAANgAANgAANgAANgAANgAANgAANgAANgAANgAANgAANgAANgAANgAANgAANgAANgAANgAANgAANgAANgAANgAAMYAAMYAAMYAAMYAAMYAAMYAAMYAAMYAAMYAAMYAAMYAAMYAAMYAAMYAAMYAAMYAAMYAAMYAAMYAAMYAAMYAAMYAAMYAAMYAAMYAAMYwAAYwAAYwAAYwAAYwAAYwAAYwAAYwAAYwAAYwAAYwAAYwAAYwAAYwAAYwAAYwAAYwAAYwAAYwAAYwAAYwAAYwAAYwAAYwAAYwAAYwABI0AAGwAAGwAAGwAAGwAAGwAAGwAAGwAAGwAAGwAAGwAAGwAAGwAAGwAAGwAAGwAAGwAAGwAAGwAAGwAAGwAAGwAAGwAAGwAAGwAAGwAAGMAAGMAAGMAAGMAAGMAAGMAAGMAAGMAAGMAAGMAAGMAAGMAAGMAAGMAAGMAAGMAAGMAAGMAAGMAAGMAAGMAAGMAAGMAAGMAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAFAeuAhLMg9zyQgAAAAASUVORK5CYII=",
      prompt: "a small green leaf",
    });
    console.log("requestId:", handle.requestId); // zusammen mit der Modell-ID alles, was ein anderer Prozess benötigt
    
    // Abfragen, bis die Anfrage abgeschlossen ist, und dabei die vom Server genannte Retry-After-Zeit abwarten.
    for await (const update of handle.events()) {
      console.log(update.status, update.queuePosition);
    }
    
    // Dasselbe Ergebnis, das models.run() zurückgibt. Eine fehlgeschlagene oder abgebrochene Anfrage wird hier abgelehnt.
    const result = await handle.get();
    
    console.log(result.data);
    
    
    
    # 1. Absenden. Router antwortet mit 201 und request_id, status_url, response_url und cancel_url.
    curl https://api.comfy.org/v2/models/bria/image-edit-gen-fill/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"image\": \"iVBORw0KGgoAAAANSUhEUgAAAQAAAAEACAIAAADTED8xAAAC2klEQVR42u3TQQ0AQAgEMeTgX8W5gi8OjoROVgGhUdLhwgkEgASABIAEgASABIAEgASABIAEgASABIAEgASABIAEgASABIAEgASABIAEgASABIAEgASABIAEgASABIAEgASABIAEgASABIAEgASABIAEgASABIAEgASABIAEgASABIAEgASABIAAkACQAJAAkACQAJAAkACQAJAAkACQAFjSy7SPAwAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAADAAADAAADAAADAAADAAADAAADAAADAAADAAADAAADAAADAAADAAADAAADAAADAAADAAADAAADAAADAAADAAADAAADAAADAAADAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA8IIAAGAAAGAAAGAAAGAAAGAAAGAAAGAAAGAAAGAAAGAAAGAAAGAAAGAAAGAAAGAAAGAAAGAAAGAAAGAAAGAAAGAAAGAAAGAAAGAAAGAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAASABIAEgASABIAEgASABIAEgASABIAEgASABIAAgACQAJAAkACQAJAAkACQAJAAkACQAJAAkACQAJAAkACQAJAAkACQAJAAkACQAJAAkACQAJAAkACQAJAAkACQAJAAkACQAJAAkACQAJAAkACQAJAAkACQAJAAkACQAJAAkAadSRm+WukYdfewAAAABJRU5ErkJggg==\", \"mask\": \"iVBORw0KGgoAAAANSUhEUgAAAQAAAAEACAIAAADTED8xAAAB+klEQVR42u3TMQEAAAzCMPyb3l4c8CQa2gQAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAJg7phRoAANgAANgAANgAANgAANgAANgAANgAANgAANgAANgAANgAANgAANgAANgAANgAANgAANgAANgAANgAANgAANgAANgAANgAANgAANgAAMYAAMYAAMYAAMYAAMYAAMYAAMYAAMYAAMYAAMYAAMYAAMYAAMYAAMYAAMYAAMYAAMYAAMYAAMYAAMYAAMYAAMYAAMYAAMYAAMYAAMYwAAYwAAYwAAYwAAYwAAYwAAYwAAYwAAYwAAYwAAYwAAYwAAYwAAYwAAYwAAYwAAYwAAYwAAYwAAYwAAYwAAYwAAYwAAYwAAYwAAYwABI0AAGwAAGwAAGwAAGwAAGwAAGwAAGwAAGwAAGwAAGwAAGwAAGwAAGwAAGwAAGwAAGwAAGwAAGwAAGwAAGwAAGwAAGwAAGwAAGwAAGwAAGMAAGMAAGMAAGMAAGMAAGMAAGMAAGMAAGMAAGMAAGMAAGMAAGMAAGMAAGMAAGMAAGMAAGMAAGMAAGMAAGMAAGMAAGMAAGMAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAFAeuAhLMg9zyQgAAAAASUVORK5CYII=\", \"prompt\": \"a small green leaf\"}"
    
    # 2. Abfragen, bis der Status COMPLETED ist, und dabei die in jeder Antwort genannten Retry-After-Sekunden abwarten.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/bria/image-edit-gen-fill/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Abholen. 200 mit der nativen Ausgabe des Modells, 202 mit dem Status-Body, solange es noch läuft.
    curl https://api.comfy.org/v2/models/bria/image-edit-gen-fill/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Schema

### Eingaben

image

string

erforderlich

Das zu bearbeitende Bild. Unterstützte Eingabetypen sind ein Base64-kodierter String oder eine URL, die auf eine öffentlich erreichbare Bilddatei verweist. Akzeptierte Formate: JPEG, JPG, PNG, WEBP.

mask

string

erforderlich

Die Maskierung, die den zu füllenden Bereich definiert. Base64-kodierter String oder URL, die auf eine öffentlich erreichbare Bilddatei verweist. Weiße Pixel (255) markieren den Bereich, in den generiert wird, schwarze Pixel (0) bleiben erhalten.

negative_prompt

string

Ein Text-Prompt, der Konzepte, Stile oder Objekte angibt, die aus dem generierten Bereich ausgeschlossen werden sollen.

preserve_alpha

boolean

Legt fest, ob teilweise transparente Bereiche des Eingabebilds in der Ausgabe erhalten bleiben.

prompt

string

erforderlich

Textbeschreibung dessen, was innerhalb des maskierten Bereichs generiert werden soll.

prompt_content_moderation

boolean

Wenn aktiviert, wird eine Inhaltsmoderation auf den Prompt angewendet. Gibt 422 zurück, wenn der Prompt die Moderation nicht besteht.

refine_prompt

boolean

Bei true (Standard) wird der Prompt automatisch für optimale Generierungsergebnisse angepasst.

seed

integer

Seed für eine deterministische Generierung. Wird er weggelassen, wird ein zufälliger Seed verwendet.

sync

boolean

Muss false sein oder weggelassen werden. Brias synchroner Modus (true) wird abgelehnt statt weitergeleitet, sowohl auf Comfy Router als auch auf der eigenen `/proxy/`-Route dieser Operation: Comfy Router legt den Rückgabemodus vor dem Dispatch fest und fragt das Ergebnis innerhalb des Aufrufs ab, und die `/proxy/`-Route gibt die request_id und status_url zum Abfragen zurück.

visual_input_content_moderation

boolean

Wenn aktiviert, wird eine Inhaltsmoderation auf die visuelle Eingabe angewendet. Gibt 422 zurück, wenn das Bild die Moderation nicht besteht.

visual_output_content_moderation

boolean

Wenn aktiviert, wird eine Inhaltsmoderation auf die visuelle Ausgabe angewendet. Gibt 422 zurück, wenn die Ausgabe die Moderation nicht besteht.

Generiert aus dem Schema, das der Router unter `GET /v2/models/bria/image-edit-gen-fill/openapi.json` bereitstellt, demselben Dokument, gegen das er einen Aufruf validiert, bevor die Anfrage den Anbieter erreicht.

### Ausgaben

error

object

Fehlerobjekt (nur vorhanden, wenn status ERROR ist)

error.code

integer

Fehlercode.

error.details

string

Zusätzliche Fehlerdetails.

error.message

string

Fehlermeldung.

request_id

string

Eindeutige Kennung der Anfrage.

result

object

Ergebnisobjekt (nur vorhanden, wenn status COMPLETED ist)

result.image_url

string

URL des generierten/bearbeiteten Bilds.

result.prompt

string

Ursprünglicher Prompt.

result.refined_prompt

string

Verfeinerte Version des Prompts oder null bei einer COMPLETED-Generierung, die Bria nicht verfeinert hat. Nullable, weil der Schlüssel VORHANDEN ist und null trägt, statt weggelassen zu werden; live auf bria/image-edit-gen-fill beobachtet.

result.seed

integer

Für die Generierung verwendeter Seed.

result.structured_instruction

string

Die strukturierte Instruktion, ein als String serialisiertes JSON-Dokument, das `/v2/structured_instruction/generate` zurückgibt. Diese Operation füllt keine der beiden URLs.

result.structured_prompt

string

Der detaillierte strukturierte Prompt als JSON.

result.video_url

string

URL des generierten Videos.

status

string

Aktueller Status der Anfrage.Mögliche Werte: `IN_PROGRESS`, `COMPLETED`, `ERROR`, `UNKNOWN`

## Beispiele

### Eingaben
    
    
    {
      "image": "iVBORw0KGgoAAAANSUhEUgAAAQAAAAEACAIAAADTED8xAAAC2klEQVR42u3TQQ0AQAgEMeTgX8W5gi8OjoROVgGhUdLhwgkEgASABIAEgASABIAEgASABIAEgASABIAEgASABIAEgASABIAEgASABIAEgASABIAEgASABIAEgASABIAEgASABIAEgASABIAEgASABIAEgASABIAEgASABIAEgASABIAEgASABIAAkACQAJAAkACQAJAAkACQAJAAkACQAFjSy7SPAwAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAADAAADAAADAAADAAADAAADAAADAAADAAADAAADAAADAAADAAADAAADAAADAAADAAADAAADAAADAAADAAADAAADAAADAAADAAADAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA8IIAAGAAAGAAAGAAAGAAAGAAAGAAAGAAAGAAAGAAAGAAAGAAAGAAAGAAAGAAAGAAAGAAAGAAAGAAAGAAAGAAAGAAAGAAAGAAAGAAAGAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAASABIAEgASABIAEgASABIAEgASABIAEgASABIAAgACQAJAAkACQAJAAkACQAJAAkACQAJAAkACQAJAAkACQAJAAkACQAJAAkACQAJAAkACQAJAAkACQAJAAkACQAJAAkACQAJAAkACQAJAAkACQAJAAkACQAJAAkACQAJAAkAadSRm+WukYdfewAAAABJRU5ErkJggg==",
      "mask": "iVBORw0KGgoAAAANSUhEUgAAAQAAAAEACAIAAADTED8xAAAB+klEQVR42u3TMQEAAAzCMPyb3l4c8CQa2gQAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAJg7phRoAANgAANgAANgAANgAANgAANgAANgAANgAANgAANgAANgAANgAANgAANgAANgAANgAANgAANgAANgAANgAANgAANgAANgAANgAANgAAMYAAMYAAMYAAMYAAMYAAMYAAMYAAMYAAMYAAMYAAMYAAMYAAMYAAMYAAMYAAMYAAMYAAMYAAMYAAMYAAMYAAMYAAMYAAMYAAMYAAMYwAAYwAAYwAAYwAAYwAAYwAAYwAAYwAAYwAAYwAAYwAAYwAAYwAAYwAAYwAAYwAAYwAAYwAAYwAAYwAAYwAAYwAAYwAAYwAAYwAAYwABI0AAGwAAGwAAGwAAGwAAGwAAGwAAGwAAGwAAGwAAGwAAGwAAGwAAGwAAGwAAGwAAGwAAGwAAGwAAGwAAGwAAGwAAGwAAGwAAGwAAGwAAGMAAGMAAGMAAGMAAGMAAGMAAGMAAGMAAGMAAGMAAGMAAGMAAGMAAGMAAGMAAGMAAGMAAGMAAGMAAGMAAGMAAGMAAGMAAGMAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAFAeuAhLMg9zyQgAAAAASUVORK5CYII=",
      "prompt": "a small green leaf"
    }
    

### Ausgaben
    
    
    {
      "request_id": "0b3f9d7e-2c41-4a8b-9f10-6d5c8e2a4b71",
      "result": {
        "image_url": "https://example.invalid/bria/image-edit-remove-background/generated.png",
        "seed": 42
      },
      "status": "COMPLETED"
    }
    

## Bevor Sie live gehen

Die SDKs erstellen einen `Idempotency-Key` und verwenden ihn bei automatischen Wiederholungsversuchen erneut. Bei manuellen Wiederholungsversuchen sollten Sie den ursprünglichen Schlüssel wiederverwenden. Router kann die Verbindung bis zu 10 Minuten lang offen halten. Wenn eine Anfrage fehlschlägt, sendet Router einen Response-Header `X-Comfy-Error-Type`, der den Grund erklärt. Ein `422` bedeutet, dass Router die Eingabe abgelehnt hat, bevor der Anbieter aufgerufen wurde, und ein `413` bedeutet, dass der Request-Body größer war, als Router akzeptiert. Laden Sie generierte Assets zeitnah herunter, da [Ergebnis-URLs ablaufen können](https://docs.comfy.org/de/development/comfy-router/reference#result-assets). Jede oben in einer Feldbeschreibung genannte Größenbeschränkung ist die eigene Obergrenze des Anbieters für dieses Feld, zitiert aus der Spezifikation des Anbieters. Router wendet eine separate Obergrenze auf den gesamten Request-Body an, gegen die auch base64-kodierte Medien zählen: siehe [Größe des Request-Bodys](https://docs.comfy.org/de/development/comfy-router/limitations#request-bodies-are-capped). Diese Seite dokumentiert ein Partner-Modell, das über Comfy Router aufgerufen wird. Dasselbe Paket `comfy-sdk` / `@comfyorg/sdk` enthält außerdem einen zweiten Client, mit dem Sie einen kompletten ComfyUI-Workflow-Graph auf Comfy Cloud ausführen: `Comfy(api_key=...)` / `new Comfy({ apiKey })`, mit `client.workflows`, `client.assets` und `client.jobs`. Siehe [Comfy SDKs](https://docs.comfy.org/de/development/api-development/sdks).

## Headers

Authentifizierung, Idempotenz, Request-IDs, Fehlerkategorien, Taktung der Wiederholungsversuche, Ausgabenlimits.

## Die Router-API verwenden

Modell-Erkennung, Validierungsfehler, Wiederholungsversuche und Abrechnung.

## Einschränkungen

Was Router heute nicht leistet und was Sie stattdessen verwenden sollten.

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/development/comfy-router/models/bria/image-edit-gen-fill/code.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/development/comfy-router/models/bria/image-edit-gen-fill/code)

[Image Edit Expand](https://docs.comfy.org/de/development/comfy-router/models/bria/image-edit-expand/code)[Image Edit Increase Resolution](https://docs.comfy.org/de/development/comfy-router/models/bria/image-edit-increase-resolution/code)
