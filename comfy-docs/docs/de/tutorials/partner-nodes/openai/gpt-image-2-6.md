---
url: https://docs.comfy.org/de/tutorials/partner-nodes/openai/gpt-image-2-6/
title: OpenAI GPT Image 2.6: Flare- und Sunburst-Workflows - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:50.007589+00:00
---

# OpenAI GPT Image 2.6: Flare- und Sunburst-Workflows - ComfyUI

> Source: https://docs.comfy.org/de/tutorials/partner-nodes/openai/gpt-image-2-6/

## Auf dieser Seite

Nach oben

  * Erste Schritte
  * Node-Einstellungen
  * GPT Image 2.6 Flare: Text zu Bild
  * GPT Image 2.6 Flare: Bild bearbeiten
  * GPT Image 2.6 Sunburst: Text zu Bild
  * GPT Image 2.6 Sunburst: Bildbearbeitung
  * GPT Image 2.6 GIF: Animierte Ausgabe
  * GPT Image 2.6 SVG: Vektorausgabe



OpenAI

# OpenAI GPT Image 2.6: Flare- und Sunburst-Workflows

Seite kopierenSeite kopieren

GPT Image 2.6 Flare und Sunburst Partner-Nodes in ComfyUI: Bilder generieren und bearbeiten, schnelle Entwürfe, detailgenaue Renderings, sechs Vorlagen inkl. GIF und SVG.

Seite kopierenSeite kopieren

GPT Image 2.6 ist die Bildmodellfamilie von OpenAI und in ComfyUI über den Partner-Node **OpenAI GPT Image 2.6** verfügbar. Sie kommt in zwei Varianten:

  * **Flare** (`gpt-image-2.6-flare`): liefert in Sekunden einen Entwurf und hält das Layout bei dichten Postern und Produktaufnahmen zusammen. Verwenden Sie diese Variante für Konzeptdurchläufe, Moodboards und typografielastige Entwürfe
  * **Sunburst** (`gpt-image-2.6-sunburst`): investiert sein Render-Budget in feine Texturen, kleine Schrift und Materialien und hält Motive und Beleuchtung über mehrere Durchläufe hinweg konsistent. Verwenden Sie diese Variante für fertige Visuals und dichte Layouts, in denen Details standhalten müssen

Beide Varianten unterstützen Text zu Bild und Bildbearbeitung, mit bis zu 16 Referenzbildern, einer optionalen Annotationsebene für lokale Bearbeitungen, Qualitätsstufen von `low` bis `max` und einer `complexity`-Steuerung, die festlegt, wie stark das Modell das Bild vor dem Rendern plant. Der Node gibt pro Durchlauf ein Bild zurück. Der Node **OpenAI GPT Image** führt dieselben Varianten 2.6 und 2.5 mit `n` bis 8 und Maskierungs-Inpainting aus und ist die Stelle, an der GPT Image 2 ausgewählt wird.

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

  1. Aktualisieren Sie ComfyUI auf einen Nightly-Build nach 0.44.2. Die Annotationsebene sowie die GIF- und SVG-Nodes sind in 0.44.2 oder früheren Builds nicht enthalten; legen Sie in der Desktop-Version den Update-Kanal auf **Latest on GitHub** fest
  2. Suchen Sie in der Node-Bibliothek nach **OpenAI GPT Image 2.6** und fügen Sie den Node hinzu
  3. Setzen Sie `model` auf `gpt-image-2.6-flare` oder `gpt-image-2.6-sunburst`
  4. Verbinden Sie die Bildausgabe des Nodes mit einem Save Image-Node oder öffnen Sie eine der sechs Vorlagen unten



