---
url: https://docs.comfy.org/de/tutorials/partner-nodes/bria/background-removal/
title: Hintergrundentfernung mit Bria in ComfyUI - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:43.636216+00:00
---

# Hintergrundentfernung mit Bria in ComfyUI - ComfyUI

> Source: https://docs.comfy.org/de/tutorials/partner-nodes/bria/background-removal/

## Auf dieser Seite

Nach oben

  * Wofür Bria Background Removal geeignet ist
  * Beispielausgaben
    * Bria: Bildhintergrund entfernen
    * Bria: Hintergrund gezielt entfernen
  * Hintergrundverarbeitung für Videos
    * Bria: Video-Hintergrund entfernen
    * Bria: Video-Hintergrund entfernen (transparent)
    * Bria: Video-Greenscreen
    * Bria: Video-Hintergrund ersetzen



Bria

# Hintergrundentfernung mit Bria in ComfyUI

Seite kopierenSeite kopieren

Entfernen Sie Hintergründe aus Bildern und Videos in ComfyUI mit Bria Partner-Nodes: geführte Entfernung, transparentes Video, Green Screen und Ersatz.

Seite kopierenSeite kopieren

Brias KI-Modelle zur Hintergrundverarbeitung sind jetzt über Partner-Nodes in ComfyUI verfügbar. Diese Seite behandelt **Image Background Removal** , **Guided Image Background Removal** , **Video Background Removal** , **Transparent Video Background** , **Video Green Screen** und **Video Background Replacement**.

## Wofür Bria Background Removal geeignet ist

  * **Bildhintergrund entfernen** : Entfernt automatisch den Hintergrund eines Bildes und gibt das Ergebnis mit transparentem Hintergrund zurück
  * **Geführtes Entfernen des Bildhintergrunds** : Behält das Motiv, das ein Prompt beschreibt, und entfernt den Rest, sodass ein einzelnes Motiv aus einer belebten Szene ausgeschnitten werden kann, statt alles zu behalten, was kein Hintergrund ist
  * **Video-Hintergrundentfernung** : Ersetzt den Hintergrund eines Videos durch eine Volltonfarbe Ihrer Wahl oder gibt das Video mit Transparenz aus
  * **Video-Green-Screen** : Wendet einen professionellen Chroma-Key-Effekt mit grünem oder blauem Screen an, mit Presets wie broadcast_green, chroma_green und blue_screen
  * **Video-Hintergrundaustausch** : Ersetzt den Hintergrund eines Videos durch ein benutzerdefiniertes Bild oder ein anderes Video
  * **Unterstützung für Kurzvideos** : Die Verarbeitung von Videohintergründen akzeptiert Eingabevideos mit bis zu 60 Sekunden



## Beispielausgaben

Entfernt den Bildhintergrund und gibt das Motiv auf transparentem Hintergrund zurück: ![Beispielausgabe für Bria: Remove Image Background](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/output/utility_bria_remove_image_background.png)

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

### Bria: Bildhintergrund entfernen

Laden Sie ein Bild hoch, um dessen Hintergrund automatisch über die Bria API zu entfernen. Das Ergebnis wird als Bild mit transparentem Hintergrund zurückgegeben. Die **Modell** -Auswahl des Nodes wechselt zwischen `RMBG2` (Standard) und `RMBG3`. ![Workflow-Vorschau für Bria: Remove Image Background](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/utility_bria_remove_image_background-1.webp)

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

JSON herunterladen oder in der Vorlagenbibliothek nach “Remove Background: Bria” suchen

**Eingabematerialien** Laden Sie diese Datei in den passenden `LoadImage`-Node hoch:

## denim_girl.png

`LoadImage`-Node 26 · `denim_girl.png`

![Eingabebild](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/input/denim_girl.png)![Beispielausgabe für Bria: Remove Image Background](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/output/utility_bria_remove_image_background.png)

### Bria: Hintergrund gezielt entfernen

Entfernt den Hintergrund eines Bildes und behält dabei die Bereiche bei, die ein Prompt beschreibt. Statt alles beizubehalten, was nicht Hintergrund ist, beschränkt der Node die Freistellung auf das von Ihnen benannte Motiv. So bleibt eine Person oder ein Objekt aus einer belebten Szene vollständig erhalten. Die ursprünglichen Pixel werden in voller Auflösung mit einem neuen Alphakanal zurückgegeben. ![Workflow-Vorschau für Bria: Guided Remove Background](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_bria_guided_remove_background-1.webp)

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

