1. Die Dateien aus dem geklonten Repo (siehe [Entwicklungsumgebung einrichten](https://github.com/barbalex/FNSKtZH/wiki/Entwicklungsumgebung-einrichten)) per [ftp](http://de.wikipedia.org/wiki/File_Transfer_Protocol) auf den Webserver kopieren
1. Falls der Webserver eine andere URL benutzt, muss sie in ein paar Stellen im Code ersetzt werden (ausschliesslich in Views, also in https://github.com/FNSKtZH/apflora/blob/master/sql/ViewsGenerieren.sql)
1. Auf dem Webserver die MySql-Datenbank konfigurieren:
 - Datenbank alexande_apflora [nach dieser Anleitung](https://github.com/FNSKtZH/apflora/wiki/Daten-wiederherstellen) erstellen, inkl. Views<br>
Dazu ein bestehendes sql-Dumpfile benutzten oder eines [nach dieser Anleitung](https://github.com/barbalex/FNSKtZH/wiki/Selber-Daten-sichern) erstellen. [Hier](https://github.com/barbalex/FNSKtZH/raw/master/etc/alexande_apflora.sql.zip) eines mit der reinen Struktur
 - Die Datenbank mit den Views erstellen (dumpfile von alexande_apflora_views)
 - Beobachtungen bereitstellen (dumpfile von alexande_beob)
1. Apache konfigurieren

In httpd.conf Standard-User und -passwort wie nachfolgend ergänzen:

 ```
# Standard-Login für apflora
SetEnv MYSQL_USER "mein_username"
SetEnv MYSQL_PASSWORD "xyz_mein_sicheres_passwort"
 ```
 
Die .php-Dateien holen sich User und Passwort von hier. So müssen User und Passwort nicht in den Dateien (öffentlich sichtbar) gespeichert werden. httpd.conf ist sicher.