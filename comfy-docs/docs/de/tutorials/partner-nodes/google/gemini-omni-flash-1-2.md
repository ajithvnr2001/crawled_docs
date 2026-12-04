---
url: https://docs.comfy.org/de/tutorials/partner-nodes/google/gemini-omni-flash-1-2/
title: Gemini Omni Flash 1.2: Videoerzeugung im Dialog - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:45.966406+00:00
---

# Gemini Omni Flash 1.2: Videoerzeugung im Dialog - ComfyUI

> Source: https://docs.comfy.org/de/tutorials/partner-nodes/google/gemini-omni-flash-1-2/

## Auf dieser Seite

Nach oben

  * Was Gemini Omni Flash 1.2 gut kann
  * Verfügbare Workflows
    * Text zu Video (Omni Flash 1.2)
    * Bild zu Video (Omni Flash 1.2)
    * Referenz zu Video (Omni Flash 1.2)
    * Video bearbeiten (Omni Flash 1.2)
    * Video verlängern (Omni Flash 1.2)
  * Loslegen



Google

# Gemini Omni Flash 1.2: Videoerzeugung im Dialog

Seite kopierenSeite kopieren

Videos in ComfyUI mit Gemini Omni Flash 1.2 per Prompt, Bild oder Referenz generieren und bearbeiten, inklusive nativem Audio in jedem Clip.

Seite kopierenSeite kopieren

Gemini Omni Flash 1.2 ist Googles konversationelles Videomodell und in ComfyUI über den Partner-Node **Google Gemini Omni (Video)** verfügbar. Beschreiben Sie die Aufnahme in einfacher Sprache, hängen Sie Referenzbilder oder einen Clip an, und der Node liefert Video mit synchronisiertem Audio zurück. Version 1.2 erzeugt Clips von 3 bis 15 Sekunden in 360p, 720p, 1080p oder 4K, in 16:9 oder 9:16. Das Modell akzeptiert bis zu 14 Referenzbilder und 3 Referenzvideos und verlängert einen Clip auf 30 Sekunden. Omni Flash 1.1 und das ältere Vorschau-Modell bleiben im Node auswählbar.

## Was Gemini Omni Flash 1.2 gut kann

  * **Konversationelle Bearbeitung** : eine Figur ändern, eine Szene neu ausleuchten, den Kamerawinkel ändern oder Objekte hinzufügen und entfernen, während der übrige Shot seinen Bildausschnitt und sein Audio behält
  * **Multimodale Eingabe** : Text, bis zu 14 Bilder und bis zu 3 Referenzvideos von je 15 Sekunden kombinieren
  * **Keyframe-Interpolation** : Bei der Aufgabe `image_to_video` hängen Sie ein Startbild und optional ein Endbild an, und das Modell generiert die Aufnahme dazwischen
  * **Referenz zu Video** : Markieren Sie jedes Referenzbild als `<IMAGE_REF_0>` und benennen Sie es im Prompt, damit eine Figur oder ein Produkt in einer neuen Szene erscheint, statt als Frame verwendet zu werden
  * **Szenenerweiterung** : Die Aufgabe `extend` setzt einen Clip von seinen letzten Frames aus fort, bis zu einem 30-sekündigen Ergebnis, ohne sichtbare Nahtstelle
  * **Auflösungskontrolle** : in 360p entwerfen und den finalen Clip anschließend mit bis zu 4K rendern



