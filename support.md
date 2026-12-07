---
title: SYNQ Support
---

# SYNQ Support

SYNQ ist ein Wellness-Coach für das iPhone von der Flexcon IT GmbH & Co. KG. Auf dieser Seite findest du Hilfe zur App und eine Anleitung für Administratorinnen und Administratoren, die die Anmeldung mit Microsoft Entra ID für ihre Organisation freigeben.

Stand: 06.12.2026

## Kontakt

Flexcon IT GmbH & Co. KG
Katzbergstr. 1A, 40764 Langenfeld
Telefon: 0214 870884-0
E-Mail: info@flexcon-it.de

Bitte nenne in deiner Nachricht die App-Version (Profil › ganz unten) und, wenn möglich, einen Screenshot. Schicke keine Passwörter und keine Gesundheitsdaten.

## Häufige Fragen

**Brauche ich ein Konto?**
Nein. SYNQ funktioniert vollständig ohne Konto. Die Anmeldung mit Apple oder mit einem Microsoft-Firmenkonto ist freiwillig und nötig, wenn du später Teams nutzen willst.

**Welche Daten landen auf dem Server?**
Nur dein Profil: Name, E-Mail-Adresse oder Weiterleitungsadresse, Punkte (XP) und Streak. Werte aus Apple Health, Standort, Fotos und Essensdaten bleiben auf deinem Gerät. Details stehen in der [Datenschutzerklärung](https://appsascha.github.io/FlexSYNQ-Datenschutz/datenschutz).

**Wie lösche ich mein Konto?**
In der App unter Profil › „Konto auf dem Server löschen“. Das entfernt dein Profil und alle zugehörigen Daten vom Server. Deine Daten auf dem Gerät bleiben erhalten. Wenn du die App nicht mehr hast, schreibe uns über die Kontaktdaten oben.

**Warum fragt SYNQ nach Zugriff auf Apple Health?**
Aus Schlaf, Bewegung und Erholungswerten berechnet die App deinen Tageswert (Akku) und Vorschläge. Es wird nur gelesen, nichts geschrieben, und nichts verlässt dein Gerät. Du kannst jede Datenart einzeln in den iOS-Einstellungen freigeben oder entziehen (Gesundheit › Datenzugriff & Geräte).

**Ist SYNQ ein Medizinprodukt?**
Nein. SYNQ ist eine Wellness-App. Sie stellt keine Diagnosen, gibt keine Gesundheitswarnungen und ersetzt keine ärztliche Beratung.

## Anmeldung mit Microsoft Entra ID: Anleitung für Administratoren

### Worum es geht

Mitarbeitende können sich in SYNQ mit ihrem Microsoft-Firmenkonto anmelden. Ihre Organisation muss dafür **keine eigene App registrieren**. Flexcon betreibt eine einzige mehrmandantenfähige Anwendung („Flex SYNQ“). Sie erteilen dieser Anwendung in Ihrem Verzeichnis **einmalig die Zustimmung** und entscheiden bei Bedarf, wer sie nutzen darf.

### Was SYNQ von Microsoft erhält

- Name, E-Mail-Adresse, Objekt-ID des Benutzers und Mandanten-ID, nur zum Anmelden.
- Registrierte Berechtigung (delegiert): **User.Read** („Anmelden und Benutzerprofil lesen“) sowie die Standard-Anmeldeberechtigungen `openid`, `profile` und `email`.
- SYNQ fragt **keine** Berechtigungen für E-Mails, Kalender, Dateien, Teams-Nachrichten oder das Verzeichnis an und liest keine Daten Ihrer Organisation außer dem Profil der anmeldenden Person.

### Schritt 1: Zustimmung erteilen

Sie benötigen eine der Rollen **Globaler Administrator**, **Anwendungsadministrator** oder **Cloudanwendungsadministrator**.

Öffnen Sie diese Adresse in einem Browser und melden Sie sich als Administrator an. Ersetzen Sie `IHRE-MANDANTEN-ID` durch die Verzeichnis-ID Ihres Mandanten (Entra Admin Center › Übersicht) oder durch Ihre verifizierte Domain, zum Beispiel `firma.de`:

```
https://login.microsoftonline.com/IHRE-MANDANTEN-ID/adminconsent?client_id=659856f7-0a33-4452-b132-374ef69c043a
```

Prüfen Sie die angezeigten Berechtigungen und wählen Sie **Akzeptieren**. Danach öffnet sich eine Seite von SYNQ mit einer Fehlermeldung. Das ist erwartet: Die Zustimmung ist trotzdem erteilt.

Alternativ meldet sich ein Administrator einmal in der App mit „Mit Microsoft anmelden“ an und setzt im Dialog den Haken **„Im Namen Ihrer Organisation zustimmen“**.

### Schritt 2: Prüfen

Im Entra Admin Center unter **Unternehmensanwendungen** erscheint nun **Flex SYNQ**. Unter **Berechtigungen** sehen Sie die erteilte Zustimmung.

### Schritt 3 (optional): Zugriff auf bestimmte Personen beschränken

1. Unternehmensanwendungen › **Flex SYNQ** › **Eigenschaften**.
2. **Zuweisung erforderlich?** auf **Ja** stellen und speichern.
3. Unter **Benutzer und Gruppen** die erlaubten Personen oder Gruppen hinzufügen.

Wichtig: Danach können sich nur zugewiesene Personen anmelden. Alle anderen sehen den Fehler AADSTS50105.

Bedingter Zugriff, Multifaktor-Authentifizierung und Ihre übrigen Richtlinien gelten wie bei anderen Anwendungen.

### Schritt 4: Das Firmenteam entsteht automatisch

Sie müssen dafür nichts einrichten. Meldet sich die erste Person Ihrer Organisation mit Microsoft an, legt SYNQ für Ihr Verzeichnis ein **Firmenteam** an. Der Name ist die E-Mail-Domain dieser Person, zum Beispiel `firma.de`. Jede weitere Person, die sich erstmals anmeldet, wird in dieses Team aufgenommen. Die Zuordnung erfolgt über die **Verzeichnis-ID (Mandanten-ID)** aus dem von Microsoft signierten Anmelde-Token, nicht über die E-Mail-Adresse. Das Team sehen nur Personen Ihres eigenen Verzeichnisses.

Im Team sehen alle Mitglieder Anzeigename, Punkte, Streak und die Chat-Nachrichten. Gesundheitsdaten werden nie geteilt.

- **Team umbenennen oder kein Firmenteam wünschen:** Schreiben Sie uns (siehe Kontakt). Wir benennen es um oder schalten die automatische Aufnahme für Ihr Verzeichnis ab.
- **Nur bestimmte Personen zulassen:** Setzen Sie in Schritt 3 „Zuweisung erforderlich“ auf „Ja“. Dann können sich nur zugewiesene Personen anmelden und damit ins Team kommen.

### Zugriff wieder entziehen

- **Anmeldung sperren:** Unternehmensanwendungen › Flex SYNQ › Eigenschaften › **Für Benutzer zur Anmeldung aktiviert** auf **Nein**.
- **Anwendung entfernen:** Unternehmensanwendungen › Flex SYNQ › Eigenschaften › **Löschen**. Die Zustimmung ist damit zurückgenommen.
- **Daten in SYNQ löschen:** Nutzerinnen und Nutzer löschen ihr Konto selbst in der App. Für alle Konten Ihrer Organisation wenden Sie sich an uns.

### Voraussetzung bei den Benutzerkonten

Beim Anmelden verlangt SYNQ eine E-Mail-Adresse. Entra liefert sie nur, wenn im Benutzerprofil das Feld **E-Mail** gefüllt ist (Entra Admin Center › Benutzer › Eigenschaften › Kontaktinformationen). Der Anmeldename allein genügt nicht. Konten ohne E-Mail-Feld können sich nicht anmelden.

### Fehlermeldungen

| Meldung | Bedeutung und Lösung |
|---|---|
| AADSTS65001 | Es fehlt die Zustimmung. Schritt 1 durchführen. |
| AADSTS90094 | Ein Administrator muss zustimmen. Schritt 1 durchführen. |
| AADSTS700016 | Die Anwendung ist in Ihrem Verzeichnis noch nicht vorhanden. Schritt 1 durchführen. |
| AADSTS50105 | „Zuweisung erforderlich“ ist aktiv, und die Person ist nicht zugewiesen. Person oder Gruppe in Schritt 3 hinzufügen. |
| „Error getting user email from external provider“ (in der App) | Im Benutzerprofil fehlt die E-Mail-Adresse. Feld „E-Mail“ im Benutzerprofil füllen und erneut anmelden. |
| Die Anmeldung hat nicht geklappt (in der App) | Verbindung prüfen. Bleibt es dabei, die Meldung und die Uhrzeit an uns schicken. |

### Datenschutz

Welche Daten SYNQ verarbeitet, steht in der [Datenschutzerklärung](https://appsascha.github.io/FlexSYNQ-Datenschutz/datenschutz). Der Server steht bei der Hetzner Online GmbH in Falkenstein (Deutschland).
