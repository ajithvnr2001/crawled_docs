---
url: https://docs.comfy.org/de/cloud/enterprise/sso/
title: Enterprise-Single-Sign-on einrichten - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-12T00:16:24.566594+00:00
---

# Enterprise-Single-Sign-on einrichten - ComfyUI

> Source: https://docs.comfy.org/de/cloud/enterprise/sso/

## Auf dieser Seite

Nach oben

  * Workspace vorbereiten
  * Domain verifizieren und Anbieter verbinden
  * Einen Inhaber und ein Mitglied testen
  * Zu erforderlichem SSO wechseln
  * Probleme bei der Anmeldung beheben



Teams

# Enterprise-Single-Sign-on einrichten

Seite kopierenSeite kopieren

E-Mail-Domain bestätigen, Identitätsanbieter verbinden und Workspace-Zugriff testen, bevor Sie SSO für Ihr Team verpflichtend machen.

Seite kopierenSeite kopieren

Single Sign-On ist nur in Enterprise-Plänen verfügbar.

## Braucht Ihr Team Single Sign-On?

Sprechen Sie mit dem Comfy-Enterprise-Team über einen Enterprise-Plan mit Single Sign-On für Ihre Unternehmensdomain.

Enterprise kontaktieren

Single Sign-on (SSO) ermöglicht es Ihren Mitarbeitenden, sich mit ihrem Firmenkonto bei Comfy Cloud anzumelden und direkt in Ihrem Enterprise-Workspace zu landen. Ihr IT-Administrator konfiguriert den Identitätsanbieter und das DNS. Ihr Comfy-Account-Team verbindet die verifizierte Domain mit dem Workspace und plant die Einführung gemeinsam mit Ihnen.

## Workspace vorbereiten

Senden Sie die folgenden Angaben an Ihren Ansprechpartner für Ihr Comfy-Konto:

  * Der Name Ihres vertraglich vereinbarten Workspace und die E-Mail-Adresse eines Workspace-Inhabers auf Ihrer Unternehmensdomäne.
  * Die E-Mail-Domänen, die Sie verbinden möchten, Ihren Identitätsanbieter (z. B. Microsoft Entra ID, Okta oder Google Workspace) und die Person, die ihn konfigurieren kann. Geben Sie an, wer DNS-Einträge veröffentlichen kann, falls jemand anderes für DNS zuständig ist.
  * Die Gruppe in Ihrem Identitätsanbieter, deren Mitglieder Workspace-Inhaber sein sollen. Halten Sie die Gruppen-ID bereit.
  * Alle gemeinsam genutzten Anmeldungen auf diesen Domänen sowie die Skripte, API-Schlüssel oder Dienste, die davon abhängen. Geben Sie Ihre erwartete Mitarbeiterzahl an, damit Comfy die Sitzplatzkapazität prüfen kann.



## Domain verifizieren und Anbieter verbinden

  1. Öffnen Sie die Einladung zur Einrichtung, die WorkOS, der SSO-Anbieter von Comfy, per E-Mail an Ihren IT-Kontakt sendet. Wenn sie an die falsche Person gegangen ist, fragen Sie Ihren Comfy-Kontakt nach einer neuen Einladung.
  2. Kopieren Sie im Schritt zur Domain-Verifizierung den Namen und den Wert des TXT-Eintrags, die im Portal angezeigt werden. Fügen Sie diesen TXT-Eintrag dem DNS Ihrer Domain hinzu, kehren Sie zum Portal zurück und wählen Sie **Verify**. Lassen Sie den Eintrag bestehen. Wiederholen Sie dies für jede Domain, die Sie verbinden.
  3. Folgen Sie den Anweisungen im Portal für Ihren Identitätsanbieter. Weisen Sie die Comfy-Anwendung den Personen zu, die die Anmeldung testen werden.
  4. Konfigurieren Sie Ihren Anbieter so, dass er einen Gruppen-Claim sendet. Ordnen Sie im WorkOS-Setup die Gruppen-ID Ihrer Workspace-Inhaber **Admin** zu. In Comfy erscheint diese Rolle als **Owner**. Andere zugewiesene Benutzer treten als Mitglieder bei.
  5. Führen Sie die Testanmeldung des Portals aus. Teilen Sie Ihrem Comfy-Kontakt mit, welche Domain Sie verifiziert haben und ob der Test erfolgreich war, damit er den Soft Launch für den vereinbarten Workspace aktivieren kann.



Wenn Ihre Entra-Lizenz nur die individuelle Zuweisung von Personen unterstützt, weisen Sie die Testbenutzer der App zu und konfigurieren Sie einen **Security groups** -Claim mit **Group ID** als Quelle.

