---
url: https://docs.comfy.org/de/tutorials/partner-nodes/wan/happywan/
title: HappyWan: 45-Sekunden multimodale KI-Videogenerierung mit nativem Audio - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-07T20:38:34.059999+00:00
---

# HappyWan: 45-Sekunden multimodale KI-Videogenerierung mit nativem Audio - ComfyUI

> Source: https://docs.comfy.org/de/tutorials/partner-nodes/wan/happywan/

## Auf dieser Seite

Nach oben

  * Was HappyWan besonders gut kann
  * HappyWan Text-zu-Video-Workflow
    * Tipps zum Prompting
  * HappyWan Image-to-Video-Workflow
    * Tipps zum Prompting
  * HappyWan Referenz-zu-Video-Workflow
    * Tipps zum Prompting
  * HappyWan-Workflow zum Bearbeiten von Videos
    * Tipps zum Prompting
  * HappyWan-Workflow zur Videoerweiterung
    * Tipps zum Prompting
  * Loslegen
  * Häufig gestellte Fragen



Wan

# HappyWan: 45-Sekunden multimodale KI-Videogenerierung mit nativem Audio

Seite kopierenSeite kopieren

Erzeugen Sie mit HappyWan Partner-Nodes in ComfyUI Videos aus Text, Bild oder Referenz, bearbeiten und verlängern Sie Videos, mit nativem Audio und Clips bis 45 Sekunden.

Seite kopierenSeite kopieren

HappyWan ist Alibabas Videomodell, die Veröffentlichung, die auf Wan 3.0 folgt. In ComfyUI kommt es als Partner-Nodes, und ein einziges Modell übernimmt die Arbeit von fünf: Text zu Video, Bild zu Video, Referenz zu Video, Videobearbeitung und Videoerweiterung. Audio wird im selben Durchlauf wie das Bild generiert, sodass ein Clip mit Dialog, Effekten und Musik zurückkommt, die bereits an der Timeline ausgerichtet sind. Zwei Zahlen entscheiden über das meiste, was Sie damit tun können. Länge: Eine einzelne Anfrage liefert bis zu 45 Sekunden, genug Raum für eine Szene mit ein oder zwei Schnitten statt für eine einzige durchgehende Einstellung. Eingänge: Bis zu 70 Referenzmaterialien lassen sich auf einmal anhängen, sodass ein Charakterbogen, ein Schauplatz, ein Storyboard und eine Stimmvorlage dasselbe Rendering steuern können.

## Was HappyWan besonders gut kann

  * **45 Sekunden pro Rendering** : Ein durchgehender Clip, sodass lange Takes kein Zusammenfügen und keinen zusätzlichen Abstimmungsdurchlauf mehr benötigen
  * **Der Ton kommt mit dem Bild** : Dialog, Effekte und Musik entstehen gemeinsam, und eine Audio-Referenz kann die Sprechweise vorgeben. Schalten Sie `audio` aus, um einen stummen Clip zu erhalten
  * **70 Referenz-Slots** : 50 Bilder, 10 Videos und 10 Audioclips in einer Anfrage, im Prompt adressiert als `@Image1`, `@Video1`, `@Audio1`
  * **Mehrere Einstellungen in einem Durchlauf** : Beschreiben Sie den Clip als zeitlich getaktete Segmente, und die Schnitte liegen innerhalb derselben Generierung, nicht zwischen getrennten Läufen
  * **Das Design bleibt über Schnitte hinweg erhalten** : Eine Figur, ein Kostüm oder ein Produkt, das als Referenz angehängt wird, behält sein Aussehen von Einstellung zu Einstellung
  * **Der Look wird von den Referenzen bestimmt** : Realfilm, Animation oder eine stilisierte Aufbereitung, je nachdem, was das angehängte Material und der Prompt verlangen
  * **Erstes Bild, letztes Bild oder beides** : Image to Video erzeugt die Bewegung zwischen den Bildern, die Sie vorgeben
  * **480P bis 1080P** : Sieben Seitenverhältnisse oder `adaptive`, um der Referenz oder dem ersten Bild zu folgen
  * **Einen vorhandenen Clip bearbeiten oder fortsetzen** : Schreiben Sie einen abgeschlossenen Clip per Text neu, oder generieren Sie den Teil davor oder danach
  * **Standard und Prime** : `happywan` für finale Renderings, `happywan-prime`, wenn Sie noch iterieren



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

## HappyWan Text-zu-Video-Workflow

Beschreiben Sie die Einstellung in Worten und generieren Sie daraus einen Clip mit Ton, ganz ohne weitere Eingaben. Es sind keine Eingabemedien nötig: allein der Prompt bestimmt Bild und Audio.

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

