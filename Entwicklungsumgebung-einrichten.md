Lokale Entwicklungsumbegung einrichten

### XAMPP installieren
1. [XAMPP downloaden](http://www.apachefriends.org)
1. Einen Ordner mit Schreibrechten wählen, z.b. <benutzername>/programme/xampp
1. Login erstellen

### Datenbank erstellen

sql-Exporte der zwei Datenbanken mit echten Daten erstellen (alexande_apflora, alexande_beob) (beob komprimieren)

## Importe grosser Dateien ermöglichen:

in \xampp\php\php.ini:

```
post_max_size = 50M
max_execution_time = 300
max_input_time = 600
upload_max_filesize = 49M
```
danach apache neu starten

## Tabellennamen mit Grossbuchstaben ermöglichen:

in \XAMPP\mysql\bin\my.ini im Abschnitt [mysqld]:

```
lower_case_table_names=0
```

mysql neu starten

## Datenbanken importieren

in php-MyAdmin:

1. Drei Datenbanken erstellen (alexande_apflora, alexande_apflora_views, alexande_beob)
1. Daten importieren
1. Inhalt von sql/views_erstellen.sql in alexande_apflora_views laufen lassen, um die Views zu erstellen
1. Neuen Benutzer alexande mit Passwort gemäss .php-Dateien erstellen. Unter "Anmelde-informationen ändern" auf Host "localhost" mit dem Passwort Zugriff gewähren

### Anwendung lokal installieren
[Diese github repo](https://github.com/FNSKtZH/apflora) lokal klonen (z.B. klicken auf: "Clone in Desktop")

### Site uploaden
nach: XAMPP\htdocs\apflora

### Site laden
localhost/apflora