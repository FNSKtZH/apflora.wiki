Dazu wird mysqldumper verwendet:

1. www.mysqldumper.barbalex.ch aufrufen
1. Anmelden
1. Menu "Wiederherstellung" wählen
1. Gewünschte Sicherungsdatei wählen. Falls sie nicht verfügbar sein sollte, kann man sie im Menu "Verwalten" uploaden. Die letzten drei Sicherungen werden auf dem Webserver behalten, ältere jeweils gelöscht. Täglich um Mitternacht werden die Sicherungen erstellt und in meine Dropbox kopiert, d.h. ältere Versionen habe ich immer verfügbar
1. Warten, bis die Tabellen hergestellt sind (dauert sehr lange)
1. Auf dem Webserver sind Trigger eingerichtet. Beim Erstellen eines neuen Datensatzes erstellen sie einen neuen GUID. Wenn die Wiederherstellung auf dem Webserver stattfindet, werden deshalb die GUID's durch diese Trigger überschrieben. Darum muss man die oben beschriebene Wiederherstellung auch auf einem anderen mysql-Server ausführen, auf dem diese Trigger nicht eingerichtet sind. Dann können die GUID's auf dem Webserver aktualisiert werden. Das funktioniert, weil die Trigger nur auslösen, wenn ein neuer Datensatz erstellt wird - nicht, wenn ein bestehender verändert wird. Die Aktualisierung ist einfach, weil neben den GUID's auch herkömmliche ID's existieren (aber sie ist langsam, wenn man sie - wie ich - mit Access durchführt)

So dürfte die Wiederherstellung insgesamt ca. 3 Stunden dauern und ca. eine Stunde Aufwand kosten. Wenn ich lokal wiederherstelle sind es nur ca. 5 Minuten Aufwand, da der letzte Punkt wegfällt. Häufigste Fehlerquelle dürfte sein, wenn wegen nachträglicher Änderungen an den Views die über 1000 Zeilen SQL einmal nicht fehlerfrei laufen. Das lässt sich aber debuggen, kostet also ein paar Minuten mehr.