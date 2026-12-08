---
title: Datenschutzerklärung – Wahrly
---

# Datenschutzerklärung – Wahrly

[Nutzungsbedingungen](nutzungsbedingungen.md) · [Impressum](impressum.md) · [English](index.md)

Stand: 8. Dezember 2026

Diese Datenschutzerklärung gilt für die Android-App **Wahrly**
(Paket-ID: `com.wahrly.policies`).

## 1. Verantwortlicher

Robert Peringer  
Ittlinger Hauptstraße 17  
94315 Straubing  
Deutschland

E-Mail: FsNaviVfr@gmail.com

## 2. Überblick

Wahrly ist eine App zur Aufzeichnung von Versicherungspolicen. Was Sie
eingeben, wird in einer lokalen Datenbank auf Ihrem Gerät gespeichert.
Dokumente, die Sie zu einer erfassten Beitragszahlung hinterlegen, liegen als
Dateien im app-eigenen Speicher desselben Geräts. Es gibt kein Nutzerkonto,
keine Registrierung und keinen Server des Anbieters. Die App überträgt weder
Ihre Policendaten noch hinterlegte Dokumente an den Anbieter. Werbe-, Analyse-
oder Tracking-Dienste bindet die App nicht ein.

**Ein Teil dieser Daten kann sensibel sein.** Versicherungsart, Versicherer und
Bezeichnung eines Eintrags oder ein hinterlegtes Dokument können Rückschlüsse
auf Ihre Gesundheit zulassen, etwa bei einer Kranken- oder
Berufsunfähigkeitsversicherung.

Verbindungen nach außen gibt es in diesen Fällen: Käufe über Google Play
Billing (3.3), der Abruf von Wechselkursen, wenn eine Fremdwährung vorkommt
(3.4), Nachrichten, die Sie selbst an den Anbieter schicken (3.5), und der
Aufruf der Rechtstexte im Browser (3.6). Außerdem kann die automatische
Sicherung von Android Datenbank und Dokumente in Ihr Google-Konto sichern
(Abschnitt 5).

## 3. Welche Daten werden verarbeitet?

### 3.1 Von Ihnen eingegebene Daten

Für jede Police speichert die App in der lokalen Datenbank: Versicherer und
Bezeichnung, Beitrag, Währung, Zahlungsintervall, Hauptfälligkeit,
Versicherungsart, Erinnerungseinstellung und, sofern Sie sie angeben,
Versicherungsnummer, Kündigungsfrist in Monaten, Ablaufdatum, Zahlungsmittel,
Farbe und Symbol. Zahlungsmittel benennen Sie mit freiem Text; tragen Sie dort
keine vollständigen Konto- oder Kartennummern ein.

Die Daten dienen dazu, Ihre Einträge anzuzeigen, Auswertungen zu berechnen und
Sie vor Fälligkeit, Ablauf einer Kündigungsfrist oder Ablauf einer Police zu
erinnern.

Haken Sie eine Beitragszahlung ab oder tragen Sie eine nach, speichert die App
dazu Name, Betrag, Währung und Datum. Schalten Sie in den Einstellungen die
automatische Erfassung verstrichener Beiträge ein (standardmäßig aus), legt die
App für verstrichene Zahlungsintervalle selbst solche Einträge an, höchstens 24
je Police und Durchlauf.

**Anzeige auf dem Bildschirm:** Benachrichtigungen zeigen Bezeichnungen und
Termine Ihrer Policen, das Widget zusätzlich Beträge. Wer Ihren Startbildschirm oder
Sperrbildschirm sieht, kann sie lesen. Sie können das Widget entfernen und die
Anzeige von Benachrichtigungen in den Android-Einstellungen einschränken.

**Löschen:** Löschen Sie eine Police, werden auch ihre Beitragszahlungen und die
daran hinterlegten Dokumente von Ihrem Gerät gelöscht. Einzelne Zahlungen und
Dokumente können Sie auch gesondert löschen. Zahlungen, die Sie unter einem
freien Namen ohne Bezug zu einer Police erfasst haben, löschen Sie einzeln.

### 3.2 Von Ihnen hinterlegte Dokumente

Zu jeder erfassten Beitragszahlung können Sie bis zu zehn Dokumente
hinterlegen: ein Foto aus Ihrer Galerie, eine Datei (Foto oder PDF) aus Ihrem
Gerätespeicher oder eine neue Aufnahme. Die App legt eine eigene Kopie in ihrem
Speicher ab; Ihr Original bleibt unverändert.

Fotos werden verkleinert und neu kodiert; eingebettete Metadaten wie
Aufnahmeort oder Kameramodell werden dabei nicht übernommen, nur die
Ausrichtung wird angewendet. PDF-Dateien werden unverändert kopiert,
einschließlich ihrer Metadaten.

