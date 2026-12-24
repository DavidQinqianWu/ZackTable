<p align="center">
  <img src="../Images/Icon.png" width="104" height="104" alt="ZackTable">
</p>
<h1 align="center">ZackTable</h1>
<p align="center">
  <strong>AI writes the code. You verify the data.</strong><br>
  Ein nativer Datenbank-Client für den Mac, wenn du mit KI programmierst.
</p>
<p align="center">
  <a href="../README.md">English</a> ·
  <strong>Deutsch</strong> ·
  <a href="README.zh-CN.md">简体中文</a> ·
  <a href="README.fr.md">Français</a> ·
  <a href="README.es.md">Español</a>
</p>
<p align="center">
  <a href="https://github.com/ZackTableApp/ZackTable/discussions/categories/ideas"><strong>Idee teilen</strong></a> ·
  <a href="https://github.com/ZackTableApp/ZackTable/discussions/categories/q-a">Frage stellen</a> ·
  <a href="https://github.com/ZackTableApp/ZackTable/issues/new?template=bug_report.md">Fehler melden</a>
</p>

Auf Deutsch heißt *zack!* *【tsak】* so viel wie „und schon ist’s erledigt!“

Dein KI-Assistent sagt, das Ticket sei geschlossen. Stimmt das? Drück **⌘P**, tipp ein paar Buchstaben ein und *zack!* Schon ist die Tabelle da. Schau dir den Status an. Sind auch beide Notizen noch da?

**ZackTable** ist ein schlanker PostgreSQL-Client für den Mac. Mit SwiftUI und AppKit habe ich eine native Mac-Oberfläche gestaltet, die angenehm fürs Auge ist und in der du dich schnell zurechtfindest. Die App gibt es auf Deutsch und Englisch.

- ⌨️ **Hieß die Spalte `created_at` oder `created_on`?** Beim Tippen schlägt dir der SQL-Editor Tabellen und Spalten aus deiner Datenbank vor. Öffne einen zweiten Tab, um die Ergebnisse zu vergleichen. Deine erste Abfrage bleibt dabei erhalten.
- 🔒 **Deine Abfragen gehen direkt an deine Datenbank.** Bei Remote-Verbindungen prüft ZackTable die Identität des Servers. Abfragen laufen in Transaktionen mit reinem Lesezugriff. Kein ZackTable-Konto, keine Nutzungsanalyse, kein Hilfsprogramm im Hintergrund.
- ✏️ **Falscher Wert entdeckt? Korrigier ihn direkt.** Doppelklick auf eine Zelle, in jeder Tabelle mit Primärschlüssel. Geschrieben wird erst, wenn du **⌘S** drückst, die Änderungen prüfst und bestätigst. Entfernte Datenbanken sind zunächst gesperrt. Für Änderungen entsperrst du sie mit Touch ID oder deinem Mac-Passwort.
- 🧹 **Dein Mac, deine Regeln.** Wählst du **Ohne Speichern**, bleibt der Verlauf neuer Abfragen nur im Arbeitsspeicher. Du kannst auch einen Ordner für deinen Arbeitsbereich wählen. Unter **Einstellungen → Deinstallation vorbereiten…** kannst du vor der Deinstallation deine Arbeitsbereiche und Einstellungen prüfen und gezielt entfernen.

![ZackTable in geteilter Ansicht: links eine Abfrage über zwei Tabellen mit Ergebnissen, rechts die Tabelle orders, alles mit Beispieldaten](../Images/Preview.png)

<p align="center"><strong>Fast. Native. Beautiful. Private. Simple.</strong></p>

## Warum ich ZackTable entwickelt habe

Ich wollte wissen, wohin meine Abfragen gehen und was eine Datenbank-App auf meinem Mac hinterlässt. Mit ZackTable kannst du beides selbst prüfen.

