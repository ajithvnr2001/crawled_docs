---
url: https://docs.comfy.org/de/installation/desktop/usage/instance-management/
title: Builds in Comfy Desktop: ComfyUI-Build installieren, ausf\u00fchren und starten - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-21T16:43:34.355634+00:00
---

# Builds in Comfy Desktop: ComfyUI-Build installieren, ausführen und starten - ComfyUI

> Source: https://docs.comfy.org/de/installation/desktop/usage/instance-management/

## Auf dieser Seite

Nach oben

  * Arten von Comfy-Builds
  * Ihre Builds finden
    * Schnellaktionen aus der Build-Liste
  * Einen neuen Build installieren
  * Ein vorhandenes ComfyUI hinzufügen
  * Mit einem ComfyUI-Server verbinden
  * Einen Build starten, stoppen und neu starten
    * Mehr als einen Build ausführen
    * Stoppen oder neu starten
  * Einen Build starten, wenn Comfy Desktop geöffnet wird
  * Builds verwalten



Builds

# Builds in Comfy Desktop: ComfyUI-Build installieren, ausführen und starten

Seite kopierenSeite kopieren

ComfyUI-Build in Comfy Desktop finden, installieren, hinzufügen oder verbinden, starten, stoppen und automatisch starten sowie die Verwaltungsseiten öffnen.

Seite kopierenSeite kopieren

In Comfy Desktop können Sie ComfyUI auf diesem Computer, in Comfy Cloud oder auf einem ComfyUI-Server auf einem anderen Rechner ausführen. Jede dieser Varianten ist ein Build. Comfy Desktop listet Comfy Cloud für Sie auf; alle anderen Builds installieren, hinzufügen oder verbinden Sie, bevor Sie sie öffnen. Diese Seite behandelt die Seite **Builds** : die Arten von Builds, wie Sie sie finden, das Menü für Schnellaktionen, wie Sie einen Build installieren, hinzufügen oder verbinden und wie Sie ihn starten, stoppen, neustarten und automatisch starten. Für jeden Teil der Verwaltung eines Builds gibt es eine eigene Seite, aufgeführt unter Builds verwalten.

## Arten von Comfy-Builds

Wo ein Build läuft, entscheidet darüber, was Sie damit tun können. Die Seite **Builds** gruppiert Builds danach, wo sie laufen:

Wo er läuft| Was es ist| Wie Sie einen erhalten  
---|---|---  
**This computer**|  ComfyUI ist auf diesem Computer installiert. Der Typ ist **Standalone** , **Git clone** , **Portable** , **Legacy Desktop** oder **Build** (ein Developer Platform Build aus dem Workspace Ihres Teams).| Einen neuen Build installieren oder ein bereits vorhandenes ComfyUI hinzufügen.  
**Cloud**|  Comfy Cloud. Es läuft auf GPUs in der Cloud und erfordert ein Comfy-Konto.| Comfy Desktop listet es für Sie als **Comfy Cloud** auf.  
**Remote**|  Ein ComfyUI-Server, der auf einem anderen Rechner läuft und über seine URL erreichbar ist.| Mit einem ComfyUI-Server verbinden.  
  
