---
url: https://docs.comfy.org/de/tutorials/partner-nodes/overview/
title: Partner-Nodes - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:49.892124+00:00
---

# Partner-Nodes - ComfyUI

> Source: https://docs.comfy.org/de/tutorials/partner-nodes/overview/

## Auf dieser Seite

Nach oben

  * Was sind Partner-Nodes?
  * Voraussetzungen für die Verwendung von Partner-Nodes
    * 1\. Anforderungen an die ComfyUI-Version
    * 2\. Anforderungen an Konto und Credits
    * 3\. Anforderungen an die Netzwerkumgebung
    * 4\. Verwenden der entsprechenden Nodes
  * Auf nicht gelisteten Websites mit dem API-Schlüssel des ComfyUI-Kontos anmelden
  * Partner-Nodes für kostenpflichtige Modelle mit der ComfyUI Account API Key Integration aufrufen
  * Vorteile von Partner-Nodes
  * Preise
  * Modellanbieter
  * Über Open Source und Opt-in
  * Partner-Nodes vollständig deaktivieren
  * Anwendungsfälle
  * Häufig gestellte Fragen



Partner-Nodes

# Partner-Nodes

Seite kopierenSeite kopieren

Partner-Nodes rufen Closed-Source-Modelle wie OpenAI, Kling und Luma per API-Request in ComfyUI auf: Funktionsweise, Credits und Nutzung.

Seite kopierenSeite kopieren

Partner-Nodes sind die neue Möglichkeit von ComfyUI, Closed-Source-Modelle über API-Anfragen aufzurufen. Sie bieten ComfyUI-Nutzern Zugriff auf externe, hochmoderne KI-Modelle, ohne dass eine komplexe Einrichtung von API-Schlüsseln erforderlich ist.

## Was sind Partner-Nodes?

Partner-Nodes sind eine Reihe spezieller Nodes, die eine Verbindung zu externen API-Diensten herstellen. So können Sie Closed-Source-Modelle oder von Drittanbietern gehostete KI-Modelle direkt in Ihren ComfyUI-Workflows verwenden. Diese Nodes sind darauf ausgelegt, die Funktionen externer Modelle nahtlos zu integrieren und dabei die Open-Source-Natur des ComfyUI-Kerns zu wahren.

## Voraussetzungen für die Verwendung von Partner-Nodes

Um Partner-Nodes verwenden zu können, müssen die folgenden Anforderungen erfüllt sein:

### 1\. Anforderungen an die ComfyUI-Version

Bitte aktualisieren Sie Ihr ComfyUI auf die neueste Version, da wir künftig weitere API-Unterstützung hinzufügen werden und die entsprechenden Nodes aktualisiert werden. Halten Sie Ihr ComfyUI daher bitte aktuell.

Bitte beachten Sie den Unterschied zwischen Nightly- und Release-Versionen. Wir empfehlen die Verwendung der `nightly`-Version (dem neuesten Code-Commit), da die Release-Version möglicherweise nicht zeitnah aktualisiert wird. Dies bezieht sich auf die Entwicklungsversion und die stabile Version. Da wir uns noch in einer schnellen Iteration befinden, ist dieses Dokument möglicherweise nicht immer aktuell. Achten Sie daher bitte auf die Versionsunterschiede.

### 2\. Anforderungen an Konto und Credits

