1. Die Dateien aus dem geklonten Repo (siehe [Entwicklungsumgebung einrichten](https://github.com/barbalex/apflora/wiki/Entwicklungsumgebung-einrichten)) per ftp auf den Webserver kopieren
1. Falls der Webserver eine andere URL benutzt, muss sie in ein paar Stellen im Code ersetzt werden (ausschliesslich in Views, also in "[sql\ViewsGenerieren.sql](https://github.com/barbalex/apflora/blob/master/sql/Triggers.sql)")
1. Auf dem Webserver muss die MySql-Datenbank konfiguriert werden

MySql-Datenbank konfigurieren:

1. Bestehendes sql-Dumpfile benutzten oder eines [nach dieser Anleitung](https://github.com/barbalex/apflora/wiki/6-Selber-Daten-sichern) erstellen. [Hier](https://github.com/barbalex/apflora/raw/master/etc/alexande_apflora.sql.zip) eines mit der reinen Struktur
1. Datenbank [nach dieser Anleitung](https://github.com/barbalex/apflora/wiki/7-Daten-wiederherstellen) erstellen, inkl. Views
1. Triggers aus "[sql\Triggers.sql](https://github.com/barbalex/apflora/blob/master/sql/Triggers.sql)" einrichten
1. Beobachtungen bereitstellen

Dieser Beschrieb sollte überprüft und präzisiert werden, wenn ich das das nächste Mal selber mache.