JSON herunterladen oder in der Vorlagenbibliothek nach „HappyWan“ suchen

#### Tipps zum Prompting

  1. **Reihenfolge im Prompt** : Szene, dann Aktion, dann Kamera, dann Licht, dann Ton. Eine einheitliche Reihenfolge hält lange Prompts für das Modell lesbar
  2. **Lange Clips zeitlich unterteilen** : Ab einigen Sekunden schreiben Sie den Prompt als zeitlich getaktete Abschnitte, zum Beispiel `[0-3s]`, `[3-8s]`, `[8-12s]`, und geben Sie jedem Abschnitt seine eigene Einstellung, Aktion und Kamerabewegung. So entstehen mehrere Einstellungen in einem einzigen Durchlauf
  3. **Audio steuern** : Raumton, Effekte und Musik (oder ausdrücklich keine Musik) werden in den Prompt geschrieben, nicht nachträglich hinzugefügt
  4. **Dauer** : 2 bis 45 Sekunden oder `auto`, damit das Modell eine zum Prompt passende Länge wählt
  5. **Seitenverhältnis** : Ohne Referenzen ist die Ausgabe unter `adaptive` 16:9. Für vertikale oder quadratische Formate wählen Sie ein festes Seitenverhältnis
  6. **Seeds** : Läufe sind nicht deterministisch, daher erzeugen derselbe Prompt und derselbe Seed trotzdem einen leicht abweichenden Clip. Der Seed entscheidet nur darüber, ob der Node erneut ausgeführt wird
  7. **Letztes Bild** : Der Node gibt zusätzlich das letzte Bild als Image aus. Dieses in den nächsten Lauf einzuspeisen ist der günstigste Weg, eine Einstellung durchgehend zu halten



## HappyWan Image-to-Video-Workflow

Animieren Sie ein Standbild oder generieren Sie die Bewegung zwischen einem ersten und einem letzten Frame.

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

JSON herunterladen oder in der Vorlagenbibliothek nach „HappyWan“ suchen

#### Tipps zum Prompting

  1. **Mindestens ein Frame** : Der Node benötigt ein erstes Frame, ein letztes Frame oder beides. Mit beidem generiert das Modell die Bewegung dazwischen
  2. **Adaptives Seitenverhältnis** : Unter `adaptive` behält die Ausgabe die Form des ersten Frames, oder des letzten Frames, wenn dieses das einzige ist. Andere Seitenverhältnisse beschneiden das Frame
  3. **Hier keine Referenzbilder** : Referenzbilder, Videos und Audio gehören zum Reference to Video Node und lassen sich nicht mit einem ersten oder letzten Frame in einer Anfrage kombinieren
  4. **Prompt** : Beschreiben Sie, was sich bewegt, wie sich die Kamera verhält und wie die Szene klingt, anstatt das Standbild erneut zu beschreiben
  5. **Eine Aufnahme fortsetzen** : Verbinden Sie den Ausgang `last_frame` mit dem ersten Frame des nächsten Durchlaufs, damit der nächste Clip dort beginnt, wo dieser endete



## HappyWan Referenz-zu-Video-Workflow

Bauen Sie die Einstellung aus Referenzmaterial auf und geben Sie jeder Referenz eine Aufgabe im Prompt.

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

JSON herunterladen oder in der Vorlagenbibliothek nach „HappyWan“ suchen

#### Tipps zum Prompting

  1. **Jede Referenz benennen** : Verweisen Sie auf die Eingaben als `@Image1`, `@Video1`, `@Audio1`, pro Typ in Eingabereihenfolge nummeriert. Der Beispiel-Prompt ordnet die Szene, den Kreaturenbogen, den Charakterbogen und das Storyboard `@Image1` bis `@Image4` zu
  2. **Größenverhältnisse angeben** : Sagen Sie, wie groß jedes Motiv ist und wie weit es entfernt ist, zum Beispiel „klein im nahen Vordergrund“ gegenüber „klein in dieser Entfernung“. Solche Hinweise zur Inszenierung bleiben auch über harte Schnitte hinweg erhalten
  3. **Was als Referenz dienen kann** : Charakter- und Kreaturenbögen, untexturierte 3D-Modelle, Raster mit mehreren Panels, Umgebungsbilder, Produktaufnahmen und Audio für Stimm- oder Musikregie
  4. **Grenzen** : Bis zu 50 Bilder, 10 Videos und 10 Audioclips. Jedes Bild muss mindestens 240 × 240 Pixel groß sein, mit einem Bild pro Eingabe. Jedes Video ist 2 bis 45 Sekunden lang, höchstens 4096 Pixel auf der langen Kante und 100 MB, bei 24 bis 60 fps, wobei alle Referenzvideos zusammen 45 Sekunden oder weniger ergeben. Jeder Audioclip ist 2 bis 45 Sekunden lang, insgesamt 45 Sekunden oder weniger
  5. **Seitenverhältnis** : Unter `adaptive` folgt die Form der Ausgabe den Referenzmedien und fällt ohne Referenzen auf 16:9 zurück
  6. **Prompt oder Referenz** : Geben Sie einen Prompt oder mindestens eine Referenz an, sonst gibt der Node einen Fehler zurück. Prompts können bis zu 25000 Zeichen lang sein



