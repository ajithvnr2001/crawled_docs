---
url: https://docs.comfy.org/de/tutorials/partner-nodes/recraft/recraft-v4/
title: Bild- und Vektorgenerierung mit Recraft V4 und V4.1 in ComfyUI - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:51.229554+00:00
---

# Bild- und Vektorgenerierung mit Recraft V4 und V4.1 in ComfyUI - ComfyUI

> Source: https://docs.comfy.org/de/tutorials/partner-nodes/recraft/recraft-v4/

## Auf dieser Seite

Nach oben

  * Was Recraft V4 besonders gut kann
  * Beispielausgaben
  * Recraft V4 Text zu Bild Workflow
    * Schritte zum Ausführen des Workflows
    * Bildergalerie
  * Recraft V4 Text zu Vektor Workflow
    * Vektor-Showcase
  * Recraft V4.1 Text-zu-Bild-Workflow
    * Schritte zum Ausführen des Workflows
  * Recraft V4.1 Flash Text-zu-Bild-Workflow
    * Schritte zum Ausführen des Workflows
  * Recraft V4.1 Text-zu-Vektor-Workflow
  * Recraft V4-Stile
    * Workflow für Stil-Referenzen mit Recraft V4
  * Weitere Hinweise



Recraft

# Bild- und Vektorgenerierung mit Recraft V4 und V4.1 in ComfyUI

Seite kopierenSeite kopieren

Professionelle Bilder und produktionsreife Vektoren mit Recraft V4 und V4.1 in ComfyUI generieren

Seite kopierenSeite kopieren

Recraft V4 ist ein Bildgenerierungsmodell für professionelle Designarbeit. Es wurde in Zusammenarbeit mit Designern entwickelt und für Komposition, Beleuchtung, Farbbeziehungen und Materialrealismus optimiert. Recraft V4.1 ist die neueste Aktualisierung der Modellfamilie und darauf ausgelegt, kurze Prompts zu interpretieren und über eine Reihe von Ausgabestilen hinweg natürlichen Fotorealismus zu erzeugen. Recraft V4.1 Flash ist das schnellste und kostengünstigste Modell der V4-Familie: Es generiert pro Durchlauf ein Bild aus einem kurzen Prompt und unterstützt keine Stile.

## Was Recraft V4 besonders gut kann

  * **Raster und Vektor in einem Modell** : fotorealistische Bilder, stilisierte Illustrationen und produktionsreife SVGs aus demselben Modell
  * **Mehr Detailtreue** : sauberere Texturen, präziseres Licht, exaktere Geometrie. Überzeugt auch in komplexen Szenen
  * **Gesichter und Anatomie, die funktionieren** : verlässliche Proportionen und Mimik, auch bei mehreren Personen oder Action-Posen
  * **Textwiedergabe** : gut lesbarer Text für Beschilderung, Verpackungen und Infografiken. Kurze und mittellange Phrasen werden zuverlässig umgesetzt
  * **SVG-Ausgabe** : editierbare Vektoren mit sauberen Linien und korrekter Farbsegmentierung. Vektorausgabe in Produktionsqualität
  * **Prompt-Treue** : folgt detaillierten kreativen Vorgaben genau, einschließlich räumlicher Beziehungen, Materialien und Reflexionen
  * **V4 Pro** : dasselbe Modell, höhere Auflösung. Ausgabe mit 2048×2048 für Druck und Großformat



## Beispielausgaben

