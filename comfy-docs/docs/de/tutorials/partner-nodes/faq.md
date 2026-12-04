---
url: https://docs.comfy.org/de/tutorials/partner-nodes/faq/
title: H\u00e4ufig gestellte Fragen zu Partner-Nodes - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:45.499940+00:00
---

# Häufig gestellte Fragen zu Partner-Nodes - ComfyUI

> Source: https://docs.comfy.org/de/tutorials/partner-nodes/faq/

Partner-Nodes

# Häufig gestellte Fragen zu Partner-Nodes

Seite kopierenSeite kopieren

Antworten zu ComfyUI Partner-Nodes: Credits und Abrechnung, Anmeldung, Inhaltsmoderation und Kontolöschung.

Seite kopierenSeite kopieren

Dieser Artikel beantwortet häufige Fragen zur Verwendung von Partner-Nodes.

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

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/tutorials/partner-nodes/faq.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/tutorials/partner-nodes/faq)

[Parallelitätslimits](https://docs.comfy.org/de/tutorials/partner-nodes/concurrency-limits)[Datenspeicherung](https://docs.comfy.org/de/tutorials/partner-nodes/data-retention)