Comfy Cloud zeigt **Log in to use** an, bis Sie sich [anmelden](https://docs.comfy.org/de/installation/desktop/install#anmelden-und-comfy-cloud-%C3%B6ffnen). Das Schnellaktionsmenü von Comfy Cloud enthält kein **Stop** , **Auto start** oder **Uninstall** ; der Name **Comfy Cloud** bleibt unverändert.

## Ihre Builds finden

Die Seite **Builds** listet jeden Build in Ihrem Workspace auf. Um sie zu öffnen, klicken Sie in der **Seitenleiste** auf **Builds**. ![Seite „Builds“ in Comfy Desktop, nummeriert: 1 die Schaltfläche New build, 2 die Filter All, This computer und Cloud, 3 die Sortierung Last used, 4 das Feld Search builds, 5 die Karte des ComfyUI-Builds, 6 die Karte von Comfy Cloud](https://mintcdn.com/dripart/OUE8bmm8sQ3DY9Q8/images/desktop/installation/comfy-desktop-builds.png?fit=max&auto=format&n=OUE8bmm8sQ3DY9Q8&q=85&s=a1e997adde1118e16da9d3d78520ecb3)

  1. **New build** : startet einen Build. Der Pfeil daneben öffnet **More build options**.
  2. **Where it runs** : **All** , **This computer** , **Cloud** oder **Remote** , wenn Sie einen Build dieser Art haben.
  3. **Sort** : **Last used** oder **Name**.
  4. **Search builds** : findet einen Build über seinen Namen.
  5. Die Karte **ComfyUI** : ein lokaler Build auf diesem Computer.
  6. Die Karte **Comfy Cloud**.

Oben auf der Seite:

  * **New build** : startet einen neuen Build. Klicken Sie auf den Pfeil daneben (**More build options**), um **Add existing build** und **Load snapshot** zu erreichen.
  * **Where it runs** : filtert die Liste. **All** und **This computer** sind immer vorhanden. **Cloud** und **Remote** erscheinen, sobald Sie einen Build dieser Art haben.
  * **Sort** : sortiert Builds nach **Last used** oder **Name**. Builds, die gerade installiert werden, bleiben oben.
  * **Search builds** : findet einen Build über seinen Namen. Wenn nichts passt, klicken Sie auf **Clear filters**.

Jeder Build ist eine Kachel. Eine Kachel zeigt den Status des Builds, etwa **Running** , **Starting…** , **Auto start** oder **Error**. Wenn Sie den Zeiger über eine Kachel halten, sehen Sie, was ein Klick bewirkt: **Click to start** , **Click to open** oder **Click to view logs**. Wenn Sie noch keine Builds haben, zeigt die Seite **No builds yet** und **Install ComfyUI on this computer, or run it on Comfy Cloud.** Die **Seitenleiste** listet außerdem jeden Build unterhalb von **Builds** auf: ![Seite „Builds“ in Comfy Desktop, nummeriert: 1 Create, 2 Home, 3 Templates, 4 Apps, 5 Recents unter der Überschrift MY WORK, 6 Assets, 7 Builds, 8 der ComfyUI-Build, 9 Comfy Cloud, mit den Build-Karten für ComfyUI und Comfy Cloud rechts](https://mintcdn.com/dripart/VgVj9PWTjJAhxTSz/images/desktop/installation/comfy-desktop-builds-sidebar.png?fit=max&auto=format&n=VgVj9PWTjJAhxTSz&q=85&s=c4d72a91b5405ad079bab43928b37168)

  1. **Create** : öffnet ComfyUI in dem Build, der im Tooltip genannt wird.
  2. **Home** : die Seite, auf der Comfy Desktop öffnet.
  3. **Templates** : der Comfy-Vorlagenkatalog.
  4. **Apps** : die fertigen Werkzeuge.
  5. **Recents** : die Workflows, die Sie gespeichert haben, und die Apps, die Sie ausgeführt haben.
  6. **Assets** : was Ihre Builds und Comfy Cloud generiert haben.
  7. **Builds** : alle Ihre Builds.
  8. **ComfyUI** : der lokale Build, der auf diesem Computer installiert ist.
  9. **Comfy Cloud** : Ihre Builds auf Comfy Cloud.


  * Ein Spinner und ein Prozentwert bedeuten, dass der Build gerade installiert wird.
  * Ein grüner Punkt bedeutet, dass der Build läuft.
  * Ein roter Punkt bedeutet, dass der Build abgestürzt ist oder nicht gestartet wurde. Halten Sie den Zeiger über den Build, um den Grund zu lesen.
  * Klicken Sie auf einen Build, um seine [Build-Seite](https://docs.comfy.org/de/installation/desktop/usage/build-management) zu öffnen.
  * Klicken Sie mit der rechten Maustaste auf einen Build, um sein Schnellaktionsmenü zu öffnen.

Zu **Home** und dem Rest der **Seitenleiste** siehe [In Comfy Desktop zurechtfinden](https://docs.comfy.org/de/installation/desktop/usage/overview).

### Schnellaktionen aus der Build-Liste

Klicken Sie mit der rechten Maustaste auf einen Build in der **Seitenleiste** oder auf seine Kachel auf der Seite **Builds** bzw. auf seine Karte auf **Home** , um ein kurzes Menü mit Aktionen zu öffnen. Bei einer Kachel oder Karte können Sie auch den Zeiger darüber halten, bis rechts die Schaltfläche **⋯** erscheint, und dann darauf klicken. ![Schnellaktionsmenü über dem ComfyUI-Build, nummeriert 1-11: 1 Start, 2 Auto start, 3 Manage, 4 Update, 5 Rename, 6 Duplicate, 7 Show in Finder, 8 Export snapshot, 9 Restore snapshot, 10 Forget, 11 Uninstall](https://mintcdn.com/dripart/OUE8bmm8sQ3DY9Q8/images/desktop/usage/comfy-desktop-build-quick-actions.png?fit=max&auto=format&n=OUE8bmm8sQ3DY9Q8&q=85&s=281e08beb9adefd04e157732126ebaba) Das Menü zeigt nur die Aktionen, die gerade für den Build gelten. Die Nummern im Screenshot folgen dem Menü für diesen Build: 1 Start, 2 Auto start, 3 Manage, 4 Update, 5 Rename, 6 Duplicate, 7 Show in Finder, 8 Export snapshot, 9 Restore snapshot, 10 Forget, 11 Uninstall.

  1. **Start** oder, während der Build läuft, **View logs** , **Restart** und **Stop**. Während er installiert oder startet: **View logs** und **Cancel**. Nach einem Absturz: **View error**.
  2. **Auto start** oder **Turn off auto start**. Siehe Einen Build starten, wenn Comfy Desktop geöffnet wird.
  3. **Manage** , das die [Seite des Builds](https://docs.comfy.org/de/installation/desktop/usage/build-management) öffnet.
  4. **Update** , wenn eine Aktualisierung verfügbar ist, oder **Migrate to Standalone** , wenn der Build zu einem Standalone-Build verschoben werden kann. Siehe [Später migrieren](https://docs.comfy.org/de/installation/desktop/usage/migrate#sp%C3%A4ter-migrieren).
  5. **Rename** , das die Seite des Builds mit dem Build-Namen zum Bearbeiten öffnet.
  6. **Duplicate**.
  7. **Show in Finder** , **Show in Explorer** oder **Show in folder**.
  8. **Export snapshot**. Siehe [Snapshots](https://docs.comfy.org/de/installation/desktop/usage/build-snapshots#snapshots-speichern-und-wiederherstellen).
  9. **Restore snapshot**. Siehe [Snapshots](https://docs.comfy.org/de/installation/desktop/usage/build-snapshots#snapshots-speichern-und-wiederherstellen).
  10. **Forget** , das den Build aus Comfy Desktop entfernt und seinen Ordner behält. Siehe [Einen Build entfernen](https://docs.comfy.org/de/installation/desktop/usage/build-duplicate-and-remove#build-entfernen).
  11. **Uninstall**. Siehe [Einen Build entfernen](https://docs.comfy.org/de/installation/desktop/usage/build-duplicate-and-remove#build-entfernen).

Wenn Sie in einem Workspace angemeldet sind, erscheint außerdem **Deploy to Cloud** , nach **Restore snapshot**. Siehe [Team-Builds](https://docs.comfy.org/de/installation/desktop/usage/workspaces-and-builds). **Auto start** , **Restart** und **View logs** gibt es nur in diesem Menü. Alles andere finden Sie auch auf der Seite des Builds, **Deploy to Cloud** eingeschlossen. Wenn ein Eintrag ausgegraut ist, halten Sie den Zeiger darüber, um den Grund zu lesen, etwa **Stop the running build first.**

## Einen neuen Build installieren

Ein neuer Build ist eine ComfyUI-Installation, die Comfy Desktop für Sie vornimmt: eine offizielle Version als **Standalone** -Build oder ein Developer Platform Build aus dem Workspace Ihres Teams. Der Dialog **New build** wählt die Einstellungen für diesen Computer aus. Die Installation lädt ComfyUI herunter und richtet die Python-Umgebung ein. Prüfen Sie daher die Zusammenfassung, bevor Sie auf **Install** klicken.

1

Dialog „New build“ öffnen

Öffnen Sie den Dialog auf eine der folgenden Arten:

  * Halten Sie in der **Seitenleiste** den Zeiger über **Builds** und klicken Sie dann auf die Plus-Schaltfläche (**+**) (**New build**).
  * Klicken Sie auf der Seite **Builds** auf **New build**.
  * Klicken Sie auf **Home** auf die Kachel **New build** , wenn **Home** sie anzeigt.

Der Dialog **New build** öffnet sich mit dem Einleitungstext **Set up a fresh ComfyUI install.**

2

Zusammenfassung prüfen

Wenn Sie angemeldet sind und Ihr Workspace Builds enthält, öffnet sich der Dialog mit **Your team’s builds**. Die Zeile **Release** listet sie mit dem Platzhalter **Select a build** auf. Um stattdessen eine offizielle Version zu installieren, legen Sie im nächsten Schritt **Source** auf **Official release** fest.Für eine offizielle Version zeigt der Dialog an, was installiert wird:![Dialog New build, nummeriert 1-7: 1 das Feld Name mit ComfyUI \(1\), 2 die Karte Detected mit einem Apple M4, 24 GB Speicher und Change, 3 Hardware, 4 Version, 5 Location, 6 Custom nodes, 7 Install](https://mintcdn.com/dripart/OUE8bmm8sQ3DY9Q8/images/desktop/installation/comfy-desktop-new-build.png?fit=max&auto=format&n=OUE8bmm8sQ3DY9Q8&q=85&s=5931dfd2029dad2a2522f5d4e05f9462)

  1. **Name** : der Name, den der Build in der **Seitenleiste** und auf der Seite **Builds** erhält. Das Feld zeigt einen vorgeschlagenen Namen an. Lassen Sie es leer, um diesen Namen zu verwenden, oder geben Sie einen eigenen ein.
  2. **Detected** : der Computer oder die GPU, die Comfy Desktop gefunden hat, mit dem Speicher in GB. Klicken Sie daneben auf **Change** , um die Einrichtung zu ändern.
  3. **Hardware** : der GPU-Typ, für den der Build erstellt wird, etwa **NVIDIA** , **AMD** , **Intel Arc (XPU)** , **Apple Silicon (MPS)** oder **CPU**. Der Hinweis dazu lautet: 
     * **Detected** : der GPU-Typ stimmt mit der von Comfy Desktop gefundenen GPU überein.
     * **No GPU acceleration** : der Build ist für **CPU**.
     * **Not supported** : dieser Computer unterstützt den ausgewählten GPU-Typ nicht.
  4. **Version** : die ComfyUI-Version, die installiert wird, und ihr Release. **Stable** installiert getestete Versionen, und **Latest on GitHub** installiert die neuesten Commits aus der master-Verzweigung.
  5. **Location** : der Ordner, in den der Build installiert wird, mit dem freien Speicherplatz auf diesem Laufwerk und dem für die Installation benötigten Speicherplatz. Klicken Sie auf **Browse** , um einen anderen Ordner auszuwählen.
  6. **Custom nodes** : zusätzliche Custom Nodes, die direkt nach ComfyUI installiert werden. Es zeigt **None** , bis Sie welche auswählen. Klicken Sie auf **Add** , um aus einer kurzen Liste beliebter Pakete zu wählen, nach weiteren zu suchen oder einen Link zu einem GitHub-Repository einzufügen. Eine Custom Node, die nicht installiert werden kann, bricht den Build nicht ab.
  7. **Install** : installiert ComfyUI mit der angezeigten Einrichtung.

Wenn der Hinweis bei **Hardware** **Detected** lautet und **Location** freien Speicherplatz ohne Warnung darunter anzeigt, passt die Einrichtung zu diesem Computer.

3

Einrichtung ändern (optional)

Klicken Sie auf **Change** , um **Change setup** zu öffnen. Dort steht: **Everything here is already set to what fits this computer.**![Dialog Change setup, nummeriert: 1 How to start, 2 Source, 3 Release, 4 Location, 5 Hardware, 6 Save changes](https://mintcdn.com/dripart/OUE8bmm8sQ3DY9Q8/images/desktop/usage/comfy-desktop-change-build.png?fit=max&auto=format&n=OUE8bmm8sQ3DY9Q8&q=85&s=282741fa317a23faa37d3974f4af4c11)

  1. **How to start** : Behalten Sie **Install a new build** bei.
  2. **Source** : **Official release** installiert ComfyUI. **Your team’s builds** installiert einen Developer Platform Build aus Ihrem Workspace. Siehe [Team-Builds](https://docs.comfy.org/de/installation/desktop/usage/workspaces-and-builds).
  3. **Release** : **Stable** installiert getestete Versionen. Wählen Sie die Version in der Liste neben **Stable** aus. **Latest on GitHub** installiert die neuesten Commits aus der master-Verzweigung.
  4. **Location** : der Installationsordner. Wählen Sie einen Ordner, der sich nicht im Comfy Desktop-Ordner, in OneDrive, in einem freigegebenen Modelle-, Eingabe- oder Ausgabeordner oder in einem anderen Build befindet. Klicken Sie auf **Browse** , um einen anderen Ordner auszuwählen.
  5. **Hardware** : der GPU-Typ, für den der Build erstellt wird. Jede Option listet ihre ComfyUI-Version, Python-Version und Downloadgröße auf.
  6. **Save changes** : wendet die Einrichtung an und kehrt zur Zusammenfassung zurück. **Discard** verwirft Ihre Änderungen.



4

Auf „Install“ klicken

Klicken Sie auf **Install**. Bevor die Installation beginnt, kann Comfy Desktop Sie aufhalten:

  * Unter **Location** wird ein Problem angezeigt und **Install** bleibt ausgegraut, wenn der Ordner keinen Build aufnehmen kann. Klicken Sie auf **Browse** und wählen Sie einen anderen Ordner.
  * **Low disk space** öffnet sich, wenn das Laufwerk weniger freien Speicherplatz bietet, als die Installation benötigt, oder weniger als 1 GB. Klicken Sie auf **Continue anyway** , um zu installieren, oder schließen Sie den Dialog und wählen Sie einen anderen Ordner.
  * **Update NVIDIA driver** erscheint für einen **NVIDIA** -Build unter Windows, wenn Ihr Treiber älter als das Minimum ist, das ComfyUI benötigt (derzeit 527.41). Der Hinweis liest **Update your NVIDIA driver to use your RTX 4090** (oder **your GPU**), zeigt Ihre Treiberversion und das Minimum und bietet **Download driver** , das die NVIDIA-Treiberseite öffnet, und **Check again**. Bis der Treiber die Prüfung besteht, ist **Install** nicht verfügbar, es sei denn, Sie wählen **Install for CPU instead** ; das stellt die Einrichtung auf den CPU-Build um, der deutlich langsamer läuft.



5

Installation verfolgen

Comfy Desktop kehrt zu **Home** zurück, und die Installation läuft im Hintergrund. Der Build zeigt **Installing ComfyUI** und den Prozentsatz auf **Home** und auf der Seite **Builds** sowie einen Spinner und den Prozentsatz in der **Seitenleiste** an.Um die einzelnen Schritte zu sehen, klicken Sie auf die Kachel des Builds oder wählen Sie **View logs** im Menü für Schnellaktionen aus. Der Dialog **Installing ComfyUI** listet die Schritte auf:

  1. **Download**
  2. **Extract**
  3. **Set up environment**
  4. **Get the latest ComfyUI** oder **Get ComfyUI** und die von Ihnen gewählte Version

Klicken Sie im Dialog auf **View logs** , um die Ausgabe der Installation anzuzeigen.So beenden Sie die Installation:

  1. Wählen Sie im Menü für Schnellaktionen **Cancel** aus.
  2. Klicken Sie auf **Cancel install**.

Die Installation wird beendet, und Comfy Desktop löscht die heruntergeladenen Dateien.

Wenn die Installation abgeschlossen ist, verschwindet der Spinner in der **Seitenleiste** , und der Build zeigt sein Laptop-Symbol. Zu **Auto start** siehe Einen Build starten, wenn Comfy Desktop geöffnet wird. Wenn die Installation fehlschlägt, siehe [Einen fehlerhaften Build beheben](https://docs.comfy.org/de/installation/desktop/usage/build-troubleshooting#fehlgeschlagenen-build-beheben).

## Ein vorhandenes ComfyUI hinzufügen

Wenn Sie ComfyUI selbst eingerichtet haben, über einen Git-Klon oder einen portablen Download, können Sie es zu Comfy Desktop hinzufügen. Comfy Desktop startet es aus seinem Ordner und verschiebt oder kopiert seine Dateien nicht. ![Dialogfeld „Change“ für einen vorhandenen Build, nummeriert: 1 How to start, 2 Where it is, 3 Install location, 4 Name, 5 Detected type, 6 Add build](https://mintcdn.com/dripart/OUE8bmm8sQ3DY9Q8/images/desktop/usage/comfy-desktop-existing-build.png?fit=max&auto=format&n=OUE8bmm8sQ3DY9Q8&q=85&s=d6d5d3dc837a7bc9249daa81667a48e3)

  1. **How to start** : **Use an existing build**.
  2. **Where it is** : **On this computer**.
  3. **Install location** : der Ordner, der ComfyUI enthält. Klicken Sie auf **Browse** , um ihn auszuwählen.
  4. **Name** : der Name, den der Build in der **Seitenleiste** und auf der Seite **Builds** erhält.
  5. **Detected type** : was Comfy Desktop in diesem Ordner gefunden hat. Dort steht **Browse to a directory first** , bis Sie einen Ordner auswählen.
  6. **Add build** : fügt den Build hinzu und schließt das Dialogfeld.

So fügen Sie den Build hinzu:

  1. Klicken Sie auf der Seite **Builds** auf den Pfeil neben **New build** (**More build options**) und wählen Sie dann **Add existing build** aus. Sie können auch **New build** öffnen, auf **Change** klicken, **How to start** auf **Use an existing build** setzen und **Where it is** auf **On this computer** setzen. Im Dialogfeld steht dann **Point Desktop at the ComfyUI you already have.**
  2. Klicken Sie neben **Install location** auf **Browse** und wählen Sie dann den ComfyUI-Ordner aus.
  3. Prüfen Sie **Detected type**. Dort steht **Standalone** , **Portable** , **Git clone** oder **Legacy Desktop**. Steht dort **Legacy Desktop** , halten Sie an und schließen Sie den Dialog: Wenn Sie es hier hinzufügen, verhindern Sie, dass Comfy Desktop es migriert. Folgen Sie stattdessen [Von Legacy Desktop migrieren](https://docs.comfy.org/de/installation/desktop/usage/migrate). Steht dort **No known install detected** , wählen Sie den Ordner aus, der ComfyUI selbst enthält, und keinen darüber liegenden Ordner.
  4. Behalten Sie unter **Name** den vorgeschlagenen Namen bei, oder geben Sie einen eigenen ein.
  5. Prüfen Sie bei einem **Git clone** die Angaben **Version** , **Repository** und **Branch**. **Virtual environment** zeigt den Ordner `.venv`, `venv`, `.env` oder `env`, den Comfy Desktop gefunden hat. Klicken Sie daneben auf **Browse** , um einen anderen Ordner auszuwählen.
  6. Klicken Sie auf **Add build**.

Der Build erscheint in der **Seitenleiste** und auf der Seite **Builds**. Trägt ein anderer Build bereits den von Ihnen eingegebenen Namen, steht unter **Name** : **A build named ”…” already exists. Please choose a different name.** Um einen Build aus einer Snapshot-Datei zu erstellen, wählen Sie **Load snapshot** unter **More build options**. Siehe [Einen Build aus einer Snapshot-Datei erstellen](https://docs.comfy.org/de/installation/desktop/usage/build-snapshots#build-aus-einer-snapshot-datei-erstellen).

## Mit einem ComfyUI-Server verbinden

Ein Remote-Build öffnet einen ComfyUI-Server, der auf einem anderen Rechner läuft, etwa einem GPU-Server in Ihrem Netzwerk. Sie benötigen die URL des Servers. ![Dialogfeld „Change“ für einen Remote-Build, nummeriert: 1 How to start, 2 Name, 3 Where it is, 4 ComfyUI URL, 5 Connect](https://mintcdn.com/dripart/Lhhx61EabOlTN1j6/images/desktop/usage/comfy-desktop-server-build.png?fit=max&auto=format&n=Lhhx61EabOlTN1j6&q=85&s=2b97eb96c76c5858beda31c77c209991)

  1. **How to start** : **Use an existing build**.
  2. **Name** : der Name für den Build.
  3. **Where it is** : **On a server**.
  4. **ComfyUI URL** : die Adresse des Servers.
  5. **Connect** : verbindet den Build und schließt das Dialogfeld.

So verbinden Sie:

  1. Öffnen Sie den Dialog **New build** wie unter Einen neuen Build installieren beschrieben und klicken Sie dann auf **Change**.
  2. Setzen Sie **How to start** auf **Use an existing build**.
  3. Setzen Sie **Where it is** auf **On a server**.
  4. Behalten Sie unter **Name** den vorgeschlagenen Namen bei, oder geben Sie einen eigenen ein.
  5. Geben Sie unter **ComfyUI URL** die Adresse des Servers ein. Das Feld zeigt `http://localhost:8188` als Beispiel.
  6. Klicken Sie auf **Connect**.

Der Build erscheint in der **Seitenleiste** und auf der Seite **Builds** ; außerdem kommt im Filter **Where it runs** **Remote** hinzu. Wenn die Adresse keine URL ist, erscheint im Dialog die Meldung **Enter a valid URL (e.g.`http://localhost:8188`).** Um die Adresse später zu ändern, siehe [Die URL eines Remote-Builds ändern](https://docs.comfy.org/de/installation/desktop/usage/build-management#die-url-eines-remote-builds-%C3%A4ndern).

## Einen Build starten, stoppen und neu starten

Informationen zum Starten eines Builds und zum Öffnen von ComfyUI finden Sie unter [ComfyUI öffnen](https://docs.comfy.org/de/installation/desktop/install#comfyui-%C3%B6ffnen). Ein Comfy-Cloud-Build wird auf seiner Seite mit **Open Cloud** geöffnet, ein Remote-Build mit **Open remote**.

### Mehr als einen Build ausführen

Wenn Sie auf diesem Computer einen Build starten, während ein anderer läuft oder gerade startet, öffnet Comfy Desktop den Dialog **A build is already running**. Unter **Will be stopped** listet es die Builds auf, die gestoppt würden.

**Close and start** stoppt die aufgeführten Builds und verwirft alle ungespeicherten Änderungen darin. Speichern Sie Ihre Workflows zuerst.

  * **Close and start** : stoppt die aufgeführten Builds und startet dann den von Ihnen ausgewählten.
  * **Run all** : startet den Build und lässt die anderen weiterlaufen.

Schließen Sie den Dialog, um den Start abzubrechen. Wenn Sie diesen Dialog nicht mehr sehen möchten, öffnen Sie über die **Seitenleiste** die **Einstellungen** und deaktivieren Sie unter **Einstellungen** die Option **Warn before running multiple builds**.

### Stoppen oder neu starten

Stoppen Sie einen Build, bevor Sie ihn deinstallieren. Starten Sie ihn neu, um Änderungen an seinen Startargumenten anzuwenden.

Beim Stoppen oder Neustarten eines Builds gehen ungespeicherte Änderungen in ComfyUI verloren. Speichern Sie Ihren Workflow zuerst.

So stoppen Sie einen laufenden Build:

  1. Klicken Sie auf der [Build-Seite](https://docs.comfy.org/de/installation/desktop/usage/build-management) auf **More** (**⋯**) und wählen Sie dann **Stop** aus. Sie können **Stop** auch in den Schnellaktionen auswählen.
  2. Klicken Sie in **Stop ComfyUI** auf **Stop**.

ComfyUI wird beendet, und sein Fenster schließt sich. So starten Sie einen laufenden Build neu:

  1. Wählen Sie in den Schnellaktionen **Restart** aus.
  2. Klicken Sie in **Restart ComfyUI** auf **Restart**.

Die Kachel zeigt **Starting…** und dann **Running** an. Beim Neustarten wird **A build is already running** nie geöffnet.

## Einen Build starten, wenn Comfy Desktop geöffnet wird

**Auto start** startet bei jedem Öffnen von Comfy Desktop einen Build. Jeweils nur ein Build hat **Auto start**.

  * Wählen Sie im Schnellaktionsmenü eines Builds auf diesem Computer oder eines Remote-Builds **Auto start** aus.

Die Kachel des Builds zeigt **Auto start** an. Hatte ein anderer Build **Auto start** , verliert dieser Build es. Um es zu deaktivieren, wählen Sie im selben Menü **Turn off auto start** aus. Wenn Sie Ihren ersten Build auf diesem Computer installieren und kein anderer Build **Auto start** hat, erhält der neue Build es. Wenn dieser Build beim ersten Mal nicht startet, deaktiviert Comfy Desktop sein **Auto start**.

## Builds verwalten

Die Seite eines Builds enthält für jede Art von Einstellung einen Tab. Wählen Sie den Abschnitt, den Sie benötigen:

## Einen Build verwalten

Öffnen Sie die Build-Seite, verwenden Sie das Menü **More** und aktualisieren Sie ComfyUI, PyTorch oder die URL eines Remote-Builds.

## Ordner

Wählen Sie die Modell-, Eingabe- und Ausgabeordner aus, die ein Build verwendet.

## Startargumente

Legen Sie Flags, die Richtlinie für ComfyUI Manager, das Fenster, den Port und Umgebungsvariablen fest.

## Snapshots

Speichern, wiederherstellen, exportieren und importieren Sie die ComfyUI-Version, die Custom Nodes und die Pakete eines Builds.

## Terminal

Führen Sie Befehle in der Python-Umgebung des Builds aus.

## Duplizieren oder entfernen

Kopieren Sie einen Build, vergessen Sie ihn, oder deinstallieren Sie ihn samt seinen Dateien.

## Einen Build beheben

Gehen Sie eine Installation durch, die nicht abgeschlossen wurde, einen Absturz, ein Ordnerproblem oder einen Portkonflikt.

Zuletzt geändert am 21. Dezember 2026

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/installation/desktop/usage/instance-management.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/installation/desktop/usage/instance-management)

[Überblick](https://docs.comfy.org/de/installation/desktop/usage/overview)[Build verwalten](https://docs.comfy.org/de/installation/desktop/usage/build-management)
