# Webseite online stellen (Talha Göz)

Die Seite ist eine Datei `index.html` (Bilder eingebettet) plus `vorschau.jpg` für Link-Vorschauen.

## 1. Online stellen mit GitHub Pages (gratis)
1. Auf github.com einloggen (Konto talhagoez) und ein neues **öffentliches** Repository `talhagoez.github.io` anlegen.
2. `index.html` und `vorschau.jpg` (Vorschaubild für WhatsApp, LinkedIn usw.) hochladen ("Add file" > "Upload files") und committen.
3. Nach 1–2 Minuten ist die Seite unter https://talhagoez.github.io erreichbar.

## 2. Sehen, wer die Seite besucht (GoatCounter)
1. Gratis-Konto auf https://www.goatcounter.com erstellen, z.B. Code `talhagoez`.
2. In `index.html` die Zeile `const GOATCOUNTER = "";` ändern zu `const GOATCOUNTER = "talhagoez";`.
3. Im GoatCounter-Dashboard siehst du: Anzahl Besuche, Datum/Zeit, Land, Gerät, Browser und woher der Besuch kam.
   GoatCounter ist ohne Cookies und datenschutzfreundlich. Einzelne Personen (Namen) kann keine Seite rechtlich sauber erkennen.

### Trick: pro Bewerbung ein eigener Link
Schreib in jede Bewerbung einen eigenen Link, z.B.
- https://talhagoez.github.io/Portfolio/?ref=migros
- https://talhagoez.github.io/Portfolio/?ref=swisscom
GoatCounter zeigt dann unter "Referrers" genau, welche Firma den Link geöffnet hat.
Die Seite begrüsst den Besucher zusätzlich mit "Willkommen, Team Migros!" und füllt das Feld Firma im Formular vor.

## 3. Formular-Nachrichten per E-Mail bekommen (Formspree)
1. Gratis-Konto auf https://formspree.io erstellen und ein Formular anlegen.
2. Die Adresse (z.B. `https://formspree.io/f/abcdwxyz`) in `const FORM_ENDPOINT = "";` eintragen.
3. Ohne Eintrag öffnet das Formular einfach das E-Mail-Programm des Besuchers mit vorausgefüllter Nachricht.

## 4. Eigene Hobby-Fotos oder Videos
Datei neben `index.html` legen (z.B. `wandern.jpg` oder `fussball.mp4`) und in der Liste `hobbies` im Script das leere `''` am Ende der Zeile durch den Dateinamen ersetzen.