Sie müssen in Ihrem ComfyUI mit einem [Comfy-Konto](https://docs.comfy.org/de/interface/user) angemeldet sein und ein Guthaben von mehr als 0 [Credits](https://docs.comfy.org/de/interface/credits) haben. Melden Sie sich über `Settings` -> `User` an: ![ComfyUI User Interface](https://mintcdn.com/dripart/kl0baiKht4v1pyjS/images/interface/setting/user.jpg?fit=max&auto=format&n=kl0baiKht4v1pyjS&q=85&s=4aacfc636460e073d16ef1fdaccb0888) Gehen Sie zu `Settings` -> `Credits`, um Credits zu kaufen. ![Credits Interface](https://mintcdn.com/dripart/svxMC8DHZXobTT5E/images/interface/setting/purchase-1.jpg?fit=max&auto=format&n=svxMC8DHZXobTT5E&q=85&s=d4371030bb5549d08feb37abd8ae19fb) Bitte lesen Sie die entsprechende Dokumentation zu Konto und Credits, um diese Voraussetzung zu erfüllen:

  * [Comfy-Konto](https://docs.comfy.org/de/interface/user): Suchen Sie im Einstellungsmenü den Abschnitt `User`, um sich anzumelden.
  * [Credits](https://docs.comfy.org/de/interface/credits): Nach der Anmeldung zeigt die Einstellungsoberfläche ein Credits-Menü an, in dem Sie Credits kaufen können. Wir verwenden ein Prepaid-System, sodass keine unerwarteten Kosten entstehen.



### 3\. Anforderungen an die Netzwerkumgebung

Der API-Zugriff setzt voraus, dass Ihre aktuellen Anfragen über eine sichere Netzwerkumgebung erfolgen. Die aktuellen Anforderungen für den API-Zugriff lauten wie folgt:

  * Das lokale Netzwerk erlaubt den Zugriff nur von `127.0.0.1` oder `localhost`, und Sie können die Anmeldefunktion direkt verwenden.
  * Wenn Sie über ein lokales Netzwerk oder eine Website zugreifen, die nicht auf der Whitelist steht, melden Sie sich bitte mit einem API-Schlüssel an. Siehe [Mit einem API-Schlüssel anmelden](https://docs.comfy.org/de/interface/user#logging-in-with-an-api-key).
  * Sie sollten auf unseren API-Dienst normal zugreifen können (in einigen Regionen benötigen Sie möglicherweise einen Proxy-Dienst).
  * Der Zugriff sollte in einer `https`-Umgebung erfolgen, um die Sicherheit der Anfragen zu gewährleisten.



Der Zugriff in einem unsicheren Kontext birgt erhebliche Risiken und kann die folgenden Folgen haben:

  1. Die Authentifizierung kann gestohlen werden, was zur Offenlegung Ihrer Kontoinformationen führt.
  2. Ihr Konto kann böswillig verwendet werden, was zu finanziellen Verlusten führt.

Auch wenn wir diese Einschränkung künftig aufheben, raten wir aufgrund der hohen Risiken dringend davon ab, über unsichere Netzwerkanfragen auf API-Dienste zuzugreifen.

### 4\. Verwenden der entsprechenden Nodes

**Zum Workflow hinzufügen** : Fügen Sie den Partner-Node wie andere Nodes zu Ihrem Workflow hinzu. **Ausführen** : Legen Sie die Parameter fest und führen Sie dann den Workflow aus. ![Partner Nodes](https://mintcdn.com/dripart/iA0B1fSEOunjmr8W/images/tutorial/api_nodes/sidebar.jpg?fit=max&auto=format&n=iA0B1fSEOunjmr8W&q=85&s=5adc8f697864ac7d890722dddbb8260c)

## Auf nicht gelisteten Websites mit dem API-Schlüssel des ComfyUI-Kontos anmelden

Derzeit haben wir eine Positivliste eingerichtet, um die Websites einzuschränken, auf denen Sie sich bei Ihrem ComfyUI-Konto anmelden können. Wenn Sie sich auf bestimmten Websites außerhalb der Positivliste bei Ihrem ComfyUI-Konto anmelden müssen, lesen Sie im Abschnitt zur Kontoverwaltung nach, wie Sie sich mit einem API-Schlüssel anmelden. In diesem Fall muss die entsprechende Website nicht auf unserer Positivliste stehen.

## Kontoverwaltung

Erfahren Sie, wie Sie sich mit dem API-Schlüssel des ComfyUI-Kontos anmelden

![Anmeldung mit Comfy API-Schlüssel auswählen](https://mintcdn.com/dripart/NmGUk_QSXQXRVtZP/images/interface/setting/user/user-login-api-1.jpg?fit=max&auto=format&n=NmGUk_QSXQXRVtZP&q=85&s=bdb8d99a4bd52a6cc1de1b3453e8cfda)

## Partner-Nodes für kostenpflichtige Modelle mit der ComfyUI Account API Key Integration aufrufen

Derzeit unterstützen wir den Zugriff auf unsere Dienste über die ComfyUI API Key Integration, um Partner-Nodes für kostenpflichtige Modelle aufzurufen. Wie Sie die API Key Integration zum Aufrufen von Partner-Nodes für kostenpflichtige Modelle verwenden, lesen Sie im Abschnitt API Key Integration.

**Wichtig:** Der hier besprochene API-Schlüssel ist Ihr **ComfyUI Account API Key** (für den Zugriff auf kostenpflichtige Partner-Nodes in Workflows). Er ist **NICHT** mit dem **Registry Publishing API Key** identisch, den Entwickler verwenden, um Custom Nodes in der Registry zu veröffentlichen. Wenn Sie Custom Nodes veröffentlichen möchten, lesen Sie [Nodes veröffentlichen](https://docs.comfy.org/de/registry/publishing).

## API Key Integration

Im Abschnitt API Key Integration erfahren Sie, wie Sie die API Key Integration zum Aufrufen von Partner-Nodes für kostenpflichtige Modelle verwenden.

## Vorteile von Partner-Nodes

Partner-Nodes bieten ComfyUI-Nutzern mehrere wichtige Vorteile:

  * **Zugang zu Closed-Source-Modellen** : Nutzen Sie modernste KI-Modelle, ohne sie selbst bereitstellen zu müssen
  * **Nahtlose Integration** : Partner-Nodes sind vollständig mit anderen ComfyUI-Nodes kompatibel und lassen sich zu komplexen Workflows kombinieren
  * **Vereinfachte Nutzung** : Sie müssen keine API-Schlüssel verwalten und sich nicht mit komplexen API-Anfragen befassen
  * **Kontrollierte Kosten** : Das Prepaid-System gewährleistet volle Kontrolle über Ihre Ausgaben ohne unerwartete Belastungen



## Preise

## Preise für Partner-Nodes

Die Preise für den jeweiligen Partner finden Sie auf der Preisseite.

## Modellanbieter

## Modellanbieter

Sehen Sie den Verifizierungsstatus, die kommerzielle Lizenzierung und die Datenresidenz der Modellanbieter hinter den Partner-Nodes

## Über Open Source und Opt-in

Wichtig zu wissen: **Partner-Nodes sind vollständig optional**. ComfyUI bleibt für lokale Nutzer immer vollständig Open Source und kostenlos. Partner-Nodes sind als „Opt-in“-Funktion gedacht und bieten Komfort für alle, die Zugriff auf externe SOTA-Modelle (State of the Art) wünschen.

## Partner-Nodes vollständig deaktivieren

Sie können das Startargument `--disable-partner-nodes` hinzufügen, um alle Partner-Nodes in ComfyUI zu deaktivieren. Verwenden Sie stattdessen `--offline`, wenn Sie zusätzlich verhindern möchten, dass das Frontend mit dem Internet kommuniziert. **Für die manuelle Installation:**
    
    
    python main.py --disable-partner-nodes
    

**Für Portable-Nutzer (Windows):** Aktualisieren Sie Ihre `run_xxx.bat`-Datei:
    
    
    .\python_embeded\python.exe -s ComfyUI\main.py --listen --windows-standalone-build --disable-partner-nodes
    pause
    

## Anwendungsfälle

Eine leistungsstarke Anwendung von Partner-Nodes ist die Kombination der Ausgabe externer Modelle mit lokalen Nodes. Zum Beispiel:

  * GPT-Image-1 zum Generieren eines Basisbildes verwenden und dieses anschließend mit einem lokalen `wan`-Node in ein Video umwandeln
  * Extern generierte Bilder mit lokalen Nodes für Upscaling oder Stilübertragung kombinieren
  * Hybride Workflows erstellen, die die Vorteile von Closed-Source- und Open-Source-Modellen nutzen

Diese Flexibilität macht ComfyUI zu einer wahrhaft universellen Schnittstelle für generative KI, die verschiedene KI-Fähigkeiten in einem einheitlichen Workflow integriert und mehr Möglichkeiten eröffnet.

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

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/tutorials/partner-nodes/overview.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/tutorials/partner-nodes/overview)

[Übersicht](https://docs.comfy.org/de/cloud-nodes/overview)[Preise](https://docs.comfy.org/de/tutorials/partner-nodes/pricing)
