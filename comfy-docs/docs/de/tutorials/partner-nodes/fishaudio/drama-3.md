---
url: https://docs.comfy.org/de/tutorials/partner-nodes/fishaudio/drama-3/
title: Fish Audio Drama 3: Regieanweisungen, Wort-Tags und Vorlagen - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:45.586672+00:00
---

# Fish Audio Drama 3: Regieanweisungen, Wort-Tags und Vorlagen - ComfyUI

> Source: https://docs.comfy.org/de/tutorials/partner-nodes/fishaudio/drama-3/

## Auf dieser Seite

Nach oben

  * Drama 3 in ComfyUI verwenden
    * Das Modell auswählen
    * Stimmen verbinden
  * Eine Performance inszenieren
    * Die Sprechweise beschreiben
    * Töne und Pausen einfügen
    * In jeder Sprache Regie führen
    * Nur bestimmte Wörter ändern
    * Sprache mitten in der Zeile wechseln
    * Kombinieren
  * Verfügbare Workflows
    * Fish Audio Drama 3: Gelenkte Sprachperformance
    * Fish Audio Drama 3: Dialog mit zwei Sprechenden
  * Konto und Preisgestaltung
  * Loslegen



Fish Audio

# Fish Audio Drama 3: Regieanweisungen, Wort-Tags und Vorlagen

Seite kopierenSeite kopieren

Nutzen Sie Fish Audio Drama 3 in ComfyUI: Steuern Sie die Performance mit Regieanweisungen und gepaarten Wort-Tags und nutzen Sie fertige Drama-3-Vorlagen.

Seite kopierenSeite kopieren

