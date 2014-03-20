Täglich nach Mitternacht wird von der Datenbank alexande_apflora ein Dumpfile erstellt und an eine Dropbox übermittelt. Die Sicherungen in der Dropbox kopiert Alex auf seinen Heimserver, der mehrfach gesichert wird (u.a. auf Amazon).

Zusätzlich wird alle paar Tage eine Sicherung des Virtuellen Servers auf www.digitalocean.com gespeichert.

Sporadisch stellt Alex auf seinem eigenen Server die Datenbank aus einer Sicherung her. Das dient einerseits dem Unterhalt der Anwendung (Anpassungen werden meist auf der lokalen Kopie entwickelt und getestet) und gleichzeitig wird so die Wiederherstellung erprobt.