Um die Partner-Nodes zu verwenden, müssen Sie sicherstellen, dass Sie ordnungsgemäß angemeldet sind und sich in einer zulässigen Netzwerkumgebung befinden. Lesen Sie den Abschnitt [Partner Nodes Overview](https://docs.comfy.org/de/tutorials/partner-nodes/overview) der Dokumentation, um die spezifischen Anforderungen für die Verwendung der Partner-Nodes zu verstehen.

  * Lokale Nutzer

  * Cloud-Nutzer




Stellen Sie sicher, dass Ihr ComfyUI aktualisiert ist.

  * [ComfyUI herunterladen](https://www.comfy.org/download)
  * [Aktualisierungsleitfaden](https://docs.comfy.org/de/installation/update_comfyui)

Die Workflows in dieser Anleitung finden Sie in den [Workflow-Vorlagen](https://docs.comfy.org/de/interface/features/template). Wenn Sie sie nicht in den Vorlagen finden, ist Ihr ComfyUI möglicherweise veraltet.Wenn beim Laden eines Workflows Nodes fehlen, kommen folgende Ursachen infrage:

  1. Sie verwenden nicht die neueste ComfyUI-Version (Nightly-Version)
  2. Einige Nodes konnten beim Start nicht importiert werden



  * [Cloud](https://cloud.comfy.org) wird nach der Veröffentlichung der stabilen ComfyUI-Version aktualisiert.

Wenn Sie also in diesem Dokument einen fehlenden Core-Node finden, kann das daran liegen, dass die neuen Core-Nodes noch nicht in der neuesten stabilen Version veröffentlicht wurden. Bitte warten Sie auf die nächste stabile Version.

Die Workflows für Gemini Omni Flash 1.2 erfordern ComfyUI 0.44.1 oder später. Wählen Sie **Omni Flash 1.2** im Modell-Dropdown des Nodes aus.

## Verfügbare Workflows

### Text zu Video (Omni Flash 1.2)

Schreiben Sie die Szene, die Länge (3 bis 15 Sekunden) und die Bewegung in einen Prompt. Der Node gibt den Clip mit einer generierten Audiospur zurück. ![Vorschau des Workflows Gemini Omni Flash 1.2 Text to Video](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_google_gemini_omni_flash_1_2_t2v-1.webp)

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

JSON herunterladen oder in der Vorlagenbibliothek nach „Gemini Omni 1.2 Flash: Text to Video“ suchen

### Bild zu Video (Omni Flash 1.2)

Animieren Sie ein Standbild mit der Aufgabe `image_to_video`. Das erste Bild ist das Startbild, ein optionales zweites Bild ist das Endbild, und der Prompt gibt die Bewegung und den Ton vor. ![Vorschau des Workflows Gemini Omni Flash 1.2 Image to Video](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_google_gemini_omni_flash_1_2_i2v-1.webp)

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

JSON herunterladen oder in der Vorlagenbibliothek nach „Gemini Omni 1.2 Flash: Image to Video“ suchen

### Referenz zu Video (Omni Flash 1.2)

Behalten Sie ein Motiv über eine neue Szene hinweg konsistent. Kennzeichnen Sie jedes Referenzbild als `<IMAGE_REF_0>` und nennen Sie das Tag im Prompt: Die Figur oder das Produkt erscheint im Clip, während das Bild selbst nie als Frame verwendet wird. ![Vorschau des Workflows Gemini Omni Flash 1.2 Referenz zu Video](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_google_gemini_omni_flash_1_2_r2v-1.webp)

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

JSON herunterladen oder in der Vorlagenbibliothek nach „Gemini Omni 1.2 Flash: Reference to Video“ suchen

### Video bearbeiten (Omni Flash 1.2)

Ändern Sie mit der Aufgabe `edit` genau eine Sache in einem fertigen Clip: Tauschen Sie einen Hintergrund aus, ändern Sie den Stil einer Szene, fügen Sie ein Element hinzu oder entfernen Sie eines, während Schnitt, Timing und Audio erhalten bleiben. Hängen Sie genau ein Video mit bis zu 15 Sekunden an, beschränken Sie den Prompt auf die gewünschte Änderung und ergänzen Sie „keep everything else the same“ für maximale Konsistenz. ![Gemini Omni Flash 1.2 Video Edit Workflow-Vorschau](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_google_gemini_omni_flash_1_2_edit-1.webp)

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

JSON herunterladen oder in der Vorlagenbibliothek nach „Gemini Omni 1.2 Flash: Video Edit“ suchen

### Video verlängern (Omni Flash 1.2)

Führen Sie einen abgeschlossenen Clip fort, statt ihn neu zu drehen. Die Aufgabe `extend` liest die letzten Frames und führt Motiv, Bildaufbau und Audio für den nächsten Abschnitt fort: Aus einer 5-Sekunden-Eingabe wird eine 10-Sekunden-Ausgabe. Eingabevideos können bis zu 25 Sekunden lang sein, das Ergebnis bis zu 30 Sekunden erreichen. ![Vorschau des Workflows Gemini Omni Flash 1.2 Video Extend](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_google_gemini_omni_flash_1_2_extend-1.webp)

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

JSON herunterladen oder in der Vorlagenbibliothek nach „Video Extend: Gemini Omni 1.2 Flash“ suchen

## Loslegen

  1. Aktualisieren Sie ComfyUI auf 0.44.1 oder höher
  2. Doppelklicken Sie auf den Canvas und suchen Sie nach „Google Gemini Omni (Video)“, oder öffnen Sie einen Workflow aus der Vorlagenbibliothek
  3. Wählen Sie **Omni Flash 1.2** im Modell-Dropdown aus
  4. Wählen Sie die Aufgabe passend zu Ihrer Eingabe, schreiben Sie den Prompt und starten Sie die Ausführung



Für die besten Ergebnisse kombinieren Sie Gemini Omni Flash mit Nano Banana 2 Lite: Generieren Sie Bilder mit hoher Geschwindigkeit und animieren Sie sie anschließend zu einem Video.

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/tutorials/partner-nodes/google/gemini-omni-flash-1-2.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/tutorials/partner-nodes/google/gemini-omni-flash-1-2)

[Creatify](https://docs.comfy.org/de/tutorials/partner-nodes/creatify/creatify-video)[Gemini Omni Flash](https://docs.comfy.org/de/tutorials/partner-nodes/google/gemini-omni-flash)
