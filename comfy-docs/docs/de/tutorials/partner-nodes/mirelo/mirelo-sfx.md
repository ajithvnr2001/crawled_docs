---
url: https://docs.comfy.org/de/tutorials/partner-nodes/mirelo/mirelo-sfx/
title: Mirelo SFX 2.0 in ComfyUI: Video zu SFX und Text zu SFX - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:49.591880+00:00
---

# Mirelo SFX 2.0 in ComfyUI: Video zu SFX und Text zu SFX - ComfyUI

> Source: https://docs.comfy.org/de/tutorials/partner-nodes/mirelo/mirelo-sfx/

## Auf dieser Seite

Nach oben

  * Verfügbare Workflows
    * Video to SFX
    * Text to SFX
  * Node-Steuerung
  * Prompting-Tipps
  * Loslegen



Mirelo

# Mirelo SFX 2.0 in ComfyUI: Video zu SFX und Text zu SFX

Seite kopierenSeite kopieren

Generieren Sie in ComfyUI mit Mirelo sfx-2.0 Soundeffekte: Foley passend zum Video oder Sounddesign aus einem Text-Prompt, dazu eine separate Sprachspur.

Seite kopierenSeite kopieren

**Mirelo SFX 2.0** erzeugt Toneffekte. Es arbeitet in zwei Richtungen: Es analysiert einen Clip und erzeugt Foley passend zu dem, was auf dem Bildschirm passiert, oder es nimmt eine Textbeschreibung eines Tons entgegen und erzeugt ihn aus dem Nichts. In ComfyUI läuft das Modell über zwei Partner-Nodes. **Mirelo Video to SFX** nimmt einen Clip entgegen und gibt die gemischte Tonspur sowie den Dialog an einem eigenen Ausgang zurück. **Mirelo Text to SFX** nimmt einen Prompt und eine Dauer entgegen und gibt einen Audioclip zurück. Beide sind Cloud-API-Nodes: Sie erfordern ein Comfy-Konto mit Credits und laden keine Modelldateien lokal herunter. Die Ausgabe ist Audio mit 48 kHz. Ein Video-Lauf umfasst 1 bis 600 Sekunden, Text zu SFX umfasst 0.1 bis 600 Sekunden. Mirelo Video to SFX wird nach der Dauer des Clips abgerechnet, den Sie senden, und Mirelo Text to SFX nach der Dauer, die Sie festlegen.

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

## Verfügbare Workflows

### Video to SFX

Fügen Sie einem fertigen Schnitt Ton hinzu. Das Modell liest das Bild und synchronisiert jeden Ton mit der Aktion im Bild, sodass Schritte, Einschläge und Atmosphäre auf der Bewegung sitzen statt auf einer geratenen Zeitachse. ![Vorschau des Workflows „Mirelo SFX 2.0: Video to SFX“](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_mirelo_video_to_sfx-1.webp)

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

JSON herunterladen oder in der Vorlagenbibliothek nach „Mirelo SFX 2.0: Video to SFX“ suchen

**Eingabematerial**

## mage_crash_discovery_video.mp4

In den `LoadVideo`-Node laden

Der Node hat zwei Audio-Ausgänge. `audio` führt die fertige Mischung, und `speech` führt den Dialog, getrennt von den generierten Effekten. Wenn der Clip keine Sprache enthält, ist der Ausgang `speech` stumm.

### Text to SFX

Erzeugen Sie einen Ton aus einer Beschreibung. Prompt und Dauer sind die einzigen Eingaben, daher ist dies der Modus für einen Ton, den Sie nicht aufzeichnen können, oder zum Füllen einer Effektbibliothek. ![Vorschau des Workflows „Mirelo SFX 2.0: Text to SFX“](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_mirelo_text_to_sfx-1.webp)

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

JSON herunterladen oder in der Vorlagenbibliothek nach „Mirelo SFX 2.0: Text to SFX“ suchen

**Beispiel-Prompts**

  * `Heavy rain on a tin roof with distant thunder`
  * `Soft footsteps on wood floor in a small quiet room`
  * `Sharp knife chop on a wooden cutting board, close mic`
  * `Metal door slam in a concrete hallway with short echo`



## Node-Steuerung

Steuerung| Werte| Gilt für| Wirkung  
---|---|---|---  
`model`| `sfx-2.0`| beide Nodes| Die veröffentlichte Version des Mirelo SFX Modells  
`video`| Clip, 1 bis 600 Sekunden| Video to SFX| Der Ausschnitt, auf den die Effekte abgestimmt werden. Ohne Ton oder mit Ton funktioniert beides  
`audio`| optionale Spur| Video to SFX| Dialog, der mitgeführt wird, statt der eigenen Tonspur des Clips. Lassen Sie ihn unverbunden, wenn das Video bereits das gewünschte Audio enthält  
`prompt`| Text, bis zu 2000 Zeichen| beide Nodes| Eine kurze Beschreibung des Tons. Bei Text to SFX erforderlich, bei Video to SFX optional  
`negative_prompt`| Text, bis zu 1000 Zeichen| beide Nodes| Töne, die ausgelassen werden, als kommagetrennte Liste  
`preserve_speech`| standardmäßig aktiviert| Video to SFX| Behält den Dialog bei und mischt die Effekte darunter. Schalten Sie es aus, um nur Effekte zu erhalten  
`duration`| 0.1 bis 600 Sekunden, Standard 5| Text to SFX| Dauer des generierten Tons  
`seed`| Ganzzahl| beide Nodes| Ändern Sie ihn, um Variationen des gleichen Prompts zu erkunden  
  
## Prompting-Tipps

  * **Benennen Sie den Ton, nicht die Geschichte.** Quelle, Material, Raum und Intensität in einer Zeile: `boots on gravel, metal settling, soft cavern wind`. Konkrete, hörbare Substantive sind besser als abstrakte Stimmungswörter.
  * **Starten Sie Video to SFX mit einem leeren Prompt.** Das Bild gibt bereits das Timing vor. Fügen Sie eine Zeile nur für Off-Screen-Ton hinzu, wie z. B. `distant church bells, a dog barking two streets away`, oder um eine einzelne Ebene zu betonen.
  * **Verwenden Sie den Negativ-Prompt, um Ebenen zu entfernen.** `music, wind, crowd` entfernt eine Filmmusik aus einem KI-generierten Clip. Lassen Sie `speech` aus der Negativliste weg, wenn Sie den Dialog behalten möchten.
  * **Passen Sie die Dauer an das Ereignis an.** Ein einzelner Einschlag braucht keine 30 Sekunden Regen.
  * **Probieren Sie einige Varianten aus.** Starten Sie mit einem anderen Seed erneut und ändern Sie jeweils nur eine Dimension: zuerst das Material, dann den Raum, dann die Intensität.



## Loslegen

  1. ComfyUI auf die neueste Version aktualisieren
  2. Die Vorlagenbibliothek öffnen und nach `Mirelo` suchen



War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/tutorials/partner-nodes/mirelo/mirelo-sfx.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/tutorials/partner-nodes/mirelo/mirelo-sfx)

[HeyGen Voice 1.0](https://docs.comfy.org/de/tutorials/partner-nodes/heygen/heygen-voice-1)[Audio bereinigen](https://docs.comfy.org/de/tutorials/partner-nodes/veed/veed-clean-audio)
