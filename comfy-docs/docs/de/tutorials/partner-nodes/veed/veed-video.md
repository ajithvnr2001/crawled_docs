---
url: https://docs.comfy.org/de/tutorials/partner-nodes/veed/veed-video/
title: VEED Video Nodes: Talking Photo, Lip Sync & Hintergrundentfernung - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:53.122282+00:00
---

# VEED Video Nodes: Talking Photo, Lip Sync & Hintergrundentfernung - ComfyUI

> Source: https://docs.comfy.org/de/tutorials/partner-nodes/veed/veed-video/

## Auf dieser Seite

Nach oben

  * Verfügbare Workflows
    * Fabric 1.0: Talking Photo
    * Lipsync 2.0
    * Videohintergrund entfernen
  * Node-Steuerung
  * Tipps
  * Loslegen



VEED

# VEED Video Nodes: Talking Photo, Lip Sync & Hintergrundentfernung

Seite kopierenSeite kopieren

Mit VEED Partner-Nodes in ComfyUI ein Foto sprechen lassen, Sprecher auf neues Audio neu synchronisieren und Motive als Alpha-Matte freistellen.

Seite kopierenSeite kopieren

Die **VEED** -Video-Nodes decken die Bearbeitungsschritte ab, für die normalerweise eine zweite Anwendung nötig ist: ein Standbild in ein sprechendes Porträt verwandeln, die Sprache in vorhandenem Filmmaterial ersetzen und ein Motiv vom Hintergrund freistellen. In ComfyUI läuft der Anbieter über drei Partner-Nodes. **VEED Fabric 1.0** animiert ein Foto anhand einer Audiospur. **VEED Lipsync 2.0** synchronisiert eine sprechende Person neu auf neuen Dialog. **VEED Remove Video Background** gibt die Frames und eine Alpha-Maske zurück statt eines flach gerenderten Videos, sodass sich das Motiv in beliebige Szenen einfügen lässt. Alle drei sind Cloud-API-Nodes: Sie benötigen ein Comfy-Konto mit Credits und laden keine Modelldateien lokal herunter. Jeder Node rechnet pro Sekunde oder pro Frame des gesendeten Clips ab. Für die Sprachbereinigung bei Audio und Video siehe [VEED Audio bereinigen](https://docs.comfy.org/de/tutorials/partner-nodes/veed/veed-clean-audio).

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

### Fabric 1.0: Talking Photo

Lassen Sie ein Standbild sprechen. Das Gesicht auf dem Foto wird per Lip-Sync an das von Ihnen verbundene Audio angepasst, und der Clip behält das Seitenverhältnis des Bildes, sodass ein Porträt ein Porträt bleibt. Es funktioniert mit Fotos, Illustrationen und Maskottchen. Damit können Sie einem Kunstwerk oder einer Figur, die nie gefilmt wurde, eine Stimme geben. ![Vorschau des Workflows VEED Fabric 1.0: Talking Photo](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_veed_fabric_1_0-1.webp)

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

JSON herunterladen oder in der Vorlagenbibliothek nach „VEED Fabric 1.0: Talking Photo“ suchen

**Eingabematerialien**

## black_fashion_portrait.png

In den Node `LoadImage` laden. Ein klares, frontales Gesicht

## audio_see_beyond_the_light.mp3

In den Node `LoadAudio` laden. Die Sprache bestimmt die Mundbewegung und die Länge des Clips

Das Audio kann bis zu 300 Sekunden lang sein, und das Video ist genau so lang wie das Audio. Die Auflösung beträgt 480p oder 720p: etwa 864x480 bei 16:9 für 480p und 1312x736 für 720p.

### Lipsync 2.0

Behalten Sie bereits gedrehtes Material und ersetzen Sie, was die sprechende Person sagt. Der Mund wird neu auf das neue Audio synchronisiert, während der Rest des Bildes so bleibt, wie er aufgenommen wurde. So lässt sich eine Textzeile umschreiben oder ein Clip ohne eine weitere Drehaufnahme synchronisieren. ![Vorschau des Workflows VEED Lipsync 2.0](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_veed_lipsync_2_0-1.webp)

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

JSON herunterladen oder in der Vorlagenbibliothek nach „VEED Lipsync 2.0: Lip Sync“ suchen

**Eingabematerialien**

## rainbow_face_portrait_prism_video.mp4

In den Node `LoadVideo` laden. Eine frontal zugewandte sprechende Person

## veed_lipsync_rainbow_night_speech.wav

In den Node `LoadAudio` laden. Die neue Sprache, auf die synchronisiert wird

Die neue Sprache kann bis zu 600 Sekunden lang sein und bestimmt die Länge der Ausgabe. Das Video behält seine Quellauflösung bei 25 fps. Ist das Material kürzer als das Audio, läuft es vorwärts und dann rückwärts, bis das Audio endet. Geben Sie daher einen Clip an, der lang genug ist, wenn die Aufnahme ihre Richtung beibehalten soll.

### Videohintergrund entfernen

Schneiden Sie das Motiv aus einem Clip aus. Statt eines flachen Videos gibt der Node die Frames plus eine Maskierung zurück, die markiert, was Hintergrund war. So lässt sich das Motiv über eine neue Szene legen oder als transparente Sequenz exportieren. ![Vorschau des Workflows VEED Remove Video Background](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_veed_remove_video_background-1.webp)

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

JSON herunterladen oder in der Vorlagenbibliothek nach „VEED Remove Video Background: Matte Export“ suchen

**Eingabematerial**

## swimcap_glass_pop_video.mp4

In den Node `LoadVideo` laden. Clips können bis zu 60 Sekunden lang sein

Die Vorlage wandelt die Maskierung für eine PNG-Sequenz in Alpha um. Fügen Sie `Invert Mask` vor `Image Composite Masked` hinzu, wenn Sie das Motiv als Compositing-Maskierung verwenden möchten, oder `Join Image with Alpha` gefolgt von `Save WEBM` für ein transparentes Video. Setzen Sie den WEBM-Codec auf `vp9`: Das ist die einzige Option, die den Alpha-Kanal schreibt, `av1` verwirft ihn.

## Node-Steuerung

Steuerelement| Werte| Gilt für| Wirkung  
---|---|---|---  
`model`| `fabric-1.0`, `lipsync-2.0`, `standard`, `fast`, `green screen`| jeden Node| Das VEED-Modell für diesen Node  
`image`| Bild| Fabric 1.0| Das Gesicht, das spricht. Das Seitenverhältnis bestimmt die Form der Ausgabe  
`video`| Clip| Lipsync 2.0, Remove Video Background| Quellmaterial. Bei der Hintergrundentfernung bis zu 60 Sekunden  
`audio`| Tonspur| Fabric 1.0, Lipsync 2.0| Die Sprache, auf die synchronisiert wird. Legt die Länge der Ausgabe fest  
`resolution`| `480p`, `720p`| Fabric 1.0| Größenklasse der Ausgabe, standardmäßig 720p  
`seed`| Ganzzahl| Lipsync 2.0| Nur zur Steuerung erneuter Ausführungen. Die Ergebnisse bleiben nicht deterministisch  
`refine_foreground_edges`| standardmäßig aktiviert| Remove Video Background, standard und fast| Sauberere Kanten bei Haaren und Fell. Wenn Sie die Option ausschalten, sinkt der Preis  
`subject_is_person`| standardmäßig aktiviert| Remove Video Background, standard und fast| Schalten Sie die Option aus, wenn das Motiv ein Objekt oder ein Tier ist  
`spill_suppression_strength`| 0.0 bis 1.0, Standard 0.8| Remove Video Background, green screen| Wie stark grüner Farbstich entfernt wird. Erhöhen Sie den Wert, wenn grüne Stellen bleiben, und verringern Sie ihn, wenn sich die Farben verschieben  
  
Die Ausgabeauflösung bei der Hintergrundentfernung lässt sich nicht steuern: standard und green screen liefern bis zu 3840x2160, fast liefert bis zu 1920x1080, und größere Eingaben werden herunterskaliert.

## Tipps

  * **Senden Sie sauberes, frontales Material.** Fabric möchte ein sichtbares Gesicht, und Lipsync möchte einen Sprecher, der in die Kamera blickt. Bei Profilaufnahmen und vollen Bildern verlieren beide Nodes Details.
  * **Lassen Sie das Audio die Länge bestimmen.** Beide Talking-Nodes erzeugen genau einen so langen Clip wie die Sprachaufnahme, die Sie verbinden. Schneiden Sie deshalb das Audio vor dem Lauf zu, statt das Video danach zu trimmen.
  * **Geben Sie generierte Sprache direkt hinein.** Verbinden Sie einen Text-to-Speech-Node mit `audio`, und das Porträt oder der synchronisierte Clip folgt ohne Export-Schritt.
  * **Zahlen Sie nur dann für die Kantenverfeinerung, wenn Sie sie brauchen.** Wenn Sie `refine_foreground_edges` bei der Hintergrundentfernung ausschalten, sinkt der Preis pro Frame, was sich bei hartkantigen Motiven lohnt.
  * **Verwenden Sie den Green-Screen-Modus nur bei echten Green-Screen-Aufnahmen.** Der Green-Screen-Modus keyt einen Hintergrund und bietet weder Kantenverfeinerung noch Personenerkennung. Für einen natürlichen Hintergrund wählen Sie daher standard oder fast.



## Loslegen

  1. ComfyUI auf die neueste Version aktualisieren
  2. Zur Vorlagen-Bibliothek wechseln und nach `VEED` suchen



War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/tutorials/partner-nodes/veed/veed-video.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/tutorials/partner-nodes/veed/veed-video)

[Synchronisation](https://docs.comfy.org/de/tutorials/partner-nodes/veed/veed-dubbing)[Veo](https://docs.comfy.org/de/tutorials/partner-nodes/veo/overview)
