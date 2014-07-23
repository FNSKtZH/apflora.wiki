### 1. Dateien uploaden

Die Dateien aus dem geklonten Repo (siehe [Entwicklungsumgebung einrichten](https://github.com/barbalex/FNSKtZH/wiki/Entwicklungsumgebung-einrichten)) per [ftp](http://de.wikipedia.org/wiki/File_Transfer_Protocol) auf den Webserver kopieren.

### 2. URL anpassen
 
Falls der Webserver eine andere URL benutzt, muss sie in ein paar Stellen im Code ersetzt werden (ausschliesslich in Views, also in [ViewsGenerieren.sql](https://github.com/FNSKtZH/apflora/blob/master/sql/ViewsGenerieren.sql)).


### 3. MySql konfigurieren

1. Datenbank alexande_apflora [nach dieser Anleitung](https://github.com/FNSKtZH/apflora/wiki/Daten-wiederherstellen) erstellen, inkl. Views<br>
Dazu kann ein bestehendes sql-Dumpfile benutzt werden. [Hier](https://github.com/barbalex/FNSKtZH/raw/master/etc/alexande_apflora.sql.zip) ein sql-Dumpfile mit der reinen Struktur
1. Die Datenbank mit den Views erstellen ([ViewsGenerieren.sql](https://github.com/FNSKtZH/apflora/blob/master/sql/ViewsGenerieren.sql) ausführen)
1. Beobachtungen bereitstellen (dumpfile von alexande_beob)

### 4. Apache konfigurieren

In httpd.conf Standard-User und -passwort wie nachfolgend ergänzen:

 ```
# Standard-Login für apflora
SetEnv MYSQL_USER "mein_username"
SetEnv MYSQL_PASSWORD "xyz_mein_sicheres_passwort"
 ```
 
Dann apache neu starten:

```
sudo service apache2 restart
```
 
Die .php-Dateien holen sich User und Passwort von hier. So müssen User und Passwort nicht in den Dateien (öffentlich sichtbar) gespeichert werden. httpd.conf ist sicher.

Pfad für httpd.conf in zpanel: `/etc/zpanel/configs/apache/httpd.conf`

Also:
```
nano /etc/zpanel/configs/apache/httpd.conf
```
