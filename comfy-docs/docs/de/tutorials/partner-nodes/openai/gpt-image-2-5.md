---
url: https://docs.comfy.org/de/tutorials/partner-nodes/openai/gpt-image-2-5/
title: OpenAI GPT Image 2.5 Node: Flare- und Sunburst-Workflows - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:50.075530+00:00
---

# OpenAI GPT Image 2.5 Node: Flare- und Sunburst-Workflows - ComfyUI

> Source: https://docs.comfy.org/de/tutorials/partner-nodes/openai/gpt-image-2-5/

## Auf dieser Seite

Nach oben

  * Erste Schritte
  * Node-Einstellungen
  * GPT Image 2.5 Flare: Text zu Bild
  * GPT Image 2.5 Flare: Bildbearbeitung
  * GPT Image 2.5 Sunburst: Text zu Bild
  * GPT Image 2.5 Sunburst: Image Edit



OpenAI

# OpenAI GPT Image 2.5 Node: Flare- und Sunburst-Workflows

Seite kopierenSeite kopieren

Bilder mit den GPT Image 2.5 Flare- und Sunburst-Partner-Nodes in ComfyUI generieren und bearbeiten: schnelle Vorschauen, präzise Bearbeitungen und Vorlagen.

Seite kopierenSeite kopieren

OpenAI GPT Image 2.5 (`gpt-image-2.5`) ist eine Bildmodell-Familie von OpenAI, verfügbar in ComfyUI über Partner-Nodes mit dem Node **OpenAI GPT Image**. Sie ist in zwei Varianten erhältlich, die auf unterschiedliche Phasen des kreativen Prozesses abgestimmt sind:

  * **GPT Image 2.5 Flare** (`gpt-image-2.5-flare`): schnelle Bildgenerierung und Bildbearbeitung, optimiert für rasches Prototyping und kreative Iteration. Die Variante liefert schnelle Vorschauen für die Konzepterkundung, Moodboards, Posterentwürfe, Charakterskizzen und Szenen-Mockups und verbindet solide visuelle Qualität mit geringer Latenz für Workflows mit vielen Versuchen.
  * **GPT Image 2.5 Sunburst** (`gpt-image-2.5-sunburst`): hochwertige Bildgenerierung und Bildbearbeitung für ausgereifte, detailreiche Visuals. Sie bewahrt die Identität des Motivs, komplexe Materialien, eine konsistente Beleuchtung und die Szenenstruktur über Iterationen hinweg und eignet sich damit für die Konzeptverfeinerung, Produktvisuals, Charakterszenen, filmische Hintergründe und fertige Artworks.

Beide Varianten unterstützen Text zu Bild sowie Bildbearbeitung mit Referenzbildern (bis zu 16), eine optionale Maskierung für Inpainting und fünf Qualitätsstufen: `low`, `medium`, `high`, `xhigh` und `max`. Die Vorlagenbibliothek enthält derzeit vier Beispiel-Workflows:

  * **Flare: Text to Image**. Schnelle Postergenerierung aus einem Text-Prompt
  * **Flare: Image Edit**. Wechsel von Outfit und Frisur bei unveränderter Szene
  * **Sunburst: Text to Image**. Hochwertiges redaktionelles Mode-Poster mit gerenderter Typografie
  * **Sunburst: Image Edit**. Hochwertige Bearbeitung von Frisur und Make-up bei konsistentem Motiv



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

## Erste Schritte

  1. Aktualisieren Sie ComfyUI auf die neueste Version. Der Node und die Vorlagen erfordern ComfyUI 0.35.0 oder höher
  2. Suchen Sie in der Node-Bibliothek nach **OpenAI GPT Image** und fügen Sie den Node hinzu
  3. Setzen Sie das Feld `model` auf `gpt-image-2.5-flare` oder `gpt-image-2.5-sunburst`



## Node-Einstellungen

Der Node **OpenAI GPT Image** ruft die Bild-API von OpenAI synchron auf und gibt das generierte Bild zurück. Die Optionen ändern sich je nach ausgewähltem Modell:

  * **model** : `gpt-image-2.5-flare` (schnelle Iteration) oder `gpt-image-2.5-sunburst` (hohe Wiedergabetreue)
  * **prompt** : Textbeschreibung des zu generierenden Bildes oder die Bearbeitungsanweisung, wenn Referenzbilder verbunden sind
  * **size** : `auto`, eine Vorlage wie `1024x1024` oder `3840x2160`, oder `Custom`
  * **custom_width / custom_height** : Wird nur verwendet, wenn `size` auf `Custom` steht. Von 480 bis 3840 in Schritten von 16
  * **background** : `auto`, `opaque` oder `transparent` (beide 2.5-Varianten unterstützen transparente Hintergründe)
  * **quality** : `low`, `medium`, `high`, `xhigh` oder `max`. Beeinflusst Kosten und Generierungszeit
  * **images** : Optionale Referenzbilder für die Bildbearbeitung, bis zu 16
  * **mask** : Optionale Maskierung für Inpainting (weiße Bereiche werden ersetzt). Erfordert genau ein Referenzbild
  * **n** : Wie viele Bilder generiert werden (1 bis 8)
  * **seed** : Aus Kompatibilität zur API beibehalten; das Backend verwendet ihn noch nicht



