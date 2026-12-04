---
url: https://docs.comfy.org/de/tutorials/partner-nodes/grok/grok-image-2-0/
title: Grok Imagine Image 2.0 in ComfyUI: KI-Bilder generieren und bearbeiten - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:46.314619+00:00
---

# Grok Imagine Image 2.0 in ComfyUI: KI-Bilder generieren und bearbeiten - ComfyUI

> Source: https://docs.comfy.org/de/tutorials/partner-nodes/grok/grok-image-2-0/

## Auf dieser Seite

Nach oben

  * Was Grok Imagine Image 2.0 gut kann
  * Beispielausgaben
  * Grok Imagine Image 2.0: Text zu Bild
    * Workflow-Übersicht
    * Schritte zum Ausführen
  * Grok Imagine Image 2.0: Bildbearbeitung
    * Workflow-Übersicht
    * Schritte zum Ausführen



Grok

# Grok Imagine Image 2.0 in ComfyUI: KI-Bilder generieren und bearbeiten

Seite kopierenSeite kopieren

Bilder mit Grok Imagine Image 2.0 in ComfyUI generieren und bearbeiten: Aurora-Engine, gestochen scharfer Kurztext, 1K/2K-Ausgabe, bis zu 3 Referenzbilder

Seite kopierenSeite kopieren

Grok Imagine Image 2.0 ist xAIs neuestes Bildmodell und in ComfyUI über die Grok Partner-Nodes verfügbar. Auf der Aurora-Engine aufgebaut, glänzt es bei der gestochen scharfen Wiedergabe kurzer Texte und erzeugt 1K- oder 2K-Bilder in 14 Seitenverhältnissen. Damit eignet es sich gut für Poster, Cover, Produkt- und Markenvisuals sowie charaktergetriebene Szenen, bei denen Konsistenz zählt. Die zurückgezogenen Optionen `grok-imagine-image-quality` und `grok-imagine-image-pro` erscheinen weiterhin in der Modellliste und laufen nun mit niedriger Qualität auf diesem Modell.

## Was Grok Imagine Image 2.0 gut kann

  * **Saubere Darstellung kurzer Texte** : Die Aurora-Engine stellt kurze Texte sauber dar, wodurch sie sich gut für Poster, Cover sowie Produkt- und Markenvisuals eignet
  * **Referenzgestützte Bildbearbeitung** : bearbeitet Bilder mit präzisen Anweisungen in natürlicher Sprache und bis zu 3 Referenzbildern, um Elemente zu ändern, Hintergründe auszutauschen oder Szenen neu zu gestalten
  * **Charakterkonsistenz** : hält einen Charakter in stark von ihm geprägten Szenen über mehrere Ausgaben hinweg konsistent
  * **14 Seitenverhältnisse** : von `1:1` bis `9:20`
  * **Kostenkontrolle** : 1K- oder 2K-Auflösung mit Optionen für niedrige oder mittlere Qualität, um Kosten und Wiedergabetreue auszubalancieren



## Beispielausgaben

Text-zu-Bild-Generierung im Poster-Stil mit gestochen scharfer Textwiedergabe: ![Grok Imagine Image 2.0 Text-zu-Bild-Ausgabe](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/output/api_grok_imagine_image_2_t2i.png) Bildbearbeitung anhand von Referenzbildern für Charaktere und Produkte: ![Grok Imagine Image 2.0 Bildbearbeitungs-Ausgabe](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/output/api_grok_imagine_image_2_image_edit.png)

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

## Grok Imagine Image 2.0: Text zu Bild

Generieren Sie mit der Aurora-Engine ein vollflächiges Posterbild aus einem einzigen Text-Prompt. Dieser Workflow eignet sich besonders für die gestochen scharfe Darstellung kurzer Texte und ist damit ideal für Poster, Cover, Produkt- und Markenvisualisierungen sowie charaktergetriebene Szenen. Er gibt Bilder in 1K oder 2K über 14 Seitenverhältnisse aus, mit den Qualitätsoptionen `low` oder `medium` zur Kostenkontrolle. ![Vorschau des Grok Imagine Image 2.0 Text-zu-Bild-Workflows](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_grok_imagine_image_2_t2i-1.webp)

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

