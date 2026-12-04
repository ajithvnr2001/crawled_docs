---
url: https://docs.comfy.org/de/tutorials/partner-nodes/google/gemini-omni-flash/
title: Gemini Omni Flash: Videogenerierung per Dialog - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:46.028874+00:00
---

# Gemini Omni Flash: Videogenerierung per Dialog - ComfyUI

> Source: https://docs.comfy.org/de/tutorials/partner-nodes/google/gemini-omni-flash/

## Auf dieser Seite

Nach oben

  * Was Gemini Omni Flash 1.1 besonders gut kann
  * Verfügbare Workflows
    * Text zu Video (Omni Flash)
    * Text zu Video (Omni Flash 1.1)
    * Bild zu Video (Omni Flash 1.1)
    * Referenz zu Video (Omni Flash 1.1)
    * Video bearbeiten (Omni Flash 1.1)
    * Video verlängern (Omni Flash 1.1)
  * Loslegen



Google

# Gemini Omni Flash: Videogenerierung per Dialog

Seite kopierenSeite kopieren

Videos per natürlicher Sprache generieren und bearbeiten mit Gemini Omni Flash 1.1, Googles multimodalem Videomodell, verfügbar in ComfyUI über Partner-Nodes

Seite kopierenSeite kopieren

Gemini Omni Flash ist das konversationelle Modell von Google DeepMind zur Videogenerierung und -bearbeitung und gehört zur Gemini-Omni-Familie, die erstmals auf der Google I/O 2026 vorgestellt wurde. Es verbindet die multimodalen Schlussfolgerungsfähigkeiten von Gemini mit nativer Videoerstellung: Sie beschreiben in einfacher Sprache, was Sie möchten, hängen Referenzbilder oder -videos an, und das Modell erzeugt einen Clip mit synchronisiertem Audio. Die aktuelle Version Gemini Omni Flash 1.1 ist seit dem 27. August 2026 allgemein verfügbar und ergänzt Keyframe-Interpolation, Ausgabeoptionen in 360p/4K sowie Szenenerweiterung. Neuer: [Gemini Omni Flash 1.2](https://docs.comfy.org/de/tutorials/partner-nodes/google/gemini-omni-flash-1-2) dokumentiert die 1.2-Workflows auf einer eigenen Seite.

## Was Gemini Omni Flash 1.1 besonders gut kann

  * **Konversationelle Videobearbeitung** : Verfeinern und bearbeiten Sie Videos mit natürlicher Sprache: Figuren austauschen, Szenen neu beleuchten, Blickwinkel ändern, Objekte hinzufügen oder entfernen, während die ursprünglichen Audio- und Videospuren erhalten bleiben
  * **Multimodale Eingabe** : Kombinieren Sie Text, Bilder (bis zu 14) und Videos (bis zu 3, jeweils 10 Sekunden lang), um die Generierung zu steuern. Jede Ausgabe enthält eine native Audiospur
  * **Keyframe-Interpolation** : Hängen Sie bei der Aufgabe `image_to_video` ein Startbild und optional ein Endbild an, und das Modell generiert das Material dazwischen
  * **Referenz für Video** : Binden Sie Referenzbilder über Tags wie `<IMAGE_REF_0>` an Rollen, sodass Figuren, Produkte und Objekte aus Ihren Bildern in einer neuen Szene erscheinen, ohne dass das Bild selbst als Frame verwendet wird
  * **Szenenerweiterung** : Die Aufgabe `extend` hängt bis zu 10 Sekunden neues Material an einen Clip an, liest dabei die letzten 10 Sekunden Kontext für konsistente Figuren und Bewegungen und kommt kumulativ auf etwa 40 Sekunden
  * **Auflösungskontrolle** : Entwerfen Sie in 360p (etwa ein Drittel der Kosten von 720p) und rendern Sie anschließend erneut in 720p, 1080p oder 4K. Unterstützt werden die Seitenverhältnisse 16:9 und 9:16
  * **Weltwissen und Simulation** : Kombiniert physikalisches Verständnis mit dem Wissen von Gemini über Geschichte, Wissenschaft und kulturellen Kontext und ermöglicht so aussagekräftiges Storytelling jenseits von Fotorealismus
  * **Synchronisation von Text und Action** : Rendern Sie lesbaren Text und Grafiken direkt ins Video und synchronisieren Sie kinetische Typografie mit den Bewegungen im Bild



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

Die Workflows für Gemini Omni Flash 1.1 erfordern ComfyUI 0.34.2 oder neuer. Wählen Sie im Node **Omni Flash 1.1** aus dem Modell-Dropdown, um das GA-Modell zu verwenden; die Option **Omni Flash** führt das Vorschau-Modell aus, das am 30. September 2026 eingestellt werden soll.

## Verfügbare Workflows

### Text zu Video (Omni Flash)

Generieren Sie aus einem einzigen Text-Prompt ein Video mit dem Gemini Omni Flash Modell der Preview-Stufe. Beschreiben Sie die Szene, die Länge und das Seitenverhältnis in einem Prompt, und das Modell rendert den Clip mit einer nativen Audiospur. ![Vorschau des Workflows Gemini Omni Flash Text to Video](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_google_gemini_omni_flash_t2v-1.webp)

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

JSON herunterladen oder in der Vorlagen-Bibliothek nach „Gemini Omni Flash: Text to Video“ suchen

Das Preview-Modell von Omni Flash wird am 30. September 2026 eingestellt. Verwenden Sie für das GA-Modell die unten aufgeführten Omni Flash 1.1 Workflows.

### Text zu Video (Omni Flash 1.1)

Generieren Sie cinematische Videos aus natürlichsprachlichen Prompts mit Gemini Omni Flash 1.1. Beschreiben Sie die gewünschte Länge (3 bis 10 Sekunden) direkt im Prompt und wählen Sie das Seitenverhältnis sowie die Ausgabeauflösung im Node: 16:9 oder 9:16, 360p für günstige Entwürfe, bis zu 4K für finale Renderings. Jeder Clip enthält eine generierte Audiospur. ![Vorschau des Workflows Gemini Omni Flash 1.1 Text zu Video](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_google_gemini_omni_flash_1_1_t2v-1.webp)

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

JSON herunterladen oder in der Vorlagenbibliothek nach „Gemini Omni 1.1 Flash: Text to Video“ suchen

### Bild zu Video (Omni Flash 1.1)

Animieren Sie ein Bild mit Gemini Omni Flash 1.1. Bei der Aufgabe `image_to_video` wird das erste angehängte Bild zum Startbild und ein optionales zweites Bild zum Endbild: Das Modell erzeugt die Aufnahme dazwischen, wodurch Kameraumrundungen, Zoom-Übergänge und Schleifen-Clips vorhersehbar werden. ![Vorschau des Workflows Gemini Omni Flash 1.1 Bild zu Video](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_google_gemini_omni_flash_1_1_i2v-1.webp)

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

JSON herunterladen oder in der Vorlagenbibliothek nach „Gemini Omni 1.1 Flash: Image to Video“ suchen

### Referenz zu Video (Omni Flash 1.1)

Generieren Sie Videos, die bestimmte Motive aus bis zu 14 Referenzbildern einbeziehen. Im Referenzmodus binden Sie jedes Bild über Tags wie `<IMAGE_REF_0>` an eine Rolle und verweisen in Ihrem Prompt auf diese Tags: Charaktere, Produkte und Objekte aus Ihren Bildern erscheinen in der Szene, während das Bild selbst nie als Einzelbild verwendet wird. Kombinieren Sie Charakterreferenzen mit Stilreferenzen für markenkonsistente Inhalte. ![Vorschau des Workflows Gemini Omni Flash 1.1 Referenz zu Video](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_google_gemini_omni_flash_1_1_r2v-1.webp)

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

JSON herunterladen oder in der Vorlagenbibliothek nach „Gemini Omni 1.1 Flash: Reference to Video“ suchen

### Video bearbeiten (Omni Flash 1.1)

Mit Gemini Omni Flash 1.1 bearbeiten Sie Videos in natürlicher Sprache. Bei der Aufgabe `edit` nimmt der Node genau ein Eingabevideo (10 Sekunden oder weniger) entgegen und schreibt es anhand Ihrer Anweisungen um: Hintergründe austauschen, Szenen umgestalten, Elemente hinzufügen oder entfernen. Die Aufgaben `edit` und `extend` behalten das Seitenverhältnis des Eingabevideos bei. Einfache Prompts funktionieren am besten; mit dem Zusatz „keep everything else the same“ maximieren Sie die Konsistenz. ![Vorschau des Workflows Gemini Omni Flash 1.1 Video bearbeiten](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_google_gemini_omni_flash_1_1_edit-1.webp)

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

JSON herunterladen oder in der Vorlagenbibliothek nach „Gemini Omni 1.1 Flash: Video Edit“ suchen

### Video verlängern (Omni Flash 1.1)

Verlängern Sie ein vorhandenes Video mit der Aufgabe `extend` um bis zu 10 Sekunden pro Schritt und bauen Sie so Geschichten von insgesamt etwa 40 Sekunden auf. Das Modell analysiert die letzten 10 Sekunden Kontext und hält Figuren, Bewegung und Audio stimmig, während die Szene dort fortgesetzt wird, wo sie aufgehört hat. Optional können Sie Referenzbilder anhängen, um mitten in der Geschichte neue Figuren einzuführen. Die Erweiterung hängt neuen Inhalt nur am Ende des Clips an, das Modell kann jedoch die letzten Frames der Quelle überarbeiten, damit der Übergang nahtlos wird. ![Vorschau des Workflows „Gemini Omni Flash 1.1 Video Extend“](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_google_gemini_omni_flash_1_1_extend-1.webp)

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

JSON herunterladen oder in der Vorlagenbibliothek nach „Video Extend: Gemini Omni 1.1 Flash“ suchen

## Loslegen

  1. Aktualisieren Sie ComfyUI auf die neueste Version (0.34.2 oder später für die Workflows von Omni Flash 1.1)
  2. Doppelklicken Sie auf den Canvas und suchen Sie nach den Nodes „Gemini Omni Flash“
  3. Oder wechseln Sie zur Vorlagenbibliothek, um die fertigen Workflows zu verwenden
  4. Wählen Sie den Workflow aus, der zu Ihrem Eingabetyp passt (Text, Bild oder Video)
  5. Geben Sie Ihren Prompt ein und generieren Sie



Für die besten Ergebnisse kombinieren Sie Gemini Omni Flash mit Nano Banana 2 Lite: Generieren Sie Bilder besonders schnell und animieren Sie sie anschließend mit Gemini Omni Flash zu einem Video.

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/tutorials/partner-nodes/google/gemini-omni-flash.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/tutorials/partner-nodes/google/gemini-omni-flash)

[Gemini Omni Flash 1.2](https://docs.comfy.org/de/tutorials/partner-nodes/google/gemini-omni-flash-1-2)[Grok Video](https://docs.comfy.org/de/tutorials/partner-nodes/grok/grok-video)