## HappyWan-Workflow zum Bearbeiten von Videos

Rendern Sie einen vorhandenen Clip mit einer Textanweisung neu. Performance, Bewegung, Bildausschnitt und Timing der Quelle bleiben erhalten, und nur das ändert sich, was der Prompt beschreibt.

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

JSON herunterladen oder in der Vorlagenbibliothek nach „HappyWan“ suchen

#### Tipps zum Prompting

  1. **Clip taggen** : Der Clip, den Sie laden, ist `@Video1`. Andere verbundene Medien sind `@Image1`, `@Video2` und `@Audio1`
  2. **Keine Steuerung von Dauer oder Seitenverhältnis** : Die Ausgabe behält Länge und Form des Quellclips, und einige Frames können verloren gehen. Schneiden Sie lange Clips mit den Video-Nodes zurecht, bevor Sie sie bearbeiten
  3. **Eine Änderung pro Durchgang** : Das Modell kann mehrere Änderungen in einer Anfrage umsetzen, aber eine einzelne saubere Änderung pro Durchgang erhält die Detailtreue besser. Beginnen Sie mit dem Edit und danach die Sperrliste, zum Beispiel „gleiche Kamera, gleiche Bewegung, gleicher Bildausschnitt, gleiches Licht“. Alles, was nicht angegeben wird, neigt zum Abdriften
  4. **Silhouette beibehalten** : Ein Ersatzobjekt, dessen Form nah am Original liegt, sorgt dafür, dass Hände und Kontaktpunkte weiterhin zusammenpassen
  5. **Kosten eines Edits** : Edits rendern etwa 1.5- bis 2-mal langsamer als eine frische Generierung derselben Länge, und das Audio wird zusammen mit dem Bild neu generiert
  6. **Grenzen des Quellclips** : 2 bis 45 Sekunden, maximal 4096 Pixel an der langen Kante und 100 MB, bei 24 bis 60 fps



## HappyWan-Workflow zur Videoerweiterung

Generieren Sie, was als Nächstes passiert. Das letzte Bild der Quelle wird zum ersten Bild des neuen Teils, und die Kamera behält ihren Schwung, sodass beide wie eine einzige Aufnahme wirken.

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

JSON herunterladen oder in der Template Library nach „HappyWan“ suchen

#### Tipps zum Prompting

  1. **Nur der neue Teil kommt zurück** : Der Node gibt die Erweiterung allein zurück, nicht Quelle plus Erweiterung. Fügen Sie beide mit einem Video-Concatenate-Node zusammen, wenn Sie eine einzelne Datei möchten
  2. **Dauer** : 2 bis 45 Sekunden für den neuen Teil oder `auto`. Der Quellclip und der neue Teil dürfen zusammen höchstens 90 Sekunden ergeben
  3. **Eine Bewegung, eine Geschwindigkeit** : Ein einzelnes langsames Herauszoomen oder ein Kranaufstieg wirkt deutlich besser als mehrere Kamerabewegungen im selben Durchlauf
  4. **Sagen Sie, was nicht passieren darf** : Kein Schnitt, kein Snap-Zoom, kein neues Motiv, kein Szenenwechsel. Erweiterungen driften, wenn die Bewegung vage bleibt
  5. **Rückwärts erweitern** : Beginnen Sie den Prompt mit „Before this clip, …“, um den Teil zu generieren, der vor der Quelle kommt
  6. **Audio und Grenzwerte** : Der Ton wird pro Durchlauf generiert, blenden Sie daher etwa 0.2 Sekunden über, wo zwei Teile aneinandergefügt werden. Der Quellclip ist 2 bis 45 Sekunden lang, höchstens 4096 Pixel an der langen Kante und 100 MB groß, bei 24 bis 60 fps



