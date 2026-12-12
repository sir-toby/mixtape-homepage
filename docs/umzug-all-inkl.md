# Neue Website auf mixtape-vocal.de umstellen

Anleitung für die Person mit Zugang zum all-inkl-Konto (KAS). Dauert etwa 20 Minuten, verteilt auf zwei Termine. Technisches Vorwissen ist nicht nötig.

## Worum es geht

Die neue Website gibt es schon, im Moment noch unter einer Vorschau-Adresse. Damit sie unter **mixtape-vocal.de** erscheint, muss sie in euren Webspace bei all-inkl. Das Hochladen passiert automatisch. Dafür braucht Tobias nur einen eigenen Zugang zu einem **neuen, leeren Ordner**. Wenn dort alles liegt, stellst du die Domain auf diesen Ordner um.

**Was dabei nicht passiert:**

- **E-Mails** an info@mixtape-vocal.de laufen ganz normal weiter. Daran wird nichts geändert.
- Die **alte WordPress-Seite** wird nicht gelöscht. Sie bleibt in ihrem Ordner liegen, und du kannst jederzeit mit wenigen Klicks zurück (siehe unten).

## Teil 1: Zugang für den Upload anlegen

1. Unter **https://kas.all-inkl.com** anmelden.
2. Links im Menü auf **FTP** klicken.
3. Einen **neuen FTP-Benutzer** anlegen. Der Knopf heißt ungefähr „FTP-Benutzer anlegen“ oder „Neuen FTP-Zugang anlegen“.
   - **Verzeichnis:** `/mixtape-neu/` eintragen. Bitte genau so, und auf keinen Fall den Ordner der jetzigen Website oder `/` nehmen.
     Falls das KAS meldet, dass es den Ordner nicht gibt: Lege ihn zuerst an, dann diesen Schritt wiederholen. Das geht z. B. im Dateimanager des KAS („WebFTP“) im obersten Ordner.
   - **Passwort:** ein neues, langes Passwort, das du nirgends sonst benutzt. Das KAS kann eins erzeugen.
   - **Kommentar** (falls es das Feld gibt): `Website Mixtape, automatischer Upload`
   - Speichern.
4. In der Übersicht unter **FTP** stehen jetzt drei Dinge. Bitte notieren:
   - den **Benutzernamen** des neuen Zugangs (sieht etwa so aus: `f0123456`)
   - den **Server** (sieht etwa so aus: `w0123456.kasserver.com`)
   - das **Passwort** aus Schritt 3

## Teil 2: Zugangsdaten an Tobias schicken

Schick Tobias Benutzername, Server und Passwort. Am besten über **Signal** oder per Telefon, nicht per E-Mail oder in eine Gruppe. Benutzername und Server dürfen zusammen in eine Nachricht, das Passwort am besten separat.

Tobias lädt die Seite dann hoch und meldet sich, wenn sie im Ordner liegt. Bis dahin ändert sich an der Website nichts.

## Teil 3: Domain umstellen

Erst machen, wenn Tobias Bescheid gegeben hat. Außerdem sollte die neue Datenschutzerklärung fertig sein.

1. Im KAS links im Menü auf **Domain** klicken.
2. In der Liste die Zeile **mixtape-vocal.de** suchen und rechts unter **Aktion** auf das Symbol **Bearbeiten** klicken.
3. **Wichtig, vorher notieren:** Im Bereich **Ziel** steht ein Ordner, z. B. `/wordpress/` oder `/mixtape-vocal.de/`. Das ist die alte Seite. **Diesen Eintrag genau aufschreiben oder abfotografieren.** Damit kommst du jederzeit zurück.
4. Im Feld unter **Ziel** (Bereich „Webspace“) den Ordner ändern auf:
   `/mixtape-neu/site/`
5. Alles andere so lassen, vor allem **SSL-Schutz**. Speichern.
6. Falls in der Domain-Liste (oder unter **Subdomain**) auch **www.mixtape-vocal.de** mit eigenem Ziel auftaucht: dort genauso vorgehen, alten Eintrag notieren und auf `/mixtape-neu/site/` ändern. Steht dort nur eine Weiterleitung auf mixtape-vocal.de, nichts ändern.

## Teil 4: Prüfen

Nach ein paar Minuten **https://mixtape-vocal.de** öffnen. Am besten am Handy, oder am Computer in einem privaten Fenster, damit nicht die alte Seite aus dem Zwischenspeicher kommt.

Es sollte die neue Seite mit der Kassetten-Optik erscheinen. Kurz durchklicken: Startseite, „Wer wir sind“, ein Termin, Impressum. Danach Tobias Bescheid geben.

## Falls etwas nicht stimmt: zurück zur alten Seite

Wie in Teil 3, nur trägst du bei **Ziel** wieder den notierten alten Ordner ein. Nach ein paar Minuten ist die alte Seite wieder da. Dann Tobias Bescheid geben.

## Später

Die alte WordPress-Seite kann noch eine Weile liegen bleiben. Löschen erst, wenn die neue Seite ein paar Wochen problemlos läuft. Und dann bitte vorher absprechen, weil dort noch Bilder oder Daten liegen könnten, die jemand haben möchte.
