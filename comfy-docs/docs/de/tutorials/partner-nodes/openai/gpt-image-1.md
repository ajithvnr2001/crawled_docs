---
url: https://docs.comfy.org/de/tutorials/partner-nodes/openai/gpt-image-1/
title: OpenAI GPT-Image-1 in ComfyUI: Text zu Bild und Inpainting - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:49.817469+00:00
---

# OpenAI GPT-Image-1 in ComfyUI: Text zu Bild und Inpainting - ComfyUI

> Source: https://docs.comfy.org/de/tutorials/partner-nodes/openai/gpt-image-1/

## Auf dieser Seite

Nach oben

  * Wofür GPT-Image-1 geeignet ist
  * Beispielausgaben
  * Parameterbeschreibung
    * Erforderliche Parameter
    * Widget-Parameter
    * Optionale Parameter
  * Nutzungsbeispiele
    * Beispiel für Text zu Bild
    * Beispiel für Bild zu Bild
    * Beispiel für mehrere Bildeingaben
    * Inpainting-Workflow
  * Häufig gestellte Fragen



OpenAI

# OpenAI GPT-Image-1 in ComfyUI: Text zu Bild und Inpainting

Seite kopierenSeite kopieren

Bilder mit OpenAI GPT-Image-1 in ComfyUI generieren und bearbeiten: Text zu Bild, Bild zu Bild mit Referenz, maskiertes Inpainting und mehrere Bildeingänge.

Seite kopierenSeite kopieren

Der OpenAI-Bild-Node bietet `gpt-image-1` nicht mehr an. Wählen Sie `gpt-image-2` oder ein neueres Modell im Feld `model` des Nodes aus; die folgenden Schritte und Parameter gelten weiterhin.

