---
url: https://docs.comfy.org/de/tutorials/partner-nodes/black-forest-labs/flux-video-edit/
title: FLUX Video Edit: Videobearbeitung per Text-Prompt in ComfyUI - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:43.566266+00:00
---

# FLUX Video Edit: Videobearbeitung per Text-Prompt in ComfyUI - ComfyUI

> Source: https://docs.comfy.org/de/tutorials/partner-nodes/black-forest-labs/flux-video-edit/

## Auf dieser Seite

Nach oben

  * Worin FLUX Video Edit stark ist
  * Beispielausgabe
  * Verwenden
  * FLUX Video Edit Workflow
  * Die Bearbeitungsanweisung formulieren
  * Referenz zu den Node-Optionen
  * Grenzen
  * Loslegen



Black Forest Labs

# FLUX Video Edit: Videobearbeitung per Text-Prompt in ComfyUI

Seite kopierenSeite kopieren

Bearbeiten Sie einen vorhandenen Clip in ComfyUI mit dem FLUX Video Edit Partner-Node: Objekte tauschen, Footage neu gestalten oder Bildtext und Dialog ändern.

Seite kopierenSeite kopieren

FLUX Video Edit ist der textgesteuerte Video-Editing-Endpunkt von Black Forest Labs, in ComfyUI als Partner-Node verfügbar. Sie übergeben ihm einen Quellclip und eine Anweisung in natürlicher Sprache, und er schreibt das Filmmaterial entsprechend dieser Anweisung um. Die Bearbeitung ändert, was in der Einstellung passiert, nicht wie sie gefilmt wurde. Länge, Bildausschnitt, Kamerabewegung und Audiospur stammen alle aus dem Quellclip, sodass sich das Ergebnis ohne Neusynchronisierung wieder in Ihren Schnitt einfügt. Das macht den Node nützlich, um Objekte zu entfernen, hinzuzufügen oder zu ersetzen, Filmmaterial neu zu gestalten, den Schauplatz zu ändern, Text im Bild neu zu schreiben und gesprochene Dialoge zu ersetzen. Der Node läuft vollständig auf den Servern von Black Forest Labs über die Comfy API. Es sind keine Modell-Downloads und keine lokale GPU erforderlich; Sie benötigen ein Comfy-API-Konto mit Credits.

## Worin FLUX Video Edit stark ist

  * **Nur per Anweisung** : Beschreibt die Änderung in Worten, ohne Masken, ohne Referenzbilder und ohne Steuereingänge
  * **Struktur bleibt erhalten** : Länge, Bildaufbau, Kamerabewegung und Audio stammen aus dem Quellclip
  * **Änderungen auf Objektebene** : Entfernt, ergänzt oder ersetzt Objekte, Charaktere und Hintergrundelemente
  * **Restyling** : Ändert Look, Beleuchtung oder Umgebung von bereits vorhandenem Material
  * **Text und Dialoge** : Schreibt Text im Bild neu und ersetzt gesprochene Zeilen
  * **Bis zu 15 Sekunden** : Akzeptiert Quellclips von 0.7 bis 15 Sekunden



## Beispielausgabe

Sie ersetzen den Darsteller in einem vorhandenen Clip und behalten dabei Pose, Beleuchtung und Kamera bei:

## Verwenden

## Aus Code aufrufen

Rufen Sie es über HTTP über Comfy Router auf, mit Python-, TypeScript- und cURL-Snippets zum Kopieren und Einfügen

Dies läuft über dasselbe Comfy-Konto und wird mit denselben Credits abgerechnet wie die Ausführung weiter unten in ComfyUI. Unter [Preise für Partner-Nodes](https://docs.comfy.org/de/tutorials/partner-nodes/pricing) finden Sie die Tarife pro Modell, und unter [Nebenläufigkeitslimits](https://docs.comfy.org/de/tutorials/partner-nodes/concurrency-limits) erfahren Sie, wie viele Anfragen Sie gleichzeitig ausführen können.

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

## FLUX Video Edit Workflow

Bearbeiten Sie einen Clip, den Sie bereits haben: Laden Sie das Video, beschreiben Sie die Änderung im Prompt und starten Sie den Workflow. Der Workflow sendet den Clip über den FLUX Video Edit Partner-Node an Black Forest Labs und schreibt den bearbeiteten Clip über `SaveVideo` zurück.

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

JSON herunterladen oder in der Vorlagenbibliothek nach „Flux Video Edit“ suchen

## Die Bearbeitungsanweisung formulieren

Der Prompt ist die einzige kreative Steuerung, deshalb lohnt es sich, ihn sorgfältig zu formulieren:

  * Beschreiben Sie nur, was sich auf dem Bildschirm ändert. Alles, was Sie nicht erwähnen, soll so bleiben, wie es war.
  * Nennen Sie Motiv und Ergebnis im selben Satz, zum Beispiel „ersetzen Sie den Gitarristen durch einen Gorilla in derselben Pose“.
  * Schreiben Sie die Anweisung in einfacher Sprache, bis zu 4096 Zeichen. Details zu Form, Material oder Aktion bestimmen ungefähr, wie stark das Modell verändert.
  * Halten Sie Ersatz-Dialoge etwa so lang wie die ursprüngliche Sprache, denn die neue Zeile muss in die Zeit passen, die die ursprüngliche Sprache einnimmt. Ein stummer Clip bleibt stumm.
  * Der Seed macht einen Lauf nicht reproduzierbar. FLUX wählt seinen eigenen Seed, daher kann dieselbe Anweisung auf demselben Clip unterschiedlich ausfallen.



## Referenz zu den Node-Optionen

Option| Werte| Standard| Hinweise  
---|---|---|---  
`video`| Quellclip| Erforderlich| 0.7 bis 15 Sekunden, mindestens 160x160 Pixel  
`prompt`| Text| Leer| Was geändert werden soll, in einfacher Sprache, bis zu 4096 Zeichen  
`auto_downscale`| on / off| on| Skaliert Quellen, die flächenmäßig größer als 1280x704 sind, vor dem Hochladen herunter und behält dabei das Seitenverhältnis bei  
`safety_tolerance`| 0 bis 4| 4| Erweitert. Moderationstoleranz, `0` ist die strengste  
`seed`| 0 bis 4294967295| 42| FLUX wählt seinen eigenen Seed, daher sind die Ergebnisse unabhängig von diesem Wert nicht deterministisch  
  
## Grenzen

  * Quellclips sind zwischen 0,7 und 15 Sekunden lang und müssen mindestens 160x160 Pixel groß sein.
  * Die Ausgabe wird mit 24 fps gerendert und ist auf etwa 0,9 Megapixel pro Frame (1280x704) begrenzt, daher kommt eine größere Quelle kleiner zurück.
  * Die Abrechnung erfolgt pro Sekunde Clip. Siehe [Preise für Partner-Nodes](https://docs.comfy.org/de/tutorials/partner-nodes/pricing).



## Loslegen

  1. ComfyUI auf die neueste Version aktualisieren
  2. Zur Vorlagenbibliothek wechseln und nach `Flux Video Edit` suchen



War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/tutorials/partner-nodes/black-forest-labs/flux-video-edit.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/tutorials/partner-nodes/black-forest-labs/flux-video-edit)

[Flux 3 Video](https://docs.comfy.org/de/tutorials/partner-nodes/black-forest-labs/flux-3-video)[Flux Video Upscale](https://docs.comfy.org/de/tutorials/partner-nodes/black-forest-labs/flux-video-upscale)
