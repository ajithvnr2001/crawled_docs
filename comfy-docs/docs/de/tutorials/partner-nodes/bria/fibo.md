---
url: https://docs.comfy.org/de/tutorials/partner-nodes/bria/fibo/
title: Bria FIBO 2.0 in ComfyUI: Text zu Bild und Bildbearbeitung - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:43.880645+00:00
---

# Bria FIBO 2.0 in ComfyUI: Text zu Bild und Bildbearbeitung - ComfyUI

> Source: https://docs.comfy.org/de/tutorials/partner-nodes/bria/fibo/

## Auf dieser Seite

Nach oben

  * Was Bria FIBO 2.0 gut kann
  * Beispielausgaben
    * Bria: FIBO 2.0 Text zu Bild
    * Bria: FIBO 2.0 Bildbearbeitung
    * Bria: Bild-Outpainting



Bria

# Bria FIBO 2.0 in ComfyUI: Text zu Bild und Bildbearbeitung

Seite kopierenSeite kopieren

Bilder mit Bria FIBO 2.0 in ComfyUI generieren und bearbeiten: JSON-Prompts, Instruktions-Edits mit Maskierung und Outpainting.

Seite kopierenSeite kopieren

FIBO 2.0 ist das 8B-Bildmodell von Bria, das Bilder mit einem einzigen Satz von Gewichten generiert und bearbeitet, und es läuft in ComfyUI als Partner-Nodes. Es behält das Training mit strukturierten Bildbeschreibungen bei, auf dem die FIBO-Reihe aufbaut: Prompts werden zu einer Visual GenAI Language (VGL)-Beschreibung erweitert, die Beleuchtung, Komposition, Farbe, Kamera und Schärfentiefe als separate Felder benennt, und beide Nodes geben diese Beschreibung als JSON-String `structured_prompt` zurück. Genau dieses JSON macht FIBO berechenbar. Geben Sie es mit demselben Seed wieder ein, um ein Bild erneut aufzubauen, ändern Sie ein einzelnes Feld, um es zu verfeinern, oder erzeugen Sie es programmatisch. FIBO 2.0 ergänzt die Bearbeitung per Instruktion auf demselben Modell: Beschreiben Sie die Änderung in normaler Sprache, oder übergeben Sie den strukturierten Prompt, und alles, was Sie nicht ändern wollten, bleibt unverändert. Beide Nodes sind Cloud-API-Nodes. Sie benötigen ein Comfy-Konto mit Credits, laden kein Modell herunter und werden pro Ausführung abgerechnet; die Preise finden Sie unter [Partner-Node-Preise](https://docs.comfy.org/de/tutorials/partner-nodes/pricing). Diese Seite behandelt außerdem die Bria-Outpainting-Vorlage, die auf dem Node Bria Expand Image läuft.

## Was Bria FIBO 2.0 gut kann

  * **Ein Modell für beide Richtungen** : Dieselben FIBO 2.0-Gewichte generieren ein neues Bild oder bearbeiten ein vorhandenes
  * **Strukturierte Steuerung** : Beleuchtung, Komposition, Kamera und Stil sind explizite JSON-Felder statt Vermutungen im Prompt
  * **Bearbeitungen, die halten** : Identität, Layout, Beleuchtung und feine Details bleiben außerhalb des Bereichs, den Sie ändern wollten, unverändert
  * **Typografie und Textur** : lesbarer Text im Bild, überzeugende Materialoberflächen und zuverlässigere Anatomie als bei früheren FIBO-Versionen
  * **Lizenzierte Daten** : auf lizenzierten Daten trainiert, mit der Provenienz, die kommerzielle Arbeit benötigt

FIBO 2.0 bewältigt die Bearbeitungen, die Teams am häufigsten benötigen:

  * **Tageszeit und Relighting** : Ändern Sie die Uhrzeit oder die Lichtquelle, ohne die Szene neu aufzubauen
  * **Material- und Texturtausch** : Stoff, Metall, Finish und Kleidung
  * **Bearbeiten maskierter Bereiche** : Beschränken Sie eine Änderung auf einen bemalten Bereich und halten Sie den Rest pixelgenau identisch
  * **Textanpassung** : Wörter in einem Bild neu schreiben oder neu gestalten
  * **Restyling** : ein Foto in einer anderen künstlerischen Richtung neu rendern
  * **Poster und Cover** : textgeführte Layouts, bei denen die Überschrift wörtlich gerendert werden muss



## Beispielausgaben

Eine instruktionsbasierte Bearbeitung im Workflow FIBO 2.0 Image Edit: Die Dachszene bleibt erhalten, nur das Licht wird geändert: ![Bria: FIBO 2.0 Image Edit Beispielausgabe](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/output/api_bria_image_edit.png)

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

### Bria: FIBO 2.0 Text zu Bild

Beschreiben Sie das Bild, wählen Sie eine Form und führen Sie den Workflow aus. FIBO 2.0 erweitert den Prompt zu einer strukturierten Bildbeschreibung, generiert mit 1 MP oder 4 MP und gibt die Bildbeschreibung zusammen mit dem Bild zurück, sodass Sie es später neu erstellen oder verfeinern können. ![Vorschau des Workflows Bria: FIBO 2.0 Text to Image](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_bria_fibo2_t2i-1.webp)

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

Laden Sie die JSON herunter oder suchen Sie in der Vorlagenbibliothek nach „Bria: FIBO 2.0 Text to Image“

**So gehen Sie vor**

  1. **Prompt schreiben** : Beschreiben Sie das Bild in `prompt`. FIBO 2.0 folgt langen, konkreten Vorgaben eng, einschließlich der exakten Formulierung, die im Bild erscheinen soll.
  2. **Form wählen** : `aspect_ratio` ist standardmäßig `1:1`, und die Voreinstellungen decken `16:9`, `9:16`, `4:3`, `3:2` sowie die breiteren Formate `2:1`, `21:9`, `3:1`, `5:1` ab.
  3. **Auflösung wählen** : `resolution` ist `1MP` oder `4MP`.
  4. **Optionale Referenz** : Verbinden Sie ein Foto mit `image`, um Stil oder Inhalt zu steuern. Das Ergebnis ist eine neue Komposition im ausgewählten Seitenverhältnis, keine Bearbeitung dieses Fotos, und es lässt sich nicht mit `structured_prompt` kombinieren.
  5. **Ausführen und iterieren** : Mit `seed` lässt sich ein Ergebnis reproduzieren. Der Ausgang `structured_prompt` enthält die JSON-Bildbeschreibung, sodass Sie sie in einen anderen FIBO 2.0 Node einspeisen können, um ein einzelnes Feld zu verfeinern oder dasselbe Bild später neu zu erstellen.



Die erweiterten Voreinstellungen von FIBO 2.0 (`16:10`, `10:16`, `2:1`, `1:2`, `21:9`, `9:21`, `3:1`, `1:3`, `4:1`, `1:4`, `5:1`, `1:5`) sind auf `1MP` beschränkt und akzeptieren genau eines von `prompt` oder `structured_prompt`. Verwenden Sie die Querformat-Varianten für Banner und Social-Header; Standard-Seitenverhältnisse nehmen beide Felder gemeinsam an.

### Bria: FIBO 2.0 Bildbearbeitung

Bearbeiten Sie ein Bild, indem Sie die Änderung beschreiben, optional mit einer Maskierung, um sie auf einen Bereich zu beschränken. FIBO 2.0 bewahrt Identität, Layout und Details außerhalb des bearbeiteten Bereichs und gibt den strukturierten Prompt für die Bearbeitung zurück, sodass er aus JSON neu aufgebaut oder verfeinert werden kann. ![Vorschau des Workflows Bria: FIBO 2.0 Bildbearbeitung](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_bria_image_edit-1.webp)

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

JSON herunterladen oder in der Vorlagenbibliothek nach “Bria: FIBO 2.0 Image Edit” suchen

**Eingabematerialien** Laden Sie diese Datei in den passenden `LoadImage`-Node hoch:

## sunlit_rooftop_capture.png

`LoadImage`-Node 5 · `sunlit_rooftop_capture.png`

![Eingabebild](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/input/sunlit_rooftop_capture.png)![Beispielausgabe von Bria: FIBO 2.0 Bildbearbeitung](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/output/api_bria_image_edit.png)

**So verwenden Sie es**

  1. **Bild laden** : Laden Sie es in `LoadImage` hoch und verbinden Sie es mit `BriaImageEditNode`.
  2. **Bearbeitung beschreiben** : Schreiben Sie die Änderung in `prompt`, zum Beispiel `Modern architectural photography at night, blue hour`. Verwenden Sie `negative_prompt`, um unerwünschte Elemente fernzuhalten.
  3. **Oder JSON verwenden** : Fügen Sie einen `structured_prompt` aus einem früheren FIBO 2.0-Ergebnis ein, um eine präzise, reproduzierbare Steuerung zu erhalten. Der Node akzeptiert entweder `prompt` oder `structured_prompt`, nicht beides.
  4. **Optionale Maskierung** : Malen Sie den Bereich, der neu generiert werden soll, und verbinden Sie ihn mit `mask`. Ohne Maskierung wird die Bearbeitung auf das gesamte Bild angewendet, und eine Maskierung, die nicht zur Bildgröße passt, wird abgelehnt.
  5. **Anpassen und ausführen** : `guidance_scale` reicht von 3 bis 5 (höhere Werte folgen dem Prompt genauer) und `steps` von 20 bis 50. Mit `seed` lässt sich ein Ergebnis reproduzieren.



### Bria: Bild-Outpainting

Eine professionelle, von Bria unterstützte Outpainting-Vorlage für nahtlose Bild-Erweiterungen und randbewusste Szenenerweiterung. ![Vorschau des Workflows Bria: Image Outpainting](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_bria_image_outpainting-1.webp)

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

JSON herunterladen oder in der Vorlagenbibliothek nach „Bria: Image Outpainting“ suchen

**Eingabematerialien** Laden Sie diese Datei in den passenden `LoadImage`-Node hoch:

## baby_otter.png

`LoadImage`-Node 11 · `baby_otter.png`

![Eingabebild](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/input/baby_otter.png)

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/tutorials/partner-nodes/bria/fibo.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/tutorials/partner-nodes/bria/fibo)

[Hintergrundentfernung](https://docs.comfy.org/de/tutorials/partner-nodes/bria/background-removal)[Seedream 5 Flash](https://docs.comfy.org/de/tutorials/partner-nodes/bytedance/seedream-5-flash)