Drama 3 ist Fish Audios neuestes Text-zu-Sprache-Modell und wurde für Voice Direction entwickelt. Eine ganze Szene wird als ein einziges Skript geschrieben, die Vortragsweise wird in natürlicher Sprache im Text beschrieben, und gepaarte Wort-Tags verändern nur die Wörter, die sie umschließen. In ComfyUI läuft es im Node Fish Audio Text zu Sprache, wobei `model` auf `drama-3` gesetzt ist. Zu den anderen Fish Audio-Modellen siehe [Fish Audio: Text zu Sprache, Voice Cloning und Sprache zu Text](https://docs.comfy.org/de/tutorials/partner-nodes/fishaudio/fish-audio).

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

## Drama 3 in ComfyUI verwenden

Die Fish Audio Partner-Nodes finden Sie im Node-Menü unter `partner/audio/Fish Audio`, und Drama 3 verwendet dieselben wie die anderen Modelle: Text to Speech, Speech to Text, Voice Selector und Instant Voice Clone.

### Das Modell auswählen

Setzen Sie `model` auf dem Text to Speech-Node auf `drama-3`.

### Stimmen verbinden

Der `voice`-Ausgang des Voice Selector oder des Instant Voice Clone wird mit dem Text to Speech-Node verbunden. `drama-3` stellt die erweiterbare Eingabe `voices` mit bis zu 5 Slots bereit. Bei einer verbundenen Stimme übergibt der Node sie intern als `reference_id`. Bei zwei oder mehr muss der Text die Sprecher mit `@Voice1`, `@Voice2` und so weiter kennzeichnen, und jede verbundene Stimme muss mindestens einmal im Text vorkommen, sonst meldet der Node einen Fehler.

## Eine Performance inszenieren

`drama-3` bezieht seine Regieanweisungen aus dem Skript selbst. Eine Regieanweisung in normaler Sprache in eckigen Klammern ändert die Sprechweise ab dieser Stelle, und ein gepaarter Wort-Tag ändert nur die Wörter, die er umschließt:
    
    
    [calm and inviting] Welcome back to the studio.
    [leans in, conspiratorial] There is one trick nobody tells you about.
    [light, playful] Ready? <whisper>It is all in the timing.</whisper> [bright, back to full voice] And that is the whole secret.
    

### Die Sprechweise beschreiben

Setzen Sie eine Regieanweisung in eckigen Klammern vor die Wörter, für die sie gilt, und schreiben Sie sie so, wie Sie einem Sprecher Anweisungen geben würden: Emotion, Absicht, Tempo oder die Person, an die sich die Figur wendet.
    
    
    [barely holding it together, forcing a smile] I'm fine. Really. Go on without me.
    [professional broadcast tone] And now, the headlines.
    

Eine Regieanweisung gilt bis zur nächsten. `[calm]` am Anfang einer Zeile gilt für die gesamte Zeile, sofern sie nicht durch eine andere Regieanweisung ersetzt wird, und mehrere Regieanweisungen in einer Zeile ändern die Sprechweise innerhalb dieser Zeile.

### Töne und Pausen einfügen

Schreiben Sie einen Ton oder eine Pause in eckigen Klammern genau an die Stelle, an der er bzw. sie auftreten soll, etwa ein Seufzen, ein Lachen oder einen Atemzug:
    
    
    I'm fine. [shaky breath] Really. [small laugh] Go on without me.
    

### In jeder Sprache Regie führen

Regieanweisungen müssen nicht zur Sprache des Skripts passen. Ein englisches Skript kann mit chinesischen Regieanweisungen versehen werden, und umgekehrt:
    
    
    [像是在强忍着眼泪，却努力笑着] I'm fine. Really. Go on without me.
    

### Nur bestimmte Wörter ändern

Umschließen Sie Wörter mit einem gepaarten Tag, um nur die Sprechweise dieser Wörter zu ändern. Unterstützt werden die Tags `<whisper>`, `<emphasis>`, `<soft>`, `<fast>`, `<slow>`, `<stress>` und `<forceful>`:
    
    
    It is going to <emphasis>blow</emphasis>.
    I'm fine. Really. <whisper>Go on without me.</whisper>
    

### Sprache mitten in der Zeile wechseln

Fish Audio listet Sprach-Tags als experimentell.

Umschließen Sie einen Ausdruck mit einem Sprach-Tag, um die Sprache nur für diese Wörter zu wechseln. Das hilft in einer Zeile, die zwei Sprachen mischt, oder wenn ein Ausdruck in einer anderen Sprache gelesen werden soll:
    
    
    She looked at the menu and said <french>Je voudrais une table pour deux, s'il vous plaît.</french> The waiter smiled.
    

### Kombinieren

Regieanweisungen, Wort-Tags und die [Phonem-Tags](https://docs.comfy.org/de/tutorials/partner-nodes/fishaudio/prompt-guide#phonemsteuerung) funktionieren alle im selben Skript, auch in einem Redebeitrag mit mehreren Sprechern:
    
    
    @Voice1 [calm and inviting] Welcome back to the studio.
    @Voice2 [leans in, conspiratorial] There is one trick nobody tells you about.
    @Voice1 [light, playful] Ready? <whisper>It is all in the timing.</whisper> [bright, back to full voice] And that is the whole secret.
    

Die Emotions-, Ton- und Effekt-Tags im [Prompt-Leitfaden](https://docs.comfy.org/de/tutorials/partner-nodes/fishaudio/prompt-guide) gehören zu den anderen Modellen. Verwenden Sie bei `drama-3` stattdessen die Regieanweisungen und Wort-Tags auf dieser Seite.

## Verfügbare Workflows

Zwei fertige Vorlagen decken Drama 3 ab: eine einzelne gerichtete Performance und einen Dialog mit zwei Sprechenden. Öffnen Sie sie in der Vorlagenbibliothek in ComfyUI oder führen Sie sie direkt auf Comfy Cloud aus. Beide erfordern ComfyUI 0.40.0 oder neuer.

### Fish Audio Drama 3: Gelenkte Sprachperformance

Spielen Sie ein Skript mit einer einzigen Stimme durch. Regieanweisungen im Feld `text` verändern den Vortrag Zeile für Zeile, und `<whisper>...</whisper>` ändert einzelne Wörter, ohne den Rest der Zeile zu verändern. Die Vorlage startet mit der voreingestellten Stimme Delia, und im Voice Selector können Sie sie austauschen. ![Workflow-Vorschau von Fish Audio Drama 3: Directed Performance](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_fishaudio_drama3_directed-1.webp)

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

Laden Sie die JSON herunter oder suchen Sie in der Vorlagenbibliothek nach „Fish Audio Drama 3: Directed Performance“

**Eingabematerialien** Laden Sie diese Datei in den passenden `LoadAudio` Node hoch:

## fish_audio_example.mp3

`LoadAudio` Node 11 · `fish_audio_example.mp3`

### Fish Audio Drama 3: Dialog mit zwei Sprechenden

Generieren Sie eine ganze Szene in einem Durchlauf, mit einem Voice Selector pro Sprecher und den Dialog-Tags im Skript. Die Vorlage enthält die voreingestellten Stimmen Delia und Sheila:
    
    
    [deep, cinematic narrator] @Voice1 Every night, the city tells a story.
    [soft, close, like a secret] @Voice2 But only one voice ever finishes it.
    [drops to a whisper, then brightens] @Voice1 Fish Audio Drama 3, <whisper>now in ComfyUI</whisper>.
    

![Workflow-Vorschau von Fish Audio Drama 3: Two-Speaker Dialogue](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_fishaudio_drama3_dialogue-1.webp)

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

Laden Sie die JSON herunter oder suchen Sie in der Vorlagenbibliothek nach „Fish Audio Drama 3: Two-Speaker Dialogue“

**Eingabematerialien** Laden Sie diese Datei in den passenden `LoadAudio` Node hoch:

## fish_audio_example.mp3

`LoadAudio` Node 11 · `fish_audio_example.mp3`

## Konto und Preisgestaltung

Die Nodes erfordern die Anmeldung bei einem ComfyUI-Konto und werden pro Nutzung abgerechnet. Drama 3 kostet während des Einführungsangebots etwa $14.30 pro 1M Bytes Text, danach ab dem 13. November 2026 $35.75. Unter [Preise für Partner-Nodes](https://docs.comfy.org/de/tutorials/partner-nodes/pricing) finden Sie die Credit-Sätze und den Angebotszeitraum.

## Loslegen

  1. Aktualisieren Sie ComfyUI auf Version 0.40.0 oder neuer.
  2. Öffnen Sie eine der oben stehenden Drama-3-Vorlagen oder fügen Sie die Fish Audio Nodes aus `partner/audio/Fish Audio` hinzu.
  3. Wählen Sie `drama-3` im Text to Speech Node aus und verbinden Sie eine Stimme über den Voice Selector oder den Instant Voice Clone.
  4. Schreiben Sie das Skript mit Regieanweisungen und Wort-Tags und führen Sie es dann aus.



War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/tutorials/partner-nodes/fishaudio/drama-3.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/tutorials/partner-nodes/fishaudio/drama-3)

[Übersicht](https://docs.comfy.org/de/tutorials/partner-nodes/fishaudio/fish-audio)[Prompt-Leitfaden](https://docs.comfy.org/de/tutorials/partner-nodes/fishaudio/prompt-guide)