## Node-Einstellungen

  * **model** : `gpt-image-2.6-flare` für schnelle Iteration, `gpt-image-2.6-sunburst` für detailorientierte Renders
  * **prompt** : was generiert werden soll, oder die Bearbeitungsanweisung, wenn Referenzbilder verbunden sind
  * **size** : `auto`, eine Voreinstellung wie `1024x1024` oder `3840x2160`, oder `Custom`
  * **custom_width / custom_height** : werden nur verwendet, wenn `size` `Custom` ist, von 480 bis 3840 in Schritten von 16
  * **background** : `auto`, `opaque` oder `transparent`
  * **quality** : `low`, `medium`, `high`, `xhigh` oder `max`. Beeinflusst Kosten und Generierungszeit
  * **complexity** : `low`, `medium` oder `high` (Standard). Wie stark das Modell das Bild vor dem Rendern plant
  * **images** : optionale Referenzbilder für die Bearbeitung, bis zu 16
  * **markup / markup_alpha** : optionale Annotationsebene für lokale Bearbeitungen. Verbinden Sie ein Bild, das über das erste Referenzbild gezeichnet wurde, mit `markup`, und eine Maskierung mit `markup_alpha`, wobei Weiß die Annotationspixel markiert und nicht den gesamten zu bearbeitenden Bereich. Verbinden Sie entweder beide oder keines, und beide müssen der Größe des Referenzbilds entsprechen. Der Maskenausgang des Maler-Nodes passt direkt zu `markup_alpha`; eine Maskierung aus Load Image benötigt zuerst Invert Mask
  * **seed** : wird für die API-Kompatibilität beibehalten, das Backend verwendet ihn noch nicht

Flare ist der günstigere Weg, um einen Prompt zu finden, der funktioniert. Führen Sie ihn mit `low`\- oder `medium`-Qualität aus, bis die Komposition passt, und führen Sie den erfolgreichen Prompt dann für das finale Bild erneut auf Sunburst aus.

## GPT Image 2.6 Flare: Text zu Bild

Generieren Sie ein Poster aus einem Text-Prompt. Die Vorlage erfordert gerenderten Text und ein dichtes Layout. Genau dort zählt die Geschwindigkeit von Flare: Sie können den Wortlaut überarbeiten, ohne jedes Mal für die finale Qualität zu zahlen.

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

JSON herunterladen oder in der Vorlagenbibliothek nach „GPT Image 2.6 Flare: Text to Image“ suchen

![Vorschau des Workflows GPT Image 2.6 Flare Text zu Bild](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_openai_gpt_image_26_flare_t2i-1.webp)

## GPT Image 2.6 Flare: Bild bearbeiten

Ändern Sie ein Detail eines Fotos und lassen Sie den Rest unverändert: Behalten Sie Gesicht, Pose, Bildausschnitt und Beleuchtung bei und ändern Sie dann das Outfit, die Haare oder ein einzelnes Objekt.

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

Laden Sie die JSON-Datei herunter oder suchen Sie in der Vorlagenbibliothek nach „GPT Image 2.6 Flare: Image Edit“.

![Vorschau des Workflows GPT Image 2.6 Flare: Bild bearbeiten](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_openai_gpt_image_26_flare_image_edit-1.webp) Laden Sie diese Datei in den Node `Load Image` hoch:

## Eingabebild: young_man_windblown.png

Das Beispiel-Eingabebild oder verwenden Sie Ihr eigenes Bild

## GPT Image 2.6 Sunburst: Text zu Bild

Generieren Sie ein fertiges Poster mit gerenderter Schrift und feiner Textur. Der Prompt der Vorlage beschreibt Ebene für Ebene: Szene, Motiv, Typografie, kleine grafische Elemente, dann die Farbpalette und den Renderstil.

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

Laden Sie JSON herunter oder suchen Sie in der Vorlagenbibliothek nach „GPT Image 2.6 Sunburst: Text to Image“.

![Vorschau des Workflows GPT Image 2.6 Sunburst Text zu Bild](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_openai_gpt_image_26_sunburst_t2i-1.webp)

## GPT Image 2.6 Sunburst: Bildbearbeitung

Bearbeiten Sie ein Foto, während Kamerawinkel, Bildausschnitt, Position des Motivs und Licht identisch bleiben. Sunburst gibt feine Texturen und kleine Schrift präzise wieder, sodass Poster und dichte Szenen auch beim zweiten oder dritten Durchlauf überzeugen.

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

JSON herunterladen oder in der Vorlagenbibliothek nach „GPT Image 2.6 Sunburst: Image Edit“ suchen

![Vorschau des Workflows „GPT Image 2.6 Sunburst Image Edit“](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_openai_gpt_image_26_sunburst_image_edit-1.webp) Laden Sie diese Datei über den Node `Load Image` hoch:

## Eingabebild: api_openai_gpt_image_26_sunburst_image_edit_input.png

Das beispielhafte Eingabebild, oder verwenden Sie Ihr eigenes Bild

