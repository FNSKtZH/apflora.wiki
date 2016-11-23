Momentan enthalten die Detailpläne folgende Felder:

* OBJEKTID
* Fläche (aus: SHAPE_Area)
* Bemerkunge
* Bemerkung_1

Falls diese Felder ändern, muss die Programmierung geringfügig angepasst werden (window.apf.olmap.zeigeFeatureInfo).

Wenn sie nicht ändern, ersetzt man die bestehende Datei so:

1. Zusätzliche Spalte einfügen, welche den Layer identifiziert:
  * Spaltenname: 'myTyp'
  * Inhalt: 'Detailplan'
2. Layer im geojson-Format exportieren als 'detailplaene.geojson'
3. diese Datei per ftp nach http://api.apflora.ch/geojson beamen
4. apflora.ch neu laden

Für die Schritte 1 und 2 kann man z.B. [QGis](http://www.qgis.org/) verwenden.