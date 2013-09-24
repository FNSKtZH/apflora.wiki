1. Die Dateien aus dem geklonten Repo (siehe [Entwicklungsumgebung einrichten](https://github.com/barbalex/apflora/wiki/Entwicklungsumgebung-einrichten)) per ftp auf den Webserver kopieren
1. Falls der Webserver eine andere URL benutzt, muss sie in ein paar Stellen im Code ersetzt werden (ausschliesslich in Views, also in "sql\ViewsGenerieren.sql")
1. Auf dem Webserver muss die MySql-Datenbank konfiguriert werden

MySql-Datenbank konfigurieren:

1. Aus einem sql-Dumpfile (z.B. [so](https://github.com/barbalex/apflora/wiki/6-Selber-Daten-sichern) erstellt) die Datenbank wiederherstellen, ABER OHNE DIE VIEWS. Das Wiederherstellen der Views scheitert, weil hier Abhängigkeiten bestehen und das Dumpfile sie nicht in der richtigen Reihenfolge erstellt
1. Die Views können erstellt werden, indem aus dem File "sql\ViewsGenerieren.sql" der gesammte sql-Code von Zeile 1 bis zur ersten Sternlinie ca. auf Zeile 1130 ausgeführt wird
1. Triggers aus "sql\Triggers.sql" einrichten
1. Beobachtungen bereitstellen

Dieser Beschrieb sollte überprüft und präzisiert werden, wenn ich das das nächste Mal selber mache.