**Wohin gehen meine Abfragen?** ZackTable sendet SQL direkt an den PostgreSQL-Server, den du auswählst. Ich erhalte weder deine Abfragen noch die Ergebnisse und kann deine Abfragen über die App nicht mitlesen. Dein Datenbankserver kann sie protokollieren.

**Was bleibt auf meinem Mac?** Ein gespeicherter Arbeitsbereich enthält Verbindungsdaten und abgeschickte SQL-Abfragen im Klartext, auch fehlgeschlagene. Dazu kommt ein Protokoll deiner Änderungen und Importe, mit den alten und neuen Werten bearbeiteter Zellen. Abfrageergebnisse und das Passwort aus dem Passwortfeld werden dort nicht gespeichert. Unter **Einstellungen → Lokale Daten → Im Finder anzeigen** findest du die Datei. Auch nach dem Löschen des lokalen Verlaufs können Einträge in Serverprotokollen, Backups oder synchronisierten Kopien verbleiben.

**Probier es selbst aus.** Speichere einen neuen Testarbeitsbereich und führe `SELECT 6 * 7` in einer Testdatenbank aus. Sieh in einem Netzwerkmonitor nach, mit welchen Servern sich ZackTable verbindet. Öffne dann die Datei des Arbeitsbereichs. Im Verlauf steht die Abfrage. Das Ergebnis `42` siehst du in der Tabelle, die Ergebniszeile wird nicht mitgespeichert.

## Lass uns ZackTable gemeinsam entwickeln

💡 **Für deinen ersten Beitrag reicht ein Satz.**

Ich bin Entwickler und lebe in Deutschland. Mein KI-Assistent kann Swift. Aber ein genervtes „Muss ich dafür wirklich fünfmal klicken?“ ist ihm noch nie rausgerutscht. Dir bestimmt schon. 😉

An Open Source gefällt mir, dass alle die Werkzeuge mitgestalten können, die sie selbst nutzen. Der Quellcode von ZackTable ist privat, die Diskussion steht allen offen.

> „Kann ich in einer Bestellung auf `customer_id` klicken und direkt zum Kunden springen?“

[Teile deine Idee](https://github.com/ZackTableApp/ZackTable/discussions/categories/ideas) in der Sprache, die dir am liebsten ist. Du brauchst weder Code noch einen Pull Request.

> 🎁 **Wenn ich deine Idee übernehme, kannst du ZackTable lebenslang kostenlos nutzen.** Du bekommst dieselben Updates wie zahlende Nutzer.

Falls Apple für dieses Programm Promo-Codes erlaubt, schicke ich dir deinen Code privat, sobald ZackTable im Mac App Store erscheint. Wie du die App bekommst, gebe ich vor dem Start bekannt.

<details>
<summary><strong>Von deiner Idee zur kostenlosen Vollversion</strong></summary>

1. **Erzähl mir, was dich aufgehalten hat.** Was wolltest du tun? Wie sollte es deiner Meinung nach funktionieren? Falls es schon eine Diskussion dazu gibt, ergänze dort dein Beispiel.
2. **Verfolge deine Idee.** Wenn ich sie übernehme, antworte ich in der Diskussion und erkläre, was ich ändern will. Sobald die Änderung verfügbar ist, schreibe ich dort, ab welcher Version du sie ausprobieren kannst und wie das geht.
3. **Hol dir die Vollversion.** Falls du einen Code erhältst, [löse ihn im Mac App Store ein](https://support.apple.com/de-de/guide/app-store/fir075860b0c/mac), bevor er abläuft. Du musst nichts kaufen und keine Bewertung oder Rezension abgeben.

</details>

**Teile keine privaten Daten in öffentlichen Beiträgen.** Nutze erfundene Beispiele und prüfe deine Screenshots vor dem Hochladen. Lass Passwörter, Verbindungszeichenfolgen, Kundendaten und Dateien aus deinem Arbeitsbereich weg.

<p align="center"><strong>Code fast. Check faster. Zack! ⚡</strong></p>