## Loslegen

  1. Aktualisieren Sie ComfyUI auf Version 0.47.4 oder neuer, oder verwenden Sie den neuesten [Comfy Desktop](https://www.comfy.org/download)
  2. Öffnen Sie die Vorlagenbibliothek und suchen Sie nach `HappyWan`
  3. Laden Sie einen der fünf Workflows: Text zu Video, Bild zu Video, Referenz zu Video, Videobearbeitung oder Videoerweiterung
  4. Melden Sie sich mit Ihrem Comfy-Konto an und stellen Sie sicher, dass Sie über genügend [Credits](https://docs.comfy.org/de/interface/credits) verfügen
  5. Verbinden Sie die Eingabematerialien, schreiben Sie den Prompt und führen Sie den Workflow aus



## Häufig gestellte Fragen

Was ist HappyWan?

HappyWan ist Alibabas All-in-One-Modell zur Videogenerierung, die Generation nach Wan 3.0, in ComfyUI über Partner-Nodes verfügbar. Ein einziges Modell übernimmt Text zu Video, Bild zu Video aus einem ersten und/oder letzten Frame, Referenz zu Video, Videobearbeitung und Videoerweiterung und generiert Clips mit synchronisiertem Audio.

Wie lang kann ein HappyWan-Clip sein?

Bis zu 45 Sekunden in einem einzigen Durchlauf. Die Dauer-Option akzeptiert 2 bis 45 Sekunden oder `auto`, damit das Modell eine Länge aus dem Prompt wählt. Ein Lauf der Videoerweiterung fügt bis zu 45 weitere Sekunden hinzu, wobei der Quell-Clip und der neue Teil zusammen 90 Sekunden oder weniger ergeben.

Generiert HappyWan Audio?

Ja. Dialoge, Soundeffekte und Musik werden zusammen mit dem Bild generiert, und Audio kann auch als Referenz zugeführt werden. Schalten Sie die Option `audio` aus, um stummes Video zu erhalten.

Was ist der Unterschied zwischen happywan und happywan-prime?

Beide werden über die Option `model` jedes HappyWan-Node ausgewählt. `happywan-prime` ist die schnellere Version mit denselben Fähigkeiten und wird zu einem höheren Preis pro Sekunde abgerechnet. Nutzen Sie sie für Entwürfe und Iterationen und das Standardmodell `happywan` für finale Renderings.

Kann HappyWan ein vorhandenes Video bearbeiten oder erweitern?

Ja. Video Edit rendert einen Clip anhand einer Textanweisung neu und behält dessen Länge und Framing bei. Video Extension generiert den Teil vor oder nach einem Clip und gibt nur den neuen Teil zurück, den Sie selbst mit der Quelle verbinden.

Wie viele Referenzen akzeptiert HappyWan?

Bis zu 70 in einer Anfrage: 50 Bilder, 10 Videos und 10 Audioclips. Referenzvideos sind jeweils 2 bis 45 Sekunden lang, mit einem kombinierten Limit von 45 Sekunden, und dasselbe gilt für Referenz-Audioclips.

Kann HappyWan eine Figur über mehrere Einstellungen hinweg konsistent halten?

Ja. Legen Sie die Figur, das Kostüm oder das Produkt auf eine Referenz-Eingabe und benennen Sie es im Prompt, dann bleibt das Design über die Einstellungen innerhalb einer Generierung hinweg erhalten. Genau dafür ist der Workflow Referenz zu Video gedacht: separate Referenzen für die Figur, die Umgebung und das Storyboard, jede mit ihrer eigenen Aufgabe.

Rendert HappyWan Text im Bild und Sprache in anderen Sprachen?

Ja. Dialoge, Musik und Text im Bild werden in Dutzenden Sprachen und Dialekten generiert. Geben Sie den genauen Wortlaut, der im Bild erscheinen soll, im Prompt an, und zwar in der Sprache, in der er erscheinen soll.

Wie wird HappyWan abgerechnet?

Pro Sekunde generierten Videos, zu einem Satz, der von der Auflösung der Ausgabe bestimmt wird, mit einem höheren Satz für `happywan-prime`. Video Edit und Video Extension verarbeiten zusätzlich einen Quell-Clip, daher liegt ihr Satz zwischen dem Eingabe- und dem Ausgabepreis. Siehe [Preise für Partner-Nodes](https://docs.comfy.org/de/tutorials/partner-nodes/pricing).

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/tutorials/partner-nodes/wan/happywan.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/tutorials/partner-nodes/wan/happywan)

[Vidu Q4 Preview](https://docs.comfy.org/de/tutorials/partner-nodes/vidu/vidu-q4-preview)[Wan3 0](https://docs.comfy.org/de/tutorials/partner-nodes/wan/wan3-0)
