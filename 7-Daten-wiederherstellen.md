Dazu wird mysqldumper verwendet:

1. www.mysqldumper.barbalex.ch aufrufen
1. Anmelden
1. Menu "Wiederherstellung" wählen
1. Gewünschte Sicherungsdatei wählen. Falls sie nicht verfügbar sein sollte, kann man sie im Menu "Verwalten" uploaden. Die letzten drei Sicherungen werden auf dem Webserver behalten, ältere jeweils gelöscht. Täglich um Mitternacht werden die Sicherungen erstellt und in meine Dropbox kopiert, d.h. ältere Versionen habe ich immer verfügbar
1. "Wiederherstellen bestimmter Tabellen" wählen
1. Die 45 Tabellen wählen, welche Daten enthalten (erste drei Buchstaben "tbl" - Views beginnen mit "v")
1. Warten, bis die Tabellen hergestellt sind (dauert sehr lange)
1. In einem Rutsch alle Views herstellen: Dazu kopiere ich 1121 Zeilen SQL in das sql-Fenster von phpMyAdmin und lasse sie ausführen (mit Ausnahme der letzten paar Zeilen ist das der Inhalt [dieser Datei](https://github.com/barbalex/apflora/blob/master/sql/ViewsGenerieren.sql)). Entscheidend ist, dass die SQL-Abfragen fehlerfrei sind. Und vor allem: Da einige sich auf andere beziehen, müssen sie in der richtigen Reihenfolge ausgeführt werden. Das ist der Grund, warum die Wiederherstellung, so wie sie mysqldumper durchführt, scheitert, wenn alle Tabellen, d.h. auch die Views gewählt werden. Denn mysqldumper weiss nicht, welcher view in welcher Reihenfolge ausgeführt werden muss
1. Wenn die Wiederherstellung auf dem Webserver stattfindet: Dassselbe auf einem anderen mysql-Server ausführen. Dann mithilfe dieser Version, bei der die GUID's nicht wie auf dem Webserver durch Trigger verändert wurden, die GUID's auf dem Webserver aktualisieren. Das funktioniert, weil die Trigger nur auslösen, wenn ein neuer Datensatz erstellt wird. Nicht, wenn ein bestehender verändert wird.

So dürfte die Wiederherstellung insgesamt 2-3 Stunden dauern und etwa eine Stunde Aufwand kosten. Wenn ich lokal wiederherstelle sind es nur ca. 5 Minuten Aufwand, da der letzte Punkt wegfällt. Häufigste Fehlerquelle dürfte sein, wenn wegen nachträglicher Änderungen an den Views die über 1000 Zeilen SQL einmal nicht fehlerfrei laufen. Das lässt sich aber debuggen, kostet also nur ein paar Minuten mehr.