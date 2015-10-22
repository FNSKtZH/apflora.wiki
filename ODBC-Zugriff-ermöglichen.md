Wer von Microsoft Access oder einem GIS aus auf die MySQL-Daten greifen will, braucht eine ODBC-Verbindung.

Voraussetzungen:

- [MySQL-ODBC-Treiber](http://dev.mysql.com/downloads/connector/odbc/)
- Für Access wird die 32bit-Version benötigt
- Die adminDB muss mit **genau derselben** Treiberversion konfiguriert worden sein 

Neue System-DSN einrichten. Auf Windows 8 geht das so:

1. "Systemsteuerung" öffnen
1. "Verwaltung" öffnen
1. "ODBC-Datenquellen (32-bit)" öffnen
1. Register "Benutzer-DSN" wählen
1. "Hinzufügen"
1. "MySQL ODBC 5.3 Unicode Driver" wählen (bzw. die zur Zeit aktuelle, d.h. in der admin db konfigurierte Version)
1. Data Source Name: egal. z.B. "apflora.ch"
1. Description: egal
1. TCP/PI Server: api.apflora.ch
1. User: alexande
1. Password: erhält ihr von [Alex](mailto:alex@barbalex.ch)
1. Jetzt "test" klicken
1. Wenn's klappt: "alexande_apflora" wählen (oder "alexande_apflora_views" um einen view zu holen)
1. "OK" wählen
1. Sicherstellen, dass ihr die [aktuelle admin db](https://github.com/FNSKtZH/apflora/blob/master/Access/ApFloraAdmin.accdb?raw=true) verwendet. Grund: Sie muss mit derselben Version des ODBC-Treibers konfiguriert sein.

Das Vorgehen kann in anderen Windows-Versionen etwas abweichen.

[Hier](https://raw.github.com/FNSKtZH/apflora/master/Access/apflora.dsn) ist eine Datei-DSN-Vorlage.
Man kann sie benutzen, um in Access (und vermutlich auch vom GIS aus) eine Tabelle von MySQL einzubinden (obige Schritte 6 bis 11): Meist gibt es die Möglichkeit, eine Datei zu wählen, um die DSN zu bestimmen.
Ersetzt den Platzhalter bei PASSWORD= mit dem richtigen Passwort. Dann muss man nur noch die Datenbank wählen, den Rest steht in der Datei.