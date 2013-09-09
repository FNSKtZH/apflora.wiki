Das ist noch nicht (ganz) so implementiert

Original-Beobachtungen sind in eigener Tabelle
Info Spezies und EvAB getrennt
EvAB-Beobachtungen sind im Format enthalten, in dem sie an die nationalen Zentren geliefert werden
Zweck: 
* Beobachtungen können einfach mit aktuelleren ersetzt werden
* Dabei ist klar ersichtlich, wenn an der Struktur etwas geändert hat

Beobachtungen einer Art können aus der Anwendung heraus "importiert" werden
Dabei werden Info Spezies und EvAB in einer anderen Tabelle vereinigt
Zweck: 
* Da nur die Daten der bearbeiteten Arten enthalten sind, ist die Tabelle viel kleiner (ca. Faktor 25!) und die Arbeitsgeschwindigkeit höher
* Einfaches Arbeiten mit Beobachtungen, da sie alle in einer Liste enthalten sind

Infos der ApFloraDb werden separat gespeichert
Zweck: 
* Klare Trennung der Daten
* Kleinere und schnelle Datensicherungen
