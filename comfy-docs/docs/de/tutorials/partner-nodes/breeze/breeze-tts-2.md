---
url: https://docs.comfy.org/de/tutorials/partner-nodes/breeze/breeze-tts-2/
title: Breeze TTS 2 in ComfyUI: Text-to-Speech und Sprachwerkzeuge - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:43.693708+00:00
---

# Breeze TTS 2 in ComfyUI: Text-to-Speech und Sprachwerkzeuge - ComfyUI

> Source: https://docs.comfy.org/de/tutorials/partner-nodes/breeze/breeze-tts-2/

## Auf dieser Seite

Nach oben

  * Text zu Sprache
  * Sprechweise steuern
  * Stimmen erstellen
  * Node-Steuerungen
  * Loslegen



Breeze

# Breeze TTS 2 in ComfyUI: Text-to-Speech und Sprachwerkzeuge

Seite kopierenSeite kopieren

Mit Breeze TTS 2 in ComfyUI Skripte in Sprache umwandeln: Englisch und Chinesisch nativ, 51 Sprachen, Voice Cloning, Voice Design, Remix und Lokalisierung.

Seite kopierenSeite kopieren

**Breeze TTS 2** ist das Open-Weight-Stimmmodell von Breeze Blue für Text to Speech, mit muttersprachlichem Englisch und Chinesisch sowie einer mehrsprachigen Variante, die 51 Sprachen abdeckt. In ComfyUI läuft es über Partner-Nodes. **Breeze Text to Speech** rendert ein Skript mit einer gewählten Stimme. **Breeze Voice Selector** wählt eine vorgestellte Stimme oder eine beliebige Voice-ID, die Sie besitzen. Vier weitere Nodes erstellen und passen Stimmen an: **Breeze Voice Clone** kopiert eine Stimme aus einer Aufzeichnung, **Breeze Voice Design** erfindet eine Stimme aus einer Beschreibung, **Breeze Voice Remix** verändert eine vorhandene Stimme, und **Breeze Voice Localize** überträgt eine Stimme in eine andere Sprache. Alle sind Cloud-API-Nodes: Sie benötigen ein Comfy-Konto mit Credits, und es wird kein lokales Modell heruntergeladen. Die Preise finden Sie auf der [Preisseite für Partner-Nodes](https://docs.comfy.org/de/tutorials/partner-nodes/pricing).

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

## Text zu Sprache

Schreiben Sie die Zeile, und der Node gibt Audio zurück, in dem sie mit der ausgewählten Stimme gesprochen wird. Audio-Tags wie `(sighs)` oder `(laughs)` werden ausgeführt und nicht vorgelesen, sodass eine Pause oder ein Lachen aus dem Modell kommt und nicht von der Seite. Die Vorlage spricht mit einer geklonten Stimme. `breeze_tts2_tts_clone_audio.wav` läuft durch **Breeze Voice Clone** , und die zurückgegebene Voice-ID speist **Breeze Voice Selector** mit `language` auf `custom`, was **Breeze Text to Speech** ansteuert. Um stattdessen eine vorgestellte Stimme zu verwenden, verbinden Sie den anderen **Breeze Voice Selector** in der Vorlage (Sprache `English`, Stimme `Elizabeth`) mit dem `voice`-Eingang von **Breeze Text to Speech** ; er ist im Workflow enthalten, aber nicht verbunden. ![Vorschau des Breeze TTS 2 Workflows für Text zu Sprache](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/breeze_tts2_tts-1.webp)

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

JSON herunterladen oder in der Vorlagenbibliothek nach „Breeze TTS 2: Text to Speech“ suchen

Zwei weitere Gruppen werden im umgangenen Zustand mitgeliefert: **Breeze Voice Remix** ändert eine Stimme, die Sie bereits haben, und **Breeze Voice Design** erstellt eine aus einer Beschreibung. Beide geben eine Voice-ID an ihrem `voice`-Ausgang zurück, der nicht verbunden ist. Verbinden Sie diesen Ausgang mit einem **Preview as Text** -Node, um die ID zu lesen, oder direkt mit dem `voice`-Eingang von **Breeze Text to Speech**. Wählen Sie die Nodes der Gruppe aus, drücken Sie **Ctrl+B** , um die Umgehung aufzuheben, führen Sie den Graphen aus und fügen Sie dann die ID in **Breeze Voice Selector** ein, wobei `language` auf `custom` gesetzt ist. **Eingabematerial**

## breeze_tts2_tts_clone_audio.wav

Laden Sie sie in den `Breeze Voice Clone`-Node; die Vorlage hat ihn bereits mit dem Sprach-Node verbunden

## Sprechweise steuern

`delivery` legt fest, wie die Zeile gelesen wird:

  * `neutral` hält die Stimme nah an ihrem eigenen Ton. `speaker_boost` hält sie näher am Original.
  * `directed` folgt geschriebenen `instructions`, etwa „warm und ohne Eile, beim letzten Wort lächelnd“. Schreiben Sie sie in derselben Sprache wie den Text und legen Sie `strength` fest, um zu steuern, wie wörtlich die Stimme ihnen folgt.

`speed` ändert das Tempo von 0.5 bis 2.0, ohne die Tonhöhe zu ändern.

## Stimmen erstellen

Node| Eingabe| Ergebnis  
---|---|---  
Breeze Voice Clone| Ein Sprecher, mindestens 3 Sekunden. Es werden nur die ersten 60 Sekunden der Datei gelesen, und Breeze behält die besten 30 Sekunden. `remove_background_noise` hilft bei einer rauen Handyaufnahme| Eine neue Stimmen-ID sowie eine Audio-Vorschau  
Breeze Voice Design| `description` mit 3 bis 500 Zeichen (Alter, Geschlecht, Akzent, Ton, Tempo) und eine Zeile `preview_text`. Die Stimme wird aus dieser Zeile erzeugt, schreiben Sie sie daher in der Zielsprache| Eine neue Stimmen-ID sowie eine Audio-Vorschau  
Breeze Voice Remix| Eine bestehende Stimme und entweder eine in Worten beschriebene `change`-Angabe oder eines von 27 Presets aus den Bereichen Alter, Geschlecht, Tonhöhe, Tempo, Energie, Emotion, Rollenspiel und Vortragsweise. `strength` von 1 bis 10 legt fest, wie stark die Veränderung ausfällt| Eine veränderte Kopie der Stimme  
Breeze Voice Localize| Eine bestehende Stimme und eine Zielsprache| Dieselbe Stimme, die eine andere Sprache spricht  
  
Der Stimmenremix behält die Originalsprache bei; verwenden Sie die Sprachlokalisierung, um in eine andere Sprache zu wechseln. Verwenden Sie beim Klonen nur eine Stimme, die Sie reproduzieren dürfen: Eine Einwilligung ist erforderlich.

## Node-Steuerungen

Steuerung| Werte| Gilt für| Wirkung  
---|---|---|---  
`voice`| hervorgehobene Stimmen oder eine benutzerdefinierte ID| Text to Speech| Die Stimme, mit der gesprochen wird, aus der Breeze-Stimmauswahl oder einem anderen Node, der Stimmen erzeugt  
`text`| bis zu 1000 Zeichen| Text to Speech| Die Zeile, die gesprochen wird. Audio-Tags in Klammern werden umgesetzt  
`language`| acht hervorgehobene Sprachen oder `custom`| Stimmauswahl| Gruppiert die hervorgehobenen Stimmen. Sprachen ohne hervorgehobene Stimme benötigen eine Stimm-ID in `custom`, etwa eine, die mit der Breeze-Sprachlokalisierung erstellt wurde  
`language`| 51 Sprachen| Text to Speech, Design| Sprache des Textes. Englisch und Chinesisch können beide Modelle verwenden; jede andere Sprache nutzt das mehrsprachige Modell  
`model`| `Breeze TTS 2`, `Breeze TTS 2 Multilingual`| Text to Speech, Design| Wird nur für Englisch und Chinesisch angezeigt, die auf beiden Modellen laufen  
`delivery`| `neutral`, `directed`| Text to Speech| Schlichtes Vorlesen oder ein Vorlesen, das geschriebenen Anweisungen folgt  
`speed`| 0.5 bis 2.0| Text to Speech| Tempo, wobei die Tonhöhe unverändert bleibt  
`seed`| Ganzzahl| alle Stimmen-Nodes| Steuert, ob der Node erneut ausgeführt wird; die Ergebnisse variieren zwischen den Läufen  
  
Eine Stimme klingt in ihrer eigenen Sprache am besten. Um eine andere Sprache in einer vertrauten Stimme zu sprechen, führen Sie sie zuerst durch die Breeze-Sprachlokalisierung.

## Loslegen

  1. ComfyUI auf die neueste Version aktualisieren
  2. Zur Vorlagenbibliothek wechseln und nach `Breeze TTS 2` suchen



War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/tutorials/partner-nodes/breeze/breeze-tts-2.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/tutorials/partner-nodes/breeze/breeze-tts-2)

[Überblick](https://docs.comfy.org/de/tutorials/partner-nodes/audio/overview)[ElevenLabs](https://docs.comfy.org/de/tutorials/partner-nodes/elevenlabs/overview)