## GPT Image 2.5 Flare: Text zu Bild

Generieren Sie mit der schnellen Generierung von Flare ein Poster aus einem Text-Prompt. Der Prompt der Vorlage erzeugt ein quadratisches Rennwagen-Poster im Format 1:1, bei dem der Text „GPT IMAGE 2.5“ auf die Karosserie projiziert wird: ein gutes Beispiel dafür, gerenderten Text anzufordern, den die GPT Image-Familie zuverlässig umsetzt.

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

JSON herunterladen oder in der Vorlagenbibliothek nach „GPT Image 2.5 Flare: Text to Image“ suchen

![Vorschau des Workflows GPT Image 2.5 Flare Text zu Bild](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_openai_gpt_image_25_flare_t2i-1.webp) API-Node-Workflows benötigen keine Modell-Downloads: Die Generierung läuft auf der Infrastruktur von OpenAI. Verbinden Sie die Bildausgabe des Nodes mit einem `Save Image` Node und führen Sie den Workflow aus. Tipps:

  1. **Zuerst mit niedriger Qualität iterieren** : Die Vorlage kommt mit `quality` auf `low`, was günstig und schnell ist. Erhöhen Sie den Wert erst für den finalen Lauf
  2. **Text explizit anfordern** : Setzen Sie den exakten Text in Anführungszeichen in Ihren Prompt (zum Beispiel „the words GPT IMAGE 2.5“) und geben Sie an, wo er erscheinen soll
  3. **Unerwünschte Elemente ausschließen** : Der Prompt der Vorlage endet mit einer Liste von Ausschlüssen („No sidebar, no extra UI panels…“), was hilft, Poster sauber zu halten
  4. **Benutzerdefinierte Größen verwenden** : Wählen Sie unter `size` den Eintrag `Custom`, um eine exakte Breite und Höhe in 16-px-Schritten bis 3840 festzulegen



## GPT Image 2.5 Flare: Bildbearbeitung

Bearbeiten Sie ein Eingabebild mit Flare. Die Vorlage zeigt einen Wechsel von Outfit und Frisur, doch der Workflow ist eine allgemeine Bildbearbeitung: Änderungen am Erscheinungsbild einer Figur (Outfit, Frisur, Accessoires, Gesichtsausdruck), Austausch von Objekten, Wechsel des Hintergrunds, Farbanpassungen und jede lokale Änderung, für die Sie eine schnelle Vorschau wünschen. Gut geeignet, um Bearbeitungen zu iterieren, bevor Sie einen finalen Durchlauf in hoher Qualität starten.

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

JSON herunterladen oder in der Vorlagen-Bibliothek nach „GPT Image 2.5 Flare: Image Edit“ suchen

![Vorschau des Workflows GPT Image 2.5 Flare Image Edit](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_openai_gpt_image_25_flare_image_edit-1.webp) Laden Sie diese Datei in den Node `Load Image` hoch:

## Eingabebild: outfit_swap_base_gpt_image25.png

Das Beispiel-Eingabebild, oder verwenden Sie Ihr eigenes.

Tipps:

  1. **Festlegen, was erhalten bleiben soll** : Der Prompt der Vorlage beginnt mit „Keep the background environment… completely unchanged“, bevor die Bearbeitung beschrieben wird. Diese Verankerung hält den Rest des Bildes stabil und funktioniert für jede Art von Bearbeitung: Beschreiben Sie Szene, Pose und Beleuchtung, die erhalten bleiben sollen, und danach die gewünschte Änderung
  2. **Jedes Attribut des Erscheinungsbilds austauschen** : Dieselbe Prompt-Struktur deckt Outfit-Wechsel, Frisuränderungen, Accessoires, Farbschemata oder eine komplette Neugestaltung der Figur ab, während Pose und Szene erhalten bleiben
  3. **Eine Änderung pro Durchlauf** : Beschreiben Sie eine einzelne Bearbeitung (oder eine eng zusammenhängende Gruppe) statt einer Liste unabhängiger Änderungen. Führen Sie stattdessen mehrere Durchläufe aus
  4. **Maskierung für lokale Bearbeitungen** : Verbinden Sie eine Maskierung, um die Bearbeitung auf bestimmte Bereiche zu begrenzen; weiße Bereiche werden ersetzt. Eine Maskierung erfordert genau eine Referenz
  5. **In Flare iterieren, mit Sunburst fertigstellen** : Nutzen Sie Flare, um Bearbeitungsoptionen kostengünstig zu erkunden, und führen Sie den erfolgreichen Prompt anschließend mit `gpt-image-2.5-sunburst` für das finale Rendering erneut aus