## GPT Image 2.6 GIF: Animierte Ausgabe

Der Node **OpenAI GPT Image 2.6 GIF** erzeugt aus einem Prompt ein animiertes GIF und gibt dessen Frames und die Bildrate zurück. Verbinden Sie `frames` und `fps` mit **Animiertes WEBP speichern** , **Animiertes PNG speichern** oder **WEBM speichern** , um die Datei zu schreiben.

  * **model** : `gpt-image-2.6-flare` oder `gpt-image-2.6-sunburst`
  * **size** : 12 Frame-Größen von `384x384` bis `1280x720` oder `720x1280`, standardmäßig `512x512`. Bei größeren Frames passen nur weniger Frames hinein
  * **frame_count** : 2 bis 16 Frames, standardmäßig 9. Frames werden in Stufen abgerechnet: 2-8, 9, 10-12, 13-16
  * **frame_duration_ms** : wie lange jedes Frame sichtbar bleibt, 20 bis 2000 ms, standardmäßig 200. Daraus ergibt sich `fps`, 200 ms ergeben also 5 fps
  * **background** : `opaque` oder `transparent`. **Animiertes WEBP speichern** , **Animiertes PNG speichern** und **WEBM speichern** mit vp9 behalten die Transparenz bei
  * **quality** und **complexity** : Qualität jedes Frames und wie stark das Modell die Animation plant
  * **seed** : steuert, ob der Node erneut ausgeführt wird; die Ergebnisse sind unabhängig vom Seed nicht deterministisch

![Vorschau des Workflows für das animierte GIF mit GPT Image 2.6 Flare](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_openai_gpt_image_26_flare_gif-1.webp)

## Workflow herunterladen

Laden Sie die JSON herunter oder suchen Sie in der Vorlagenbibliothek nach „GPT Image 2.6 Flare: Animated GIF Loop“

Die Vorlage fordert per Prompt eine flache Sticker-Schleife an und speichert das Ergebnis als animiertes WebP, da das Kern-ComfyUI keinen GIF-Encoder besitzt. Fordern Sie die Bewegung im Prompt an: Eine Schleife mit 9 Frames bei 200 ms läuft mit 5 fps.

## GPT Image 2.6 SVG: Vektorausgabe

Der **OpenAI GPT Image 2.6 SVG** -Node erzeugt aus einem Prompt ein bearbeitbares SVG. Das Ergebnis ist Vektor-Markup, daher bleiben Formen und Text in einem Vektor-Editor bearbeitbar. Verbinden Sie seine `svg`-Ausgabe mit **Save SVG** , um die `.svg`-Datei zu schreiben.

  * **model** : `gpt-image-2.6-flare` oder `gpt-image-2.6-sunburst`
  * **size** : `1024x1024`, `1024x1536` oder `1536x1024`
  * **background** : `auto`, `opaque` oder `transparent`
  * **quality** und **complexity** : Qualität des Referenzbilds, aus dem das SVG gezeichnet wird, und wie viel Planung das Modell dafür vornimmt
  * **seed** : steuert, ob der Node erneut ausgeführt wird; die Ergebnisse sind unabhängig vom Seed nicht deterministisch

![Vorschau des Workflows für das Vektor-SVG GPT Image 2.6 Sunburst](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_openai_gpt_image_26_sunburst_svg-1.webp)

## Workflow herunterladen

Laden Sie die JSON herunter oder suchen Sie in der Vorlagenbibliothek nach „GPT Image 2.6 Sunburst: Vector SVG“

Die Vorlage verlangt eine explizite Hex-Palette und eine einzige kräftige Strichstärke, wodurch die Formen geschlossen bleiben. Grafik mit Buchstaben ist weiterhin unzuverlässig, deshalb wird kein Text angefordert. Der Canvas kann keine `.svg`-Datei öffnen; öffnen Sie den Graphen erneut aus der JSON der Vorlage oder aus der Warteschlange.

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/tutorials/partner-nodes/openai/gpt-image-2-6.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/tutorials/partner-nodes/openai/gpt-image-2-6)

[MiniMax H3 Image](https://docs.comfy.org/de/tutorials/partner-nodes/minimax/minimax-h3-image)[GPT Image 2.5](https://docs.comfy.org/de/tutorials/partner-nodes/openai/gpt-image-2-5)
