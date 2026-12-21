---
url: https://docs.comfy.org/de/installation/desktop/usage/apps/
title: Comfy Desktop Apps: fertige Tools ausf\u00fchren - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-21T16:43:34.100889+00:00
---

# Comfy Desktop Apps: fertige Tools ausführen - ComfyUI

> Source: https://docs.comfy.org/de/installation/desktop/usage/apps/

## Auf dieser Seite

Nach oben

  * Eine App finden
  * App ausführen
  * Eine App wechseln oder verlassen
  * Läufe über die Titelleiste verfolgen
  * Wo Apps ausgeführt werden
  * Credits
  * Den Workflow einer App in ComfyUI öffnen
  * Ergebnisse speichern und anzeigen
  * Nach einer App fragen
  * Fehlerbehebung



Anleitung

# Comfy Desktop Apps: fertige Tools ausführen

Seite kopierenSeite kopieren

Fertige Apps in Comfy Desktop finden, auf Comfy Cloud oder lokal starten, ihre Workflows in ComfyUI öffnen und sehen, wann Credits anfallen.

Seite kopierenSeite kopieren

Eine App in Comfy Desktop ist ein fertiges Werkzeug, das von Comfy erstellt wurde. Jede App erledigt eine Aufgabe über eine einfache Oberfläche: Sie fügen Ihr Bild, Ihr Video oder Ihren Text hinzu und führen die App aus, ohne einen Workflow zu erstellen. Apps öffnen sich in Comfy Desktop und werden auf Comfy Cloud oder auf Ihrer eigenen GPU ausgeführt. ![Apps-Seite in Comfy Desktop, nummeriert: 1 das Feld Search apps oben rechts, 2 eine App-Karte mit ihrem BETA-Tag, Namen und Beschreibung, 3 die Karte Missing an app? mit Ask for an app](https://mintcdn.com/dripart/OUE8bmm8sQ3DY9Q8/images/desktop/usage/comfy-desktop-apps-page.png?fit=max&auto=format&n=OUE8bmm8sQ3DY9Q8&q=85&s=72a93f37b8994de977d01b06a8249e2b)

  1. **Search apps** : filtert die Karten nach App-Name und Beschreibung.
  2. **App-Karte** : der Name der App und ihre Funktion. Ein **BETA** -Tag kennzeichnet eine App in der Vorschau. Klicken Sie auf die Karte, um die App zu öffnen.
  3. **Missing an app?** : öffnet **Ask for an app** , bei der Sie eine App anfordern, die Comfy nicht erstellt hat. Weitere Informationen finden Sie unter Ask for an app.



App| Funktion  
---|---  
**HappyWan Video Generator**|  Erzeugt Video aus Text, einem ersten und letzten Frame oder Referenzbildern, -videos und -ton.  
**Image Generation and Editing**|  Erzeugt und bearbeitet Bilder auf einem Board zum Ausprobieren von Prompts.  
**Image and Video Studio**|  Erzeugt Bilder und Video aus Text, einem Start- und Endframe oder Referenzbildern.  
**Character Swap**|  Ersetzt eine Figur in einer Szene.  
**Extend Picture**|  Erweitert das Bild durch Outpainting über den ursprünglichen Rahmen hinaus.  
**Extend Video**|  Setzt einen Clip ab einer Stelle auf einer Timeline fort.  
**Remove Background**|  Erstellt saubere Freisteller aus jedem Bild oder Video.  
**SDR to HDR**|  Bringt Standardbilder in den HDR-Bereich.  
**Product Ads**|  Verwandelt ein Produktfoto in werbetaugliche Visuals.  
**Product Swap**|  Ersetzt ein Produkt in einer Szene.  
  
Comfy fügt laufend Apps hinzu, daher kann die Seite mehr anzeigen, als in der Tabelle stehen.

Bei Desktop-Apps handelt es sich weder um den Tab **Apps** in ComfyUI, in dem Ihre eigenen gespeicherten App-Workflows aufgelistet werden, noch um den [App-Modus](https://docs.comfy.org/de/interface/app-mode). Weitere Informationen finden Sie im [Tab Apps in ComfyUI](https://docs.comfy.org/de/interface/apps).

## Eine App finden

Öffnen Sie die Seite **Apps** auf eine der folgenden Weisen:

  * Klicken Sie in der **Seitenleiste** auf **Apps**.
  * Klicken Sie auf **Home** unterhalb der Reihe der Apps auf **See all apps**.

![Apps-Seite in Comfy Desktop mit nummerierter Seitenleiste: 1 Home, 2 Templates, 3 Apps, 4 Assets unter der Überschrift MY WORK, 5 Builds, 6 Comfy Cloud, wobei Apps als ausgewählt markiert ist](https://mintcdn.com/dripart/OUE8bmm8sQ3DY9Q8/images/desktop/usage/comfy-desktop-apps-sidebar.png?fit=max&auto=format&n=OUE8bmm8sQ3DY9Q8&q=85&s=3f47d121361940f23aea3dbfa8fcabc3)

  1. **Home** : die Seite, die Comfy Desktop beim Start öffnet.
  2. **Templates** : der Comfy-Vorlagenkatalog.
  3. **Apps** : die Seite Apps, die als ausgewählt markiert ist, solange Sie sich darauf befinden.
  4. **Assets** : was Ihre Builds und Comfy Cloud generiert haben.
  5. **Builds** : Ihre Builds, mit der Plus-Schaltfläche (**+**) für ein neues Build.
  6. **Comfy Cloud** : der Cloud-Build, der eine App ausführt, wenn Sie **Comfy Cloud** wählen.

Jede App ist eine Karte mit ihrem Namen. Halten Sie den Zeiger über eine Karte, um zu lesen, was die App macht. Um eine App zu finden, geben Sie oben rechts in **Search apps** ein. Die Suche berücksichtigt den Namen und die Beschreibung einer App. Die Seite hat keine Kategorien und keine Filter. Auf **Home** dreht sich die Reihe der Apps, wenn Sie auf eine Karte an einer der beiden Seiten klicken. Klicken Sie auf die Karte in der Mitte, um diese App zu öffnen.

## App ausführen

  1. Klicken Sie auf die Karte einer App. Die App öffnet sich im Fenster von Comfy Desktop, neben der **Seitenleiste**.
  2. Fügen Sie im linken Panel Ihre Eingabe hinzu. Klicken Sie auf **Examples** , um mit einem Beispiel zu starten, oder importieren Sie Ihr eigenes Bild oder Video. Manche Apps fragen zusätzlich einen Prompt oder ein Modell ab.
  3. Klicken Sie auf **Choose where to run** und wählen Sie dann **Comfy Cloud** oder **This computer**. Siehe Wo Apps ausgeführt werden.
  4. Klicken Sie auf die Schaltfläche unten im Panel. Ihr Name richtet sich nach der App, etwa **Generate** oder **Remove background**.

Der Tab **Examples** rechts zeigt Beispielergebnisse für die App. Klicken Sie auf **Create** , um Ihre eigenen Ergebnisse zu sehen. ![App Remove Background in Comfy Desktop, nummeriert: 1 All apps und der App-Name, 2 die Eingabe Your image or video, 3 Import image or video, 4 Choose where to run, 5 die Schaltfläche Remove background, 6 der Tab Examples mit Beispiel-Freistellungen](https://mintcdn.com/dripart/9B5KNlbcvxyUwmr7/images/desktop/usage/comfy-desktop-remove-background-app.png?fit=max&auto=format&n=9B5KNlbcvxyUwmr7&q=85&s=4976ff0ee446a1d485fff7c69004c44f)

  1. **All apps** : führt zurück zur Apps-Liste, daneben steht der Name der App.
  2. **Your image or video** : das Eingabefeld. **Examples** daneben lädt ein Beispiel.
  3. **Import image or video** : wählt ein Bild oder Video von Ihrem Computer aus.
  4. **Choose where to run** : schickt den Lauf an Comfy Cloud oder an diesen Computer.
  5. **Remove background** : führt die App aus.
  6. **Examples** : Beispiel-Freistellungen rechts, jede mit einer Schaltfläche **Use**. **Create** zeigt Ihre eigenen Ergebnisse.

Eine App mit mehr Eingängen wie **Character Swap** benötigt ein Charakterbild, ein Video, einen Prompt, ein Modell und eine Qualitätseinstellung: ![App Character Swap in Comfy Desktop, nummeriert: 1 Your character, 2 Your video, 3 Prompt, 4 Model, 5 Quality, 6 Choose where to run, 7 Generate, 8 der Tab Examples mit VOR- und NACH-Beispielen](https://mintcdn.com/dripart/9B5KNlbcvxyUwmr7/images/desktop/usage/comfy-desktop-character-swap.png?fit=max&auto=format&n=9B5KNlbcvxyUwmr7&q=85&s=68c0a69ce345efebaf9f4e04798c1e61)

  1. **Your character** : bis zu drei Bilder der Person, die in den Clip eingefügt werden soll.
  2. **Your video** : der Clip, in den die Person eingefügt wird.
  3. **Prompt** : was das Ergebnis zeigen soll.
  4. **Model** : das Modell, das die App ausführt.
  5. **Quality** : die Auflösung des Ergebnisses.
  6. **Choose where to run** : Comfy Cloud oder dieser Computer.
  7. **Generate** : führt die App aus.
  8. **Examples** : VOR- und NACH-Beispiele rechts, jeweils mit einer Schaltfläche **Use**. **Create** zeigt Ihre eigenen Ergebnisse.



## Eine App wechseln oder verlassen

  * Klicken Sie oben links in der App auf **All apps** oder in der **Seitenleiste** auf **Apps** , um zur Liste zurückzukehren.
  * Solange eine App geöffnet ist, wird ihr Name unter **Apps** in der **Seitenleiste** angezeigt. Klicken Sie auf den Namen, um dorthin zurückzukehren, wo Sie die App verlassen haben.

Ein Fenster enthält jeweils nur eine App. Wenn Sie eine andere App öffnen, wird die aktuell geöffnete ersetzt. Links, die aus der App herausführen, öffnen sich in Ihrem Browser.

## Läufe über die Titelleiste verfolgen

Während eine App geöffnet ist, zeigt die **Titelleiste** sie an: den Namen der App, **3 running** , während mehrere Apps ausgeführt werden, oder **2 apps are ready** , sobald ein Lauf abgeschlossen ist und Sie das Ergebnis noch nicht angesehen haben. Ein sich drehendes Symbol bedeutet, dass ein Lauf noch ausgeführt wird, und ein Punkt markiert ein Ergebnis, das Sie noch nicht gesehen haben. Klicken Sie auf diese Bezeichnung, um die Liste der Läufe zu öffnen. Die Läufe sind unter **Comfy Cloud** und **This computer** gruppiert, und jede Zeile zeigt:

  * Die App und den Schritt, in dem sie sich befindet, etwa **Step 2 of 4** , über einem dünnen Fortschrittsbalken.
  * **Waiting** , **Next** oder **3 runs ahead** , während der Lauf darauf wartet, an die Reihe zu kommen.
  * Wie lange der Lauf bereits läuft.
  * Eine Stopp-Schaltfläche, die angezeigt wird, wenn Sie den Zeiger über der Zeile halten oder sie mit der Tastatur fokussieren.

Eine abgeschlossene Zeile zeigt **Done** , **Failed** oder **Stopped**. Klicken Sie auf eine beliebige Zeile, um die zugehörige App zu öffnen. **Finished · 2** blendet die beendeten Läufe aus, und **Other apps** listet die Apps auf, die geöffnet, aber inaktiv sind. Die Stopp-Schaltfläche beendet nur diesen Lauf und fragt vorher nicht nach. Wenn Sie einen Lauf beenden, bleibt die App geöffnet, sodass Sie ihn erneut starten können.

## Wo Apps ausgeführt werden

**Choose where to run** bietet zwei Optionen: ![Das Menü „Choose where to run“ ist über der Schaltfläche „Generate“ geöffnet, nummeriert: 1 Comfy Cloud mit „Runs on Comfy's cloud GPUs“, 2 This computer mit „Runs on your own GPU“](https://mintcdn.com/dripart/9B5KNlbcvxyUwmr7/images/desktop/usage/comfy-desktop-apps-where-to-run.png?fit=max&auto=format&n=9B5KNlbcvxyUwmr7&q=85&s=3e7d93c0e73313de7ebe742ca98f7ec7)

  1. **Comfy Cloud** : Die App wird auf den Cloud-GPUs von Comfy ausgeführt. Dafür ist Ihr Comfy-Konto erforderlich; falls Sie noch nicht angemeldet sind, fordert die App Sie zum Anmelden auf. Weitere Informationen finden Sie unter [Anmelden und Comfy Cloud öffnen](https://docs.comfy.org/de/installation/desktop/install#anmelden-und-comfy-cloud-%C3%B6ffnen).
  2. **This computer** : Die App wird auf Ihrer eigenen GPU ausgeführt und verwendet einen Ihrer lokalen Builds. Comfy Desktop wählt den Build, den die App anfordert, andernfalls einen laufenden Build, andernfalls den zuletzt verwendeten Build. Builds, die älter sind als die ComfyUI-Version, die die App benötigt, werden übersprungen. Comfy Desktop startet diesen Build im Hintergrund ohne ein ComfyUI-Fenster. Ein Build, der nur für eine App gestartet wurde, wird nach 10 Minuten beendet, wenn er nichts zu tun hat.

Apps werden nicht auf Remote-Builds oder Legacy Desktop Builds ausgeführt. Wie Sie einen lokalen Build hinzufügen, erfahren Sie unter [Builds](https://docs.comfy.org/de/installation/desktop/usage/instance-management#install-a-new-build).

## Credits

Das Durchsuchen und Öffnen von Apps ist kostenlos. Was eine Ausführung kostet, hängt von den Modellen ab, die die App verwendet, und davon, wo sie ausgeführt wird:

  * Eine App, die auf offenen Modellen basiert, ist auf Ihrer eigenen GPU kostenlos ausführbar.
  * Eine App, die Partnermodelle verwendet, verbraucht Comfy Credits, unabhängig davon, wo sie ausgeführt wird.
  * Eine Ausführung auf Comfy Cloud verbraucht Comfy Credits, genau wie jede andere Ausführung auf Comfy Cloud.

Ihr **Credits** -Guthaben unten in der **Seitenleiste** wird aktualisiert, sobald Sie eine App schließen. Informationen zu Tarifen und Preisen finden Sie unter [Comfy Cloud](https://docs.comfy.org/de/get_started/cloud).

## Den Workflow einer App in ComfyUI öffnen

Eine App kann den Workflow, der hinter ihr steht, in ComfyUI öffnen, sodass Sie ihn selbst ändern können. Verwenden Sie dafür die Steuerung der App. Comfy Desktop startet den Build, falls er nicht läuft, öffnet dessen ComfyUI-Fenster und lädt den Workflow dort. Der Workflow wird auf Comfy Cloud oder in einem lokalen Build geöffnet, je nachdem, wo die App ausgeführt wurde.

## Ergebnisse speichern und anzeigen

Wenn eine App ein Ergebnis anzeigt, öffnet Comfy Desktop es in einem Viewer:

  * **Download** speichert eine Kopie, wenn die Datei noch nicht auf diesem Computer liegt.
  * **Show in Finder** , **Show in Explorer** oder **Show in folder** öffnet den Ordner der Datei, wenn sie auf diesem Computer liegt.
  * **Open workflow** öffnet den Workflow, der die Datei erstellt hat.
  * **View in Assets** öffnet ein Ergebnis aus Comfy Cloud auf der Seite [Assets](https://docs.comfy.org/de/installation/desktop/usage/assets).

Wenn eine auf diesem Computer laufende App ein Modell benötigt, erscheint der Download im Bereich [Downloads](https://docs.comfy.org/de/installation/desktop/usage/downloads). Comfy Desktop lädt für Apps nur `.safetensors`-Modelle von Hugging Face herunter.

## Nach einer App fragen

Die letzte Karte auf der Seite **Apps** trägt die Überschrift **Missing an app?**

  1. Klicken Sie auf **Ask for an app**. Der Dialog heißt **What app do you want?**.
  2. Wählen Sie in **What do you use ComfyUI for?** eine Antwort. Die Liste beginnt mit **Choose one**.
  3. Wählen Sie in **What kind of team do you work in?** eine Antwort. Bei **Other** tragen Sie Ihren Teamtyp in **Your kind of team** ein.
  4. Beschreiben Sie die App im Feld **Say what it should make, from what** mit bis zu 500 Zeichen.
  5. Klicken Sie auf **Send**. Die Schaltfläche bleibt deaktiviert, bis beide Listen beantwortet und die Beschreibung ausgefüllt ist.

Im Dialog steht **Thanks. We got your request.** , und er schließt sich nach ein paar Sekunden von selbst; alternativ klicken Sie auf **Done**. Kann die Anfrage nicht gesendet werden, steht dort **Couldn’t send your request. Try again.** , und Sie können erneut auf **Send** klicken. ![Dialog Ask for an app in Comfy Desktop: wofür Sie ComfyUI nutzen, in welcher Art Team Sie arbeiten, ein Beschreibungsfeld und Send](https://mintcdn.com/dripart/VgVj9PWTjJAhxTSz/images/desktop/usage/comfy-desktop-ask-for-an-app.png?fit=max&auto=format&n=VgVj9PWTjJAhxTSz&q=85&s=36547d5203366afd5c45cc1e64548d50)

## Fehlerbehebung

Apps wurden nicht geladen

Auf der Seite **Apps** steht **Apps wurden nicht geladen** , oder auf **Home** erscheint **Apps konnten nicht geladen werden. Prüfen Sie Ihre Verbindung und versuchen Sie es erneut.** Prüfen Sie Ihre Internetverbindung, und klicken Sie dann auf **Erneut versuchen**.

Eine App wurde nicht geladen

In der App erscheint **wurde nicht geladen** zusammen mit **Prüfen Sie Ihre Internetverbindung und versuchen Sie es dann erneut.** Klicken Sie auf **Erneut versuchen** oder auf **All apps** , um zur Liste zurückzukehren.

Eine App kann auf diesem Computer nicht ausgeführt werden

Die App zeigt eine dieser Meldungen an:

  * **Fügen Sie einen lokalen Build in Comfy Desktop hinzu, um Apps auf diesem Computer auszuführen.** [Installieren Sie einen Build](https://docs.comfy.org/de/installation/desktop/usage/instance-management#install-a-new-build), oder führen Sie die App in Comfy Cloud aus.
  * **Diese App benötigt ComfyUI oder neuer. Aktualisieren Sie einen lokalen Build in Comfy Desktop.** [ComfyUI aktualisieren](https://docs.comfy.org/de/installation/desktop/usage/build-management#comfyui-aktualisieren) in einem Build.
  * **wird noch installiert. Versuchen Sie es erneut, sobald der Vorgang abgeschlossen ist.** Warten Sie die Installation auf **Home** ab, und führen Sie die App dann erneut aus.
  * **Comfy Desktop konnte nicht starten.** Siehe [Einen Build reparieren, der fehlschlägt](https://docs.comfy.org/de/installation/desktop/usage/build-troubleshooting#fehlgeschlagenen-build-beheben).



Die Suche findet nichts

Auf der Seite steht **Keine Treffer**. Versuchen Sie ein anderes Wort, oder klicken Sie auf **Suche leeren**. Um eine App anzufragen, die es noch nicht gibt, klicken Sie auf **App anfragen**.

Zuletzt geändert am 21. Dezember 2026

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/installation/desktop/usage/apps.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/installation/desktop/usage/apps)

[Build beheben](https://docs.comfy.org/de/installation/desktop/usage/build-troubleshooting)[Assets](https://docs.comfy.org/de/installation/desktop/usage/assets)
