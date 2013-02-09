Täglich nach Mitternacht werden automatisch zwei Sicherungen erstellt:
* Eine mit Akeeba Backup
* Eine mit mysqldumper
Von beiden Sicherungen wird eine Kopie auf dem Webserver behalten, wobei hier immer nur die jeweils letzten drei behalten werden.
Eine zweite Kopie wird in eine Dropbox übermittelt.

Ausserdem können alle MitarbeiterInnen im Projekt [mit dieser Anleitung](https://github.com/barbalex/apflora/wiki/6-Selber-Daten-sichern) selber Sicherungskopien erzeugen und bei sich selber speichern.

Sporadisch stellt Alex auf seinem eigenen Server die Datenbank aus einer Sicherung her. Das dient einerseits dem Unterhalt der Anwendung (Anpassungen werden meist auf der lokalen Kopie entwickelt und getestet) und gleichzeitig wird die Wiederherstellung erprobt.