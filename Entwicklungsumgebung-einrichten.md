Hier wird beschrieben, wie es auf Windows geht. Ich habe eine unveröffentlichte Beschreibung für Mac OsX. Wenn das jemand braucht: einfach fragen.

## 1. XAMPP installieren
1. [XAMPP downloaden](http://www.apachefriends.org)
1. Einen Ordner mit Schreibrechten wählen, z.b. `<benutzername>/programme/xampp`
1. Login erstellen

## 2. Datenbank erstellen

sql-Exporte der zwei Datenbanken mit echten Daten erstellen (alexande_apflora, alexande_beob) (beob komprimieren)

### Importe grosser Dateien ermöglichen:

in \xampp\php\php.ini:

```
post_max_size = 70M
max_execution_time = 6000
max_input_time = 7000
upload_max_filesize = 69M
```
danach apache neu starten

### Tabellennamen mit Grossbuchstaben ermöglichen:

in \XAMPP\mysql\bin\my.ini im Abschnitt [mysqld]:

```
lower_case_table_names=0
```

mysql neu starten

### Datenbanken importieren

in php-MyAdmin:

1. Neuen Benutzer alexande mit Passwort gemäss [dieser Anleitung](https://github.com/FNSKtZH/apflora/wiki/Anwendung-auf-einem-Server-bereitstellen#4-apache-konfigurieren) erstellen. Unter "Anmelde-informationen ändern" auf Host "localhost" mit dem Passwort Zugriff gewähren
1. Drei Datenbanken erstellen (alexande_apflora, alexande_apflora_views, alexande_beob)
1. Daten importieren
1. Views erstellen: [ViewsGenerieren.sql](https://github.com/FNSKtZH/apflora/blob/master/sql/ViewsGenerieren.sql) in alexande_apflora_views laufen lassen

## 3. Anwendung lokal installieren
1. [Diese github repo](https://github.com/FNSKtZH/apflora) lokal klonen (z.B. klicken auf: "Clone in Desktop")
2. Site uploaden nach: XAMPP\htdocs\apflora
3. Site laden: [http://localhost/apflora](http://localhost/apflora)

## 4. gulp einrichten

[Gulp](http://gulpjs.com) global installieren (wenn noch nicht vorhanden):
```
npm install gulp -g
```

In den Projektordner wechseln:
```
cd apflora
```

Benötigte plugins installieren:
```
npm install gulp-autoprefixer gulp-minify-css gulp-concat gulp-uglify gulp-notify gulp-rename gulp-sftp --save-dev
```

Windows-Benutzer müssen auch [Growl](http://www.growlforwindows.com/gfw/default.aspx) installieren, damit gulp-notify's Meldungen funktionieren.

## 5. Während der Entwicklung

In den Projektordner wechseln:
```
cd apflora
```

Task 'watch' starten: Bei jeder Änderung einer Datei werden .css- und .js-files concatenated (ohne zu minifien) und nach '../programme/xampp/htdocs/apflora' kopiert:
```
gulp
```

Vor dem Upload files minifien und die Projektdateien nach apflora.ch sftp-en:
```
gulp prod
```
Setzt das Vorhandensein der .ftppass-Datei (zuoberst im Projektordner) voraus, welche Benutzername und Passwort für den Server enthält. Sie liegt aus Sicherheitsgründen nicht auf GitHub > [Alex](mailto:alex@gabriel-software.ch) fragen.
