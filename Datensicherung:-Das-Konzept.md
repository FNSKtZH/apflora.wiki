Täglich nach Mitternacht werden automatisch zwei Sicherungen der Datenbank alexande_apflora erstellt:
* eine mit [Akeeba Backup](https://www.akeebabackup.com/)
* eine mit [mysqldumper](http://www.mysqldumper.de/)

Von beiden Sicherungen wird eine Kopie auf dem Webserver behalten, wobei die jeweils viertletzte gelöscht wird. Eine zweite Kopie wird in eine Dropbox übermittelt. Die Sicherungen in der Dropbox kopiert Alex auf seinen Heimserver, der mehrfach gesichert wird (u.a. auf Amazon).

Ausserdem können alle MitarbeiterInnen im Projekt [mit dieser Anleitung](https://github.com/barbalex/apflora/wiki/Selber-Daten-sichern) selber Sicherungskopien erzeugen und bei sich selber speichern.

Sporadisch stellt Alex auf seinem eigenen Server die Datenbank aus einer Sicherung her. Das dient einerseits dem Unterhalt der Anwendung (Anpassungen werden meist auf der lokalen Kopie entwickelt und getestet) und gleichzeitig wird so die Wiederherstellung erprobt.