Für eine Aufnahme übergibt die App die Aufgabe an die Kamera-App Ihres Geräts.
Diese schreibt das Bild in eine vorübergehende Datei, die nach der Übernahme
oder beim Abbruch gelöscht wird; bleibt sie nach einer Unterbrechung zurück,
entfernt die App sie bei einem späteren Start. Ob die Kamera-App zusätzlich eine eigene Kopie
behält, entscheidet sie selbst.

Ein Dokument kann mehr enthalten als die Eingabefelder, etwa Name, Anschrift,
Vertragsnummer oder Angaben zur Gesundheit. Bitte berücksichtigen Sie das. Die
App wertet den Inhalt nicht aus.

Entfernen Sie ein Dokument, eine Zahlung oder eine Police, wird auch die
gespeicherte Kopie gelöscht. Dasselbe gilt, wenn Sie die App deinstallieren oder
ihre Daten löschen. Zur automatischen Sicherung siehe Abschnitt 5.

### 3.3 Google Play Billing

Kostenpflichtige Premium-Funktionen erwerben Sie über Google Play Billing.
Zahlungsdaten verarbeitet Google als eigenständig Verantwortlicher; der Anbieter
erhält sie nicht. Um Premium freizuschalten, fragt die App Ihren Kaufstatus bei
Google Play ab. Er wird nicht an einen Server des Anbieters übermittelt. Die
eingebundene Abrechnungsbibliothek von Google kann dabei technische Daten zu
Ablauf und Fehlern an Google senden; Policendaten gehören nicht dazu. Siehe die
[Datenschutzerklärung von Google](https://policies.google.com/privacy).

### 3.4 Wechselkurse

Hat mindestens eine Police oder Zahlung eine andere Währung als die eingestellte
Anzeigewährung, ruft die App Wechselkurse der Europäischen Zentralbank über die
Frankfurter API ab (`api.frankfurter.dev`), beim Öffnen der App, bei Änderungen
und beim Aktualisieren des Widgets, nach einem erfolgreichen Abruf frühestens wieder
nach 24 Stunden; schlägt einer fehl, versucht sie es erneut. Kommt keine
Fremdwährung vor, findet kein Abruf statt. Die Anfrage enthält keine Ihrer
Eingaben. Wie bei jeder Netzwerkanfrage sehen der Betreiber und sein
Dienstleister (Cloudflare) Ihre IP-Adresse; wie lange sie dort gespeichert wird,
bestimmen diese selbst.

### 3.5 Feedback und Kontakt per E-Mail

Der Bildschirm „Feedback“ öffnet Ihre E-Mail-App mit vorausgefüllter Nachricht.
Versendet wird erst, wenn Sie selbst auf Senden tippen. Der Anbieter erhält dann
Ihre E-Mail-Adresse, den angezeigten Namen und den Inhalt und verwendet sie nur,
um Ihr Anliegen zu bearbeiten. Das Postfach liegt bei Gmail (Google). Die
Nachrichten werden gelöscht, sobald Ihr Anliegen erledigt ist und keine
gesetzlichen Aufbewahrungspflichten entgegenstehen. Bitte schicken Sie keine
Gesundheitsdaten oder Versicherungsunterlagen mit.

### 3.6 Aufruf der Rechtstexte

Datenschutzerklärung, Nutzungsbedingungen und Impressum liegen bei GitHub Pages.
Öffnen Sie sie, verarbeitet GitHub technische Zugriffsdaten wie Ihre IP-Adresse.
Siehe die
[Datenschutzerklärung von GitHub](https://docs.github.com/site-policy/privacy-policies/github-general-privacy-statement).

## 4. Berechtigungen und Netzzugriff

| Berechtigung | Zweck |
|---|---|
| Benachrichtigungen (`POST_NOTIFICATIONS`) | Erinnerungen anzeigen. Ab Android 13 fragt das System nach Ihrer Zustimmung. |
| Internet (`INTERNET`) | Google Play Billing und Wechselkurse. |
| Netzwerkstatus (`ACCESS_NETWORK_STATE`) | Von eingebundenen Android- und Google-Bibliotheken genutzt. |
| Abrechnung (`com.android.vending.BILLING`) | Käufe über Google Play. |
| Start nach Neustart (`RECEIVE_BOOT_COMPLETED`) | Geplante Erinnerungen nach einem Neustart wiederherstellen. |
| Gerät wach halten (`WAKE_LOCK`), Vordergrunddienst (`FOREGROUND_SERVICE`) | Von der Android-Bibliothek für Hintergrundaufgaben benötigt. |

Die App fordert keinen Zugriff auf Kontakte, Standort, Kamera, Mikrofon oder
Ihre Mediensammlung an. Dateien wählen Sie über die Auswahl des Android-Systems,
die der App nur die ausgewählte Datei freigibt.

## 5. Dienste Dritter und automatische Sicherung

Beteiligt sind Google (Play Billing, E-Mail-Postfach, Sicherung), die
Frankfurter API mit Cloudflare (Wechselkurse) und GitHub (Rechtstexte).

Ist die automatische Sicherung von Android aktiviert, sichert das Betriebssystem
die Datenbank der App und die hinterlegten Dokumente in Ihrem Google-Konto; auch
die Geräteübertragung beim Gerätewechsel umfasst sie. Der Anbieter hat darauf
keinen Zugriff. Die Cloud-Sicherung ist je App auf etwa 25 MB begrenzt; wird
das überschritten, sichert Android die App nicht. Sie können die Sicherung in den Android-Einstellungen
abschalten. Näheres in der Dokumentation zur
[automatischen Sicherung](https://developer.android.com/identity/data/autobackup).

**Übermittlung in Länder außerhalb der EU:** Bei den genannten Diensten können
Daten in die USA gelangen. Google, Cloudflare und GitHub stützen sich dafür auf
das EU-US Data Privacy Framework beziehungsweise auf
EU-Standardvertragsklauseln.

## 6. Speicherdauer und Weitergabe

Policendaten und Dokumente bleiben auf Ihrem Gerät, bis Sie sie löschen, die
App-Daten entfernen oder die App deinstallieren. Eine Sicherung in Ihrem
Google-Konto kann darüber hinaus bestehen, bis Sie sie dort löschen. Der
Anbieter erhält diese Daten nicht und gibt sie nicht weiter.

## 7. Ihre Rechte

Sie haben nach der DSGVO das Recht auf Auskunft (Art. 15), Berichtigung
(Art. 16), Löschung (Art. 17), Einschränkung der Verarbeitung (Art. 18),
Datenübertragbarkeit (Art. 20) und Widerspruch gegen Verarbeitungen auf
Grundlage berechtigter Interessen (Art. 21), jeweils soweit die Voraussetzungen
vorliegen.

**Widerspruchsrecht:** Gegen Verarbeitungen auf Grundlage von Art. 6 Abs. 1
lit. f DSGVO können Sie aus Gründen, die sich aus Ihrer besonderen Situation
ergeben, jederzeit Widerspruch einlegen.

Ihre Daten in der App können Sie selbst einsehen, ändern und löschen.
Für alles Weitere wenden Sie sich an die Adresse in Abschnitt 10.

Sie können sich bei einer Datenschutz-Aufsichtsbehörde beschweren, für den
Anbieter zuständig ist das Bayerische Landesamt für Datenschutzaufsicht,
Promenade 18, 91522 Ansbach.

## 8. Rechtsgrundlagen

- **Daten in der App (3.1, 3.2):** Sie werden ausschließlich auf Ihrem Gerät
  unter Ihrer Kontrolle gespeichert. Der Anbieter hat keinen Zugriff darauf und
  verarbeitet sie nicht selbst. Das gilt auch für Angaben, die Rückschlüsse auf
  Ihre Gesundheit zulassen.
- **Wechselkurse (3.4) und Rechtstexte (3.6):** Art. 6 Abs. 1 lit. f DSGVO,
  berechtigtes Interesse an einer Währungsumrechnung ohne eigenen Server und an
  der Bereitstellung der Pflichtangaben.
- **E-Mails (3.5):** Art. 6 Abs. 1 lit. b DSGVO, soweit es um Ihren Vertrag
  geht, sonst Art. 6 Abs. 1 lit. f DSGVO (Beantwortung Ihrer Anfrage).
- **Käufe (3.3):** Art. 6 Abs. 1 lit. b DSGVO; für die Zahlungsabwicklung ist
  Google selbst verantwortlich.

## 9. Änderungen dieser Datenschutzerklärung

Diese Datenschutzerklärung kann bei Bedarf angepasst werden, etwa wenn
sich der Funktionsumfang der App oder die rechtlichen Anforderungen
ändern. Die jeweils aktuelle Fassung ist stets über den Link in der App
und im Play-Store-Eintrag abrufbar.

## 10. Kontakt

Bei Fragen zum Datenschutz wenden Sie sich bitte an:
FsNaviVfr@gmail.com

## 11. Marken

Wahrly nennt keine Versicherer. Die Schnellauswahl beim Anlegen einer Police
benennt Versicherungsarten — Haftpflicht, Hausrat, KFZ und so weiter — und nie
ein Unternehmen. Den Namen des Versicherers tragen Sie selbst in ein freies
Textfeld ein; was Sie dort eingeben, ist Ihr eigener Text und bleibt auf Ihrem
Gerät.

Marken, die auf einem von Ihnen hinterlegten Dokument erscheinen, sind Eigentum
ihrer jeweiligen Inhaber. Die App liest, analysiert und interpretiert den Inhalt
eines Dokuments nicht.