![Screenshot des OpenAI GPT-Image-1-Node](https://mintcdn.com/dripart/Rig0_LOInmwVbVSB/images/comfy_core/api_nodes/openai-gpt-image-1.jpg?fit=max&auto=format&n=Rig0_LOInmwVbVSB&q=85&s=243b4200a707b55f1c4fd88d4edf51a9) Diese Seite behandelt den OpenAI GPT Image Node in ComfyUI: Text zu Bild, ein Referenzbild, mehrere Referenzen und maskiertes Inpainting, mit den GPT-Image-Modellen, die der Node anbietet. Der Node **OpenAI GPT-Image-1** generiert Bilder synchron über die Bildgenerierungs-API von OpenAI. Er empfängt Text-Prompts und gibt Bilder zurück, die der Beschreibung entsprechen. Das Feld `model` des Nodes wählt das GPT-Image-Modell aus, beginnend bei `gpt-image-2`.

## Wofür GPT-Image-1 geeignet ist

  * Text-zu-Bild-Generierung
  * Bildbearbeitung (Inpainting über Masken)
  * Bild-zu-Bild-Generierung aus einem Referenzbild
  * Eingabe mehrerer Bilder, wobei mehrere Referenzbilder in einer einzigen Generierung gebündelt werden



## Beispielausgaben

Text-zu-Bild-Generierung aus einem einzelnen Text-Prompt: ![ComfyUI openai-gpt-image-1 Workflow](https://raw.githubusercontent.com/Comfy-Org/example_workflows/main/api_nodes/GPT-Image-1/text2image.png) Bild-zu-Bild-Generierung aus einem Referenzbild: ![ComfyUI openai-gpt-image-1 Workflow](https://raw.githubusercontent.com/Comfy-Org/example_workflows/main/api_nodes/GPT-Image-1/image2image.png) Mehrere Bildeingaben, also das Zusammenführen mehrerer Referenzbilder zu einer Generierung: ![Beispiel für mehrere Bildeingaben](https://raw.githubusercontent.com/Comfy-Org/example_workflows/main/api_nodes/GPT-Image-1/multiple_image_input.png) Inpainting: Ersetzen eines maskierten Bereichs in einem Eingabebild: ![ComfyUI openai-gpt-image-1 Workflow](https://raw.githubusercontent.com/Comfy-Org/example_workflows/main/api_nodes/GPT-Image-1/inpaint.png)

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

## Parameterbeschreibung

### Erforderliche Parameter

Parameter| Typ| Beschreibung  
---|---|---  
`prompt`| Text| Text-Prompt, der den Bildinhalt beschreibt, den Sie generieren möchten  
  
### Widget-Parameter

Parameter| Typ| Optionen| Standard| Beschreibung  
---|---|---|---|---  
`seed`| Integer| 0-2147483647| 0| Zufälliger Seed zur Steuerung der Generierungsergebnisse  
`quality`| Option| low, medium, high| low| Einstellung der Bildqualität, beeinflusst Kosten und Generierungszeit  
`background`| Option| opaque, transparent| opaque| Ob das zurückgegebene Bild einen Hintergrund hat  
`size`| Option| auto, 1024x1024, 1024x1536, 1536x1024| auto| Größe des generierten Bildes  
`n`| Integer| 1-8| 1| Anzahl der zu generierenden Bilder  
  
### Optionale Parameter

Parameter| Typ| Optionen| Standard| Beschreibung  
---|---|---|---|---  
`image`| Image| Any image input| None| Optionale Referenz für die Bildbearbeitung  
`mask`| Mask| Mask input| None| Optionale Maskierung für Inpainting (weiße Bereiche werden ersetzt)  
  
## Nutzungsbeispiele

### Beispiel für Text zu Bild

Das folgende Bild enthält einen einfachen Text-zu-Bild-Workflow. Bitte laden Sie das Bild herunter und ziehen Sie es in ComfyUI, um den entsprechenden Workflow zu laden. ![ComfyUI openai-gpt-image-1 Workflow](https://raw.githubusercontent.com/Comfy-Org/example_workflows/main/api_nodes/GPT-Image-1/text2image.png) Der entsprechende Workflow ist sehr einfach: ![ComfyUI openai-gpt-image-1 Workflow-Beispiel](https://mintcdn.com/dripart/OVkvfOwYrH10fL3Y/images/tutorial/api_nodes/openai/gpt-image-1/text2image.jpg?fit=max&auto=format&n=OVkvfOwYrH10fL3Y&q=85&s=e7308997e027153d914a61418a9c0058) Sie müssen lediglich den `OpenAI GPT-Image-1`-Node laden, im `prompt`-Node die Beschreibung des Bildes eingeben, das Sie generieren möchten, einen `Save Image`-Node verbinden und dann den Workflow ausführen.

### Beispiel für Bild zu Bild

Das folgende Bild enthält einen einfachen Bild-zu-Bild-Workflow. Bitte laden Sie das Bild herunter und ziehen Sie es in ComfyUI, um den entsprechenden Workflow zu laden. ![ComfyUI openai-gpt-image-1 Workflow](https://raw.githubusercontent.com/Comfy-Org/example_workflows/main/api_nodes/GPT-Image-1/image2image.png) Wir verwenden das folgende Bild als Eingabe: ![ComfyUI openai-gpt-image-1 Workflow-Eingabe](https://raw.githubusercontent.com/Comfy-Org/example_workflows/main/api_nodes/GPT-Image-1/input.webp) In diesem Workflow verwenden wir den `OpenAI GPT-Image-1`-Node zum Generieren von Bildern und den `Load Image`-Node zum Laden des Eingabebildes. Anschließend verbinden wir es mit der `image`-Eingabe des `OpenAI GPT-Image-1`-Nodes. ![ComfyUI openai-gpt-image-1 Workflow-Beispiel](https://mintcdn.com/dripart/OVkvfOwYrH10fL3Y/images/tutorial/api_nodes/openai/gpt-image-1/image2image.jpg?fit=max&auto=format&n=OVkvfOwYrH10fL3Y&q=85&s=05cab30de9ab5bc2e0865c0a367f82fc)

### Beispiel für mehrere Bildeingaben

Bitte laden Sie das folgende Bild herunter und ziehen Sie es in ComfyUI, um den entsprechenden Workflow zu laden. ![Beispiel für mehrere Bildeingaben](https://raw.githubusercontent.com/Comfy-Org/example_workflows/main/api_nodes/GPT-Image-1/multiple_image_input.png) Verwenden Sie das folgende Hut-Bild als zusätzliches Eingabebild. ![Hut](https://raw.githubusercontent.com/Comfy-Org/example_workflows/main/api_nodes/GPT-Image-1/hat.webp) Der entsprechende Workflow ist im folgenden Bild dargestellt: ![Beispiel für mehrere Bildeingaben](https://mintcdn.com/dripart/OVkvfOwYrH10fL3Y/images/tutorial/api_nodes/openai/gpt-image-1/multi_images_input.png?fit=max&auto=format&n=OVkvfOwYrH10fL3Y&q=85&s=125236ed762b17ae1e711fa702663f74) Der `Batch Images`-Node wird verwendet, um mehrere Bilder in den `OpenAI GPT-Image-1`-Node zu laden.

### Inpainting-Workflow

GPT-Image-1 unterstützt außerdem Funktionen zur Bildbearbeitung, mit denen Sie Bereiche angeben können, die mithilfe einer Maskierung ersetzt werden sollen. Im Folgenden finden Sie ein einfaches Beispiel für einen Inpainting-Workflow: Laden Sie das folgende Bild herunter und ziehen Sie es in ComfyUI, um den entsprechenden Workflow zu laden. Wir verwenden weiterhin das Eingabebild aus dem Abschnitt zum Bild-zu-Bild-Workflow. ![ComfyUI openai-gpt-image-1 Workflow](https://raw.githubusercontent.com/Comfy-Org/example_workflows/main/api_nodes/GPT-Image-1/inpaint.png) Der entsprechende Workflow ist im Bild dargestellt ![ComfyUI openai-gpt-image-1 Workflow-Beispiel](https://mintcdn.com/dripart/OVkvfOwYrH10fL3Y/images/tutorial/api_nodes/openai/gpt-image-1/inpaint.jpg?fit=max&auto=format&n=OVkvfOwYrH10fL3Y&q=85&s=12d74944bf8905025606740b820918a8) Im Vergleich zum Bild-zu-Bild-Workflow verwenden wir den MaskEditor im `Load Image`-Node über das Rechtsklickmenü, um eine Maskierung zu zeichnen. Anschließend verbinden wir sie mit der `mask`-Eingabe des `OpenAI GPT-Image-1`-Nodes, um den Workflow abzuschließen. **Hinweise**

  * Die Maskierung und das Bild müssen dieselbe Größe haben
  * Wenn Sie große Bilder eingeben, ändert der Node die Größe des Bildes automatisch auf eine geeignete Größe



## Häufig gestellte Fragen

Warum kann ich die Partner-Nodes nicht finden?

Bitte aktualisieren Sie Ihr ComfyUI auf die neueste Version (den neuesten Commit oder die neueste [Desktop-Version](https://www.comfy.org/download)). Wir werden künftig möglicherweise weitere API-Unterstützung hinzufügen, und die entsprechenden Nodes werden aktualisiert. Halten Sie Ihr ComfyUI daher bitte auf dem neuesten Stand.

Bitte beachten Sie, dass Sie zwischen der Nightly-Version und der Release-Version unterscheiden müssen. In manchen Fällen ist die neueste `release`-Version im Vergleich zur `nightly`-Version möglicherweise nicht rechtzeitig aktualisiert. Da wir noch schnell iterieren, stellen Sie bitte sicher, dass Sie die neueste Version verwenden, wenn Sie den entsprechenden Node nicht finden.

Warum kann ich die Partner-Nodes nicht verwenden bzw. mich nicht anmelden?

Der API-Zugriff setzt voraus, dass Ihre aktuelle Anfrage auf einer sicheren Netzwerkumgebung basiert. Die aktuellen Anforderungen für den API-Zugriff sind wie folgt:

  * Das lokale Netzwerk erlaubt nur Zugriff von `127.0.0.1` oder `localhost`. Das kann bedeuten, dass Sie die Partner-Nodes nicht in einem ComfyUI-Dienst verwenden können, der mit dem Parameter `--listen` in einer LAN-Umgebung gestartet wurde.
  * Sie können normal auf unseren API-Dienst zugreifen (in manchen Regionen ist möglicherweise ein Proxy-Dienst erforderlich).
  * Ihr Konto verfügt nicht über genügend [Credits](https://docs.comfy.org/de/interface/credits).



Warum kann ich den Partner-Node auch nach der Anmeldung nicht verwenden, oder warum werde ich bei der Verwendung immer wieder zur Anmeldung aufgefordert?

  * Derzeit wird nur Zugriff über `127.0.0.1` oder `localhost` unterstützt.
  * Stellen Sie sicher, dass Ihr Konto über genügend Credits verfügt.



Können Partner-Nodes kostenlos verwendet werden?

Partner-Nodes benötigen Credits für API-Aufrufe an Closed-Source-Modelle, daher unterstützen sie keine kostenlose Nutzung.

Wie kaufe ich Credits?

Bitte beachten Sie die folgende Dokumentation:

  1. [Comfy-Konto](https://docs.comfy.org/de/interface/user): Suchen Sie im Einstellungsmenü den Abschnitt `User`, um sich anzumelden.
  2. [Credits](https://docs.comfy.org/de/interface/credits): Nach der Anmeldung zeigt die Einstellungsoberfläche das Credits-Menü an. Sie können Credits unter `Settings` → `Credits` kaufen. Wir verwenden ein Prepaid-System, daher gibt es keine unerwarteten Belastungen.
  3. Schließen Sie die Zahlung über Stripe ab.
  4. Prüfen Sie, ob die Credits aktualisiert wurden. Falls nicht, versuchen Sie, die Seite neu zu starten oder zu aktualisieren.



Sind ungenutzte Credits erstattungsfähig?

Derzeit bieten wir keine Rückerstattung für Credits an. Wenn Sie der Meinung sind, dass aufgrund technischer Probleme ein Fehler zu einem ungenutzten Guthaben geführt hat, [kontaktieren Sie bitte den Support](mailto:support@comfy.org).

Können Credits negativ werden?

Credits sind nicht dafür gedacht, als negativer Saldo oder als Kreditlinie verwendet zu werden. Aufgrund von Race Conditions, bei denen Partner-Nodes die Kosten nicht immer vor der Ausführung melden, kann eine einzelne Ausführung jedoch mehr Credits verbrauchen als Ihr verbleibendes Guthaben und nach dem Abschluss vorübergehend zu einem negativen Saldo führen. Wenn Ihr Saldo negativ ist, können Sie keine Partner-Nodes ausführen, bis Sie Ihr Guthaben aufladen und wieder einen positiven Saldo herstellen. Bitte stellen Sie sicher, dass Sie vor API-Aufrufen über genügend Credits verfügen.

Wo kann ich Nutzung und Ausgaben einsehen?

Bitte besuchen Sie nach der Anmeldung das Menü [Credits](https://docs.comfy.org/de/interface/credits), um die entsprechenden Credits zu prüfen.

Kann ich meinen eigenen API-Schlüssel verwenden?

Derzeit befinden sich die Partner-Nodes noch in der Testphase und unterstützen diese Funktion noch nicht, wir haben eine Ergänzung aber in Betracht gezogen.

Verfallen Credits?

Ja, der Verfall hängt von der Art der Credits ab:

  * **Monatliche Credits** : Verfallen am Ende Ihres Abrechnungszeitraums
  * **Aufgeladene Credits** : Verfallen 1 Jahr ab dem Kaufdatum



Können Credits übertragen oder geteilt werden?

Nein, Ihre Credits können nicht auf andere Benutzer übertragen werden und sind auf das aktuell angemeldete Konto beschränkt. Die Anzahl der Geräte, die sich anmelden können, beschränken wir jedoch nicht.

Kann ich dasselbe Konto auf verschiedenen Geräten verwenden?

Wir beschränken die Anzahl der Geräte, die sich anmelden können, nicht; Sie können Ihr Konto überall verwenden.

Wie kann ich die Löschung meines Kontos oder meiner Informationen beantragen?

Senden Sie eine Anfrage per E-Mail an [support@comfy.org](mailto:support@comfy.org) und wir werden Ihre Informationen löschen.

Gibt es eine Inhaltsmoderation für Partner-Nodes?

Partner-Nodes senden Ihre Eingänge (Prompts, Bilder und andere Inhalte) zur Verarbeitung an Drittanbieter. Diese Anbieter setzen ihre eigenen Richtlinien zur Inhaltsmoderation durch. Bitte senden Sie keine NSFW- oder andere unzulässige Inhalte an API-Nodes ab.

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/tutorials/partner-nodes/openai/gpt-image-1.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/tutorials/partner-nodes/openai/gpt-image-1)

[Gpt Image 2](https://docs.comfy.org/de/tutorials/partner-nodes/openai/gpt-image-2)[Quiver AI](https://docs.comfy.org/de/tutorials/partner-nodes/quiver/overview)