JSON herunterladen oder in der Vorlagenbibliothek nach “Bria: Guided Background Removal” suchen

**Eingabematerialien** Laden Sie diese Datei in den passenden `LoadImage`-Node hoch:

## bria_guided_person.png

In den `LoadImage`-Node laden

Der `prompt` benennt, was erhalten bleibt, zum Beispiel `the man in the blue shirt` oder `only the shoes`. Ein Prompt, der zu nichts passt, liefert ein vollständig transparentes Bild. Ist `moderation` aktiviert, werden separate Schalter für visuelle Eingabe und Ausgabe angezeigt; ist es deaktiviert, werden diese übersprungen. Für eine einfache Freistellung ohne Guidance verwenden Sie oben **Bria: Remove Image Background**.

## Hintergrundverarbeitung für Videos

Mit den Nodes von Bria zur Videohintergrundverarbeitung können Sie Videohintergründe entfernen, ersetzen oder Chroma-Key-Effekte darauf anwenden. Das Eingabevideo darf höchstens 60 Sekunden lang sein.

### Bria: Video-Hintergrund entfernen

Ersetzen Sie den Hintergrund eines Videos durch eine Volltonfarbe Ihrer Wahl. ![Bria: Remove Video Background Workflow-Vorschau](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_bria_remove_video_background-1.webp)

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

JSON herunterladen oder in der Vorlagenbibliothek nach „Remove Background: Bria Solid Color“ suchen

**Eingabematerialien** Laden Sie diese Datei in den passenden Node `LoadVideo` hoch:

## spear_warrior.mp4

`LoadVideo` Node 4 · `spear_warrior.mp4`

### Bria: Video-Hintergrund entfernen (transparent)

Entfernen Sie den Hintergrund aus einem Video und geben Sie es mit Transparenz aus. ![Bria: Remove Video Background \(Transparent\) Workflow-Vorschau](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_bria_remove_video_background_transparent-1.webp)

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

JSON herunterladen oder in der Vorlagenbibliothek nach „Remove Background: Bria Transparent“ suchen

**Eingabematerialien** Laden Sie diese Datei in den passenden Node `LoadVideo` hoch:

## ad_video_demo.mp4

`LoadVideo` Node 5 · `ad_video_demo.mp4`

### Bria: Video-Greenscreen

Wenden Sie einen professionellen Chroma-Key-Effekt für Green- oder Blue-Screen auf Ihr Video an, mit mehreren Voreinstellungen wie broadcast_green, chroma_green und blue_screen. ![Bria: Video Green Screen Workflow-Vorschau](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_bria_video_green_screen-1.webp)

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

JSON herunterladen oder in der Vorlagenbibliothek nach „Green Screen: Bria“ suchen

**Eingabematerialien** Laden Sie diese Datei in den passenden Node `LoadVideo` hoch:

## investigator.mp4

`LoadVideo` Node 5 · `investigator.mp4`

### Bria: Video-Hintergrund ersetzen

Ersetzen Sie den Hintergrund eines Videos durch ein benutzerdefiniertes Bild oder ein anderes Video. ![Bria: Video Replace Background Workflow-Vorschau](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_bria_video_replace_background-1.webp)

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

JSON herunterladen oder in der Vorlagenbibliothek nach „Replace Background: Bria“ suchen

**Eingabematerialien** Laden Sie diese Dateien in die passenden Nodes `LoadVideo` und `LoadImage` hoch:

## stained_window_vintage_woman.mp4

`LoadVideo` Node 4 · `stained_window_vintage_woman.mp4`

## gothic_hall_light_rays.png

`LoadImage` Node 8 · `gothic_hall_light_rays.png`

![gothic_hall_light_rays.png](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/input/gothic_hall_light_rays.png)

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/tutorials/partner-nodes/bria/background-removal.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/tutorials/partner-nodes/bria/background-removal)

[Bildbearbeitung](https://docs.comfy.org/de/tutorials/partner-nodes/bria/image-editing)[FIBO 2.0](https://docs.comfy.org/de/tutorials/partner-nodes/bria/fibo)