Editorial-Fotografie aus einem detaillierten Text-Prompt: ![Beispiel für Straßenfotografie](https://substack-post-media.s3.amazonaws.com/public/images/9fe39ca3-b0ba-4f26-aa26-b3eaa11185de_1792x1024.png) Vektorillustration als Ausgabe, bereit zur Bearbeitung als SVG: ![Dachillustration](https://substack-post-media.s3.amazonaws.com/public/images/571c5214-5c7f-43f9-81c4-80cad1e5578b_1792x1024.png) Recraft V4.1 Text zu Bild, erzeugt natürlichen Fotorealismus aus einem kurzen Prompt: ![Ausgabe von Recraft V4.1 Text zu Bild](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/output/api_recraft_v4_1_t2i.png)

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

## Recraft V4 Text zu Bild Workflow

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

JSON herunterladen oder in der Vorlagenbibliothek nach „Recraft v4: Text to Image“ suchen

![Vorschau des Recraft V4 Text zu Bild Workflows](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_recraft_v4_t2i-1.webp)

### Schritte zum Ausführen des Workflows

  1. (Optional) Passen Sie den Node `Recraft Style` an, um den visuellen Stil zu steuern
  2. (Optional) Bearbeiten Sie den Parameter `prompt` im Node `Recraft Text to Image`
  3. (Optional) Ändern Sie den Parameter `size` für andere Abmessungen der Ausgabe
  4. Klicken Sie auf die Schaltfläche `Run` oder verwenden Sie die Tastenkombination `Ctrl(cmd) + Enter`, um das Bild zu generieren
  5. Nachdem die API das Ergebnis zurückgegeben hat, sehen Sie das generierte Bild im Node `Save Image`



### Bildergalerie

![Beispiel: Streetfotografie](https://substack-post-media.s3.amazonaws.com/public/images/9fe39ca3-b0ba-4f26-aa26-b3eaa11185de_1792x1024.png) _Ganzkörper-Editorial-Streetfoto einer jungen Person in einem übergroßen Vintage-Flanellhemd von Fear of God über einem verblichenen Pyrex Vision Hoodie, ausgefranster Wide-Leg-Denim, originaler Just Don Snapback mit Python-Schirm und abgetragenen Nike Dunk Lows. Aufgenommen auf einem rauen Bürgersteig in Brooklyn zur goldenen Stunde, 35-mm-Filmkorn._ ![Hypebeast-Editorial](https://substack-post-media.s3.amazonaws.com/public/images/9fd968f1-f5f9-42a9-973d-74bd163babde_2560x1664.png) _Ganzkörper-Outfit-Aufnahme: elektrisch blauer und korallfarbener Camo-Hoodie, dazu passende Camo-Jogger, weiße G-Shock-Uhr, mattschwarze Techwear-Umhängetasche mit Harness und New Balance 550 in Creme. Beton-Parkhaus als Hintergrund, hartes fluoreszierendes Deckenlicht mit scharfen Schatten._ ![Action-Aufnahme](https://substack-post-media.s3.amazonaws.com/public/images/a8643f80-8cc4-4246-a95a-bed1f9ee10f1_2560x1664.png) _Fischaugenobjektiv, aufgenommen aus einem leeren Betonpool: Ein Mann in einer Shearling-Bomberjacke und einer transparenten PVC-Hülle ist mitten im Kickflip am Beckenrand direkt über der Kamera, das Board löst sich von seinen Füßen, sein geschichtetes Outfit fängt den Wind und fächert sich auf, darunter kommt das Hockeytrikot zum Vorschein._

## Recraft V4 Text zu Vektor Workflow

Recraft V4 kann direkt produktionsreife SVG-Vektorausgaben generieren. Das ist nützlich für Logos, Symbole, Markenassets oder alles, was skalierbar sein muss. SVG-Ausgaben sind mit Illustrator, Figma und Sketch kompatibel.

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

JSON herunterladen oder in der Vorlagenbibliothek nach „Recraft v4: Text to Vector“ suchen

![Vorschau des Recraft V4 Text zu Vektor Workflows](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_recraft_v4_text_to_vector-1.webp)

### Vektor-Showcase

![Dachterrassen-Illustration](https://substack-post-media.s3.amazonaws.com/public/images/571c5214-5c7f-43f9-81c4-80cad1e5578b_1792x1024.png) _Eine Gruppe Freunde entspannt auf einer Dachterrasse bei Sonnenuntergang, Lichterketten über ihnen, eine Person kümmert sich um einen kleinen Grill, eine andere zupft eine Ukulele, ein Hund döst auf einer Decke neben einer Kühlbox: warme, entspannte Lifestyle-Illustration im Retro-Stil_ ![Boombox-Illustration](https://substack-post-media.s3.amazonaws.com/public/images/748f04c7-50b9-433d-93cb-c619984c8e89_1792x1024.png) _Eine gigantische Neon-Boombox, die Musik in voller Lautstärke abspielt, Blitze und Schallwellen schießen aus den Lautsprechern, schmelzende Kassettenbänder wirbeln um sie herum und ein übergroßer Kopfhörer hängt obenauf: kühn, chaotisch und elektrisierend_ ![Katzen-Sticker](https://substack-post-media.s3.amazonaws.com/public/images/3ddce7b4-8f37-4256-bd93-2e5796dfacca_1024x1024.png) _Bezaubernder Katzen-Sticker, die Katze benutzt ComfyUI auf einem winzigen Laptop_

## Recraft V4.1 Text-zu-Bild-Workflow

Generieren Sie mit Recraft V4.1 fotorealistische und illustrative Bilder aus Text-Prompts und erhalten Sie ein hochwertiges Bild pro Generierung. Das Modell interpretiert kurze Prompts und liefert natürliche, fotorealistische Ergebnisse.

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

JSON herunterladen oder in der Vorlagenbibliothek nach „Recraft 4.1: Text to Image“ suchen

![Vorschau des Recraft V4.1 Text-zu-Bild-Workflows](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_recraft_v4_1_t2i-1.webp) ![Ausgabe des Recraft V4.1 Text-zu-Bild-Workflows](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/output/api_recraft_v4_1_t2i.png)

### Schritte zum Ausführen des Workflows

  1. (Optional) Ändern Sie den Node `Recraft Style`, um den visuellen Stil zu steuern
  2. (Optional) Bearbeiten Sie den Parameter `prompt` im Node `Recraft Text to Image`
  3. (Optional) Ändern Sie den Parameter `size` für andere Abmessungen der Ausgabe
  4. Klicken Sie auf die Schaltfläche `Run` oder verwenden Sie die Tastenkombination `Ctrl(cmd) + Enter`, um das Bild zu generieren
  5. Nachdem die API das Ergebnis zurückgegeben hat, sehen Sie das generierte Bild im Node `Save Image`



## Recraft V4.1 Flash Text-zu-Bild-Workflow

Generieren Sie pro Durchlauf ein Bild mit Recraft V4.1 Flash, dem schnellsten und kostengünstigsten Modell der V4-Familie. Es unterstützt die Standardgrößen-Voreinstellungen von V4, bietet jedoch keine Stilsteuerung. Damit eignet es sich für die Generierung in großem Umfang, schnelle Iterationen und die rasche Erkundung von Konzepten.

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

JSON herunterladen oder in der Vorlagen-Bibliothek nach „Recraft 4.1 flash: Text to Image“ suchen

![Ausgabe von Recraft V4.1 Flash Text zu Bild](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/output/api_recraft_v4_1_flash_t2i.png)

### Schritte zum Ausführen des Workflows

  1. (Optional) Bearbeiten Sie den Parameter `prompt` im Node `Recraft V4 Text to Image`
  2. (Optional) Setzen Sie `model` auf `recraftv4_1_flash`
  3. (Optional) Ändern Sie den Parameter `size` für andere Abmessungen der Ausgabe
  4. Klicken Sie auf die Schaltfläche `Run` oder verwenden Sie die Tastenkombination `Ctrl(cmd) + Enter`, um das Bild zu generieren
  5. Nachdem die API das Ergebnis zurückgegeben hat, sehen Sie das generierte Bild im Node `Save Image`



## Recraft V4.1 Text-zu-Vektor-Workflow

Generieren Sie mit Recraft V4.1 ein klares, flaches Vektorlogo aus einem Text-Prompt. Das Ergebnis ist eine skalierbare SVG-Ausgabe, ohne dass eine Dateieingabe erforderlich ist. Ideal für Branding und Logodesign, Vektorillustrationsprojekte und konsistente Grafiken in flachen Farben.

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

JSON herunterladen oder in der Vorlagenbibliothek nach „Recraft 4.1: Text to Vector“ suchen

![Vorschau des Recraft V4.1 Text-zu-Vektor-Workflows](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_recraft_v4_1_text_to_vector-1.webp)

## Recraft V4-Stile

Die Generierungs-Nodes von Recraft V4 und V4.1 können einen wiederverwendbaren Stil anwenden. Übergeben Sie eine `style_id` oder verbinden Sie Stil-Referenzbilder, damit jede Ausgabe denselben Look behält.

  * **Recraft V4 Stil erstellen** : Erstellt aus 1 bis 10 Referenzbildern einen wiederverwendbaren Stil und gibt eine `style_id` zurück. Der Stil funktioniert mit jedem Modell von Recraft V4 und V4.1 desselben Ausgabetyps (Raster oder Vektor), und die Gesamtgröße der Referenzbilder ist auf 10 MB begrenzt
  * **Modelle, die einen Stil erfordern** : Die Modelle `recraftv4_styles` und `recraftv4_styles_pro` sowie ihre Vektorvarianten erfordern immer eine `style_id` oder Stil-Referenzbilder. Andere V4-Modelle akzeptieren Stile als optionale Eingabe
  * **Stil-Eingaben** : `style_id` und `style_references` lassen sich nicht in einem Lauf kombinieren. Stil-Referenzbilder werden zusätzlich zur Generierung abgerechnet, und der Node gibt die erstellte `style_id` zur Wiederverwendung zurück
  * **Stil-Abgleich** : `precise` reproduziert den Stil im Detail, `flexible` trifft den allgemeinen Look



### Workflow für Stil-Referenzen mit Recraft V4

Generieren Sie Bilder im Stil eines oder mehrerer Referenzbilder mit Recraft V4-Stilen. Die Vorlage erstellt mit dem Node Recraft V4 Stil erstellen aus vier Referenzbildern eine wiederverwendbare `style_id` und speist diese anschließend in eine Generierung mit Recraft V4 Text zu Bild ein. Ein Training oder Fine-Tuning ist nicht erforderlich: Der Stil übernimmt Textur, Komposition und Rendering allein aus den Referenzen. ![Vorschau des Workflows für Stil-Referenzen mit Recraft V4](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_recraft_v4_style_reference-1.webp)

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

JSON herunterladen oder in der Vorlagenbibliothek nach „Recraft V4: Style-Reference Image Generation“ suchen

## Stil-Referenz 1: recraft_v4_style_ref_1.png

Stil-Referenz für den Workflow, oder verwenden Sie Ihre eigenen Bilder.

## Stil-Referenz 2: recraft_v4_style_ref_2.png

Stil-Referenz für den Workflow, oder verwenden Sie Ihre eigenen Bilder.

## Stil-Referenz 3: recraft_v4_style_ref_3.png

Stil-Referenz für den Workflow, oder verwenden Sie Ihre eigenen Bilder.

## Stil-Referenz 4: recraft_v4_style_ref_4.png

Stil-Referenz für den Workflow, oder verwenden Sie Ihre eigenen Bilder.

Die erstellte Stil-ID wird in `ComfyUI/output/Recraft_Style_v4/` gespeichert, und Sie können den Speicherort mit dem `filename_prefix` des Speicher-Nodes anpassen. Verwenden Sie dieselbe Stil-ID in zukünftigen Generierungen erneut, damit der Look über alle Läufe hinweg konsistent bleibt.

## Weitere Hinweise

  * **Recraft Style** : Bietet verschiedene voreingestellte Stile wie realistische Fotos, digitale Kunst und Logo-Designs
  * **Seed-Parameter** : Wird nur verwendet, um zu bestimmen, ob der Node erneut ausgeführt werden soll; das tatsächliche Generierungsergebnis wird vom Seed-Wert nicht beeinflusst



War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/tutorials/partner-nodes/recraft/recraft-v4.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/tutorials/partner-nodes/recraft/recraft-v4)

[Qwen Image 3 0 Pro](https://docs.comfy.org/de/tutorials/partner-nodes/qwen/qwen-image-3-0-pro)[Recraft Text To Image](https://docs.comfy.org/de/tutorials/partner-nodes/recraft/recraft-text-to-image)