## GPT Image 2.5 Sunburst: Text zu Bild

Erzeugen Sie mit Sunburst ein hochwertiges redaktionelles Poster. Der Vorlagen-Prompt ist ein langer, strukturierter redaktioneller Prompt: Szene, Motiv, überdimensionierte Typografie, verstreute grafische Elemente, Bildunterschriftsblock sowie eine vollständige Spezifikation von Palette und Render-Stil. Verwenden Sie ihn als Gerüst für Ihre eigenen Poster-Prompts.

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

JSON herunterladen oder in der Vorlagenbibliothek nach „GPT Image 2.5 Sunburst: Text to Image“ suchen

![Vorschau des Workflows GPT Image 2.5 Sunburst Text zu Bild](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_openai_gpt_image_25_sunburst_t2i-1.webp) Tipps:

  1. **Lange Prompts nach Ebenen strukturieren** : Der Vorlagen-Prompt beschreibt jeweils eine Ebene (Hintergrundszene, Motiv, Typografie, kleine grafische Elemente, Bildunterschrift und dann den globalen Stil). So bleibt jedes Element dort, wo Sie es haben wollten
  2. **Textplatzierung festlegen** : Geben Sie an, welcher Text erscheint, welchen Schriftstil und welche Farbe er hat und was er überlagern soll („Buchstaben, die durch die obere Hälfte des Bildes ziehen, teils hinter dem Biker, teils davor“)
  3. **Palette angeben** : Die exakte Palette („burnt orange, black, desert beige and electric blue“) zusammen mit dem Render-Stil zu nennen, hält das gesamte Bild stimmig
  4. **Qualität für Finalbilder erhöhen** : Bei `high` oder höher zeigt Sunburst seinen Vorteil bei der Detailtreue; für die Exploration bleiben Sie bei `low`



## GPT Image 2.5 Sunburst: Image Edit

Bearbeiten Sie ein Eingabebild mit der hohen Detailtreue von Sunburst. Die Vorlage demonstriert eine Änderung von Frisur und Make-up, doch der Workflow ist allgemeine Bildbearbeitung: das Ersetzen des Erscheinungsbilds einer Figur (Outfit, Frisur, Accessoires), das Einfügen oder Entfernen von Objekten, Stilumwandlung und präzise Teiländerungen. Nutzen Sie ihn für jede Bearbeitung, bei der Identitätstreue und Detailgenauigkeit zählen.

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

JSON herunterladen oder in der Vorlagenbibliothek nach „GPT Image 2.5 Sunburst: Image Edit“ suchen

![Vorschau des Workflows GPT Image 2.5 Sunburst Image Edit](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_openai_gpt_image_25_sunburst_image_edit-1.webp) Laden Sie diese Datei in den Node `Load Image` hoch:

## Eingabebild: hairstyle_makeup_base_gpt_image25.png

Das Beispiel-Eingabebild, oder verwenden Sie Ihr eigenes.

Tipps:

  1. **Behalten-Liste vor Änderungsliste** : Der Prompt der Vorlage nennt zuerst alles, was erhalten bleiben soll („Kopf, Gesicht, Körper, Blumen, Pullover, Hintergrund und Beleuchtung unverändert lassen“) und dann die eine Änderung. Folgen Sie dieser Reihenfolge bei jeder Bearbeitung: Austausch des Erscheinungsbilds, Objektbearbeitungen, Hintergrundaustausch oder Stilumwandlung
  2. **Ersetzen des Erscheinungsbilds einer Figur** : Um einer Figur ein neues Outfit oder Aussehen zu geben, zählen Sie die Identitätsanker auf, die erhalten bleiben sollen (Gesicht, Körperproportionen, Pose, Beleuchtung), und beschreiben Sie dann das neue Erscheinungsbild präzise
  3. **Hohe Subjektkonsistenz** : Sunburst behält die Identität über aufeinanderfolgende Bearbeitungen hinweg bei, was ihn für mehrstufige Bearbeitungsketten und Frame-für-Frame-Generierung mit derselben Figur geeignet macht
  4. **Transparente Hintergründe** : Beide Varianten können `transparent` Hintergründe zurückgeben; nützlich, um das Ergebnis im weiteren Verlauf per Compositing in eine andere Szene einzufügen



War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/tutorials/partner-nodes/openai/gpt-image-2-5.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/tutorials/partner-nodes/openai/gpt-image-2-5)

[GPT Image 2.6](https://docs.comfy.org/de/tutorials/partner-nodes/openai/gpt-image-2-6)[Gpt Image 2](https://docs.comfy.org/de/tutorials/partner-nodes/openai/gpt-image-2)