## Einen Inhaber und ein Mitglied testen

Während des Soft Launch können Mitarbeitende die Firmenanmeldung ausprobieren, während ihre bestehenden Anmeldemethoden weiterhin funktionieren. Sobald Comfy bestätigt, dass der Soft Launch aktiviert ist, testen Sie mit einem Konto in Ihrer zugeordneten Admin-Gruppe und einem Konto außerhalb davon.

  1. Öffnen Sie in einem Browser Comfy Cloud und wählen Sie **Mit SSO fortfahren**. Geben Sie die geschäftliche E-Mail-Adresse des Testbenutzers ein und schließen Sie die Anmeldung beim Identitätsanbieter ab.
  2. Öffnen Sie das Profil-Menü. Bestätigen Sie, dass der erwartete Enterprise-Workspace ausgewählt ist. Prüfen Sie, dass der Benutzer aus der Admin-Gruppe **Inhaber** und der andere Benutzer **Mitglied** anzeigt.
  3. Wenn beide Benutzer als Mitglieder erscheinen, prüfen Sie die Gruppen-ID und das Rollen-Mapping gemeinsam mit Ihrem Comfy-Ansprechpartner erneut. Nach der Korrektur des Mappings melden Sie sich ab und wieder an, um erneut zu testen.



![Der Enterprise-Workspace im Comfy-Profil-Menü mit Inhaber links und Mitglied rechts.](https://mintcdn.com/dripart/XQS_FOJ8m-AffFhP/images/cloud/enterprise/profile-menu-roles.png?fit=max&auto=format&n=XQS_FOJ8m-AffFhP&q=85&s=1d07d0b10bd188a24b7ff3ec5ff06e9a)

Der Workspace-Name wird über dem Tarif und der Rolle angezeigt. Diese beiden Beispiele aus dem Comfy-Design zeigen die Rollen, die Sie nach einer Testanmeldung prüfen sollten.

## Zu erforderlichem SSO wechseln

Stimmen Sie mit Ihrem Comfy-Ansprechpartner einen Umstellungstermin ab. Bestätigen Sie vor diesem Datum, dass Ihre Testbenutzer die richtigen Rollen haben, und arbeiten Sie mit Comfy zusammen, um gemeinsam genutzte Anmeldungen und die davon abhängigen Dienste zu verschieben oder anderweitig zu klären. Informieren Sie die Mitarbeitenden darüber, wann die Änderung erfolgt. Wenn Comfy Ihre verifizierte Domain auf erforderliches SSO umstellt, werden die Mitarbeitenden dieser Domain einmalig abgemeldet. Ihre nächste Anmeldung erfolgt über Ihren Identitätsanbieter. Ist der Anbieter nicht verfügbar, können sie sich erst wieder bei Comfy anmelden, wenn der Zugriff wiederhergestellt ist. Falls die Umstellung den Zugriff unerwartet blockiert, wenden Sie sich an Ihr Comfy-Accountteam, um eine Rückkehr zum Soft Launch abzustimmen.

## Probleme bei der Anmeldung beheben

  * **Das Portal zeigt weiterhin eine nicht verifizierte Domain an.** Prüfen Sie, ob der TXT-Eintrag im DNS mit dem Namen und dem Wert übereinstimmt, den das Portal für genau diese Domain angegeben hat. Kehren Sie zum Portal zurück und verifizieren Sie erneut.
  * **Ein Benutzer sieht eine Meldung zum Sitzplatzlimit.** Bitten Sie den Inhaber Ihres Workspace, die verfügbaren Plätze und ausstehenden Einladungen zu prüfen, und kontaktieren Sie Comfy, wenn Sie mehr Kapazität benötigen.
  * **Ein SSO-Benutzer kann einen Einladungslink zu einem Workspace nicht annehmen.** Bitten Sie Ihren Workspace-Administrator, die Person direkt hinzuzufügen.
  * **Ein Mitarbeiter muss sich von Desktop aus anmelden.** Verwenden Sie für SSO Comfy Cloud im Browser. Informationen zur aktuellen Client-Unterstützung finden Sie im [Anmeldeleitfaden für Mitarbeiter](https://docs.comfy.org/de/account/login#mit-single-sign-on-sso-anmelden).



War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/cloud/enterprise/sso.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/cloud/enterprise/sso)

[Übersicht](https://docs.comfy.org/de/cloud/enterprise/overview)[Budgets und Warnungen](https://docs.comfy.org/de/cloud/enterprise/budgets)