JSON herunterladen oder in der Vorlagenbibliothek nach „Grok Imagine Image 2.0: Text to Image“ suchen

![Ausgabe des Grok Imagine Image 2.0 Text-zu-Bild-Workflows](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/output/api_grok_imagine_image_2_t2i.png)

### Workflow-Übersicht

Dieser Workflow verwendet zwei Nodes:

  * **GrokImageNode** : der zentrale Node, konfiguriert mit dem Modell `grok-imagine-image-2.0`
  * **SaveImageAdvanced** : speichert das generierte Bild als PNG



### Schritte zum Ausführen

  1. **Prompt eingeben** : Beschreiben Sie im **GrokImageNode** die Szene, den Stil und jeden Text, der gerendert werden soll
  2. **Seitenverhältnis wählen** : Wählen Sie aus 14 Seitenverhältnissen, von `1:1` bis `9:20`
  3. **Auflösung auswählen** : `1K` für schnellere Ergebnisse oder `2K` für mehr Details
  4. **Qualität festlegen** : `low` oder `medium` zur Steuerung von Kosten und Detailtreue
  5. **Seed festlegen** : Steuern Sie, ob der Node erneut ausgeführt wird; die Ausgaben sind unabhängig vom Seed nicht reproduzierbar
  6. **Auf „Warteschlange“ klicken** : Drücken Sie `Ctrl+Enter`, um zu generieren



## Grok Imagine Image 2.0: Bildbearbeitung

Bearbeiten Sie Bilder mit präzisen Anweisungen in natürlicher Sprache und bis zu 3 Referenzbildern. Nutzen Sie diesen Workflow, um bestimmte Elemente zu verändern, Hintergründe zu tauschen, Szenen neu zu gestalten oder eine Figur über mehrere Ausgaben hinweg konsistent zu halten. Die Aurora-Engine liefert gestochen scharfe Darstellung kurzer Texte in 1K- oder 2K-Auflösung über 14 Seitenverhältnisse hinweg. ![Vorschau des Workflows zur Bildbearbeitung mit Grok Imagine Image 2.0](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_grok_imagine_image_2_image_edit-1.webp)

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

JSON herunterladen oder in der Vorlagen-Bibliothek nach „Grok Imagine Image 2.0: Image Edit“ suchen

![Ausgabe der Bildbearbeitung mit Grok Imagine Image 2.0](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/output/api_grok_imagine_image_2_image_edit.png)

### Workflow-Übersicht

Dieser Workflow verwendet vier Nodes:

  * **LoadImage** x2: stellen die Referenzbilder für Figur und Produkt bereit (der Node akzeptiert bis zu 3)
  * **GrokImageEditNodeV2** : der zentrale Node, konfiguriert mit dem Modell `grok-imagine-image-2.0`
  * **SaveImage** : speichert das bearbeitete Bild



### Schritte zum Ausführen

  1. **Referenzen laden** : verbinden Sie bis zu 3 Referenzbilder mit den **LoadImage** -Nodes
  2. **Bearbeitung beschreiben** : teilen Sie dem Modell im Prompt von **GrokImageEditNodeV2** mit, was behalten, geändert oder neu gestaltet werden soll
  3. **Auflösung festlegen** : `1K` oder `2K`
  4. **Klicken Sie auf Queue** : drücken Sie `Ctrl+Enter`, um zu generieren



War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/tutorials/partner-nodes/grok/grok-image-2-0.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/tutorials/partner-nodes/grok/grok-image-2-0)

[Grok Image](https://docs.comfy.org/de/tutorials/partner-nodes/grok/grok-image)[Grok Image Quality](https://docs.comfy.org/de/tutorials/partner-nodes/grok/grok-image-quality)
