### Virtueller Server

1. Server mit Ubuntu 14.04 bereitstellen. Z.B. auf [digital ocean](//digitalocean.com)
1. Zugriffe auf den Server sichern ([Anleitung](https://www.digitalocean.com/community/tutorials/initial-server-setup-with-ubuntu-14-04))
1. Firewall einrichten ([Anleitung](https://www.digitalocean.com/community/tutorials/how-to-setup-a-firewall-with-ufw-on-an-ubuntu-and-debian-cloud-server))
1. fail2ban einrichten ([Anleitung](https://www.digitalocean.com/community/tutorials/how-to-install-and-use-fail2ban-on-ubuntu-14-04))

### Datenbank
1. MySQL installieren:

    ```
    sudo apt-get install mysql-server
    ```

1. als root anmelden:
    
    ```
    mysql -u root -p
    ```
1. Benutzer alexande erstellen:

    ```
    CREATE USER alexande IDENTIFIED BY '<password>';
    ```

1. Tabellen schaffen und Rechte gewähren:

    ```
    CREATE DATABASE `alexande_apflora` CHARACTER SET utf8 COLLATE utf8_general_ci;
    GRANT ALL ON `alexande_apflora`.* TO `alexande`@`%` IDENTIFIED BY '<password>';
    CREATE DATABASE `alexande_apflora_views` CHARACTER SET utf8 COLLATE utf8_general_ci;
    GRANT ALL ON `alexande_apflora_views`.* TO `alexande`@`%` IDENTIFIED BY '<password>';
    CREATE DATABASE `alexande_beob` CHARACTER SET utf8 COLLATE utf8_general_ci;
    GRANT ALL ON `alexande_beob`.* TO `alexande`@`%` IDENTIFIED BY '<password>';
    FLUSH PRIVILEGES;
    ```

    `@'%'` ist wichtig, damit ein ODBC-Zugriff erfolgen kann!

    In `sudo nano /etc/mysql/my.cnf` ist vermutlich eine 'bind-address' eingestellt, z.b. '127.0.0.1'. Sie muss auskommentiert werden - sonst scheitert der ODBC-Zugriff.

1. Datenbanken importieren:

    ```
    mysql -u root -p alexande_apflora < alexande_apflora.sql
    mysql -u root -p alexande_beob < alexande_beob.sql
    mysql -u root -p alexande_apflora_views < ViewsGenerieren.sql
    ```
    [Link zu ViewsGenerieren.sql](https://github.com/FNSKtZH/apflora/blob/master/sql/ViewsGenerieren.sql). Die übrigen zwei Dateien aus aktueller Datenbank "dumpen"

1. Testen:

    ```
    exit
    mysql -u alexande -p
    show databases;
    use alexande_apflora;
    show tables;
    select * from tblAktionsplan limit 10;
    ```

### apflora
1. node.js installieren: ([Anleitung](https://www.digitalocean.com/community/tutorials/how-to-install-node-js-on-an-ubuntu-14-04-server))

    ```
    curl -sL https://deb.nodesource.com/setup | sudo bash -
    sudo apt-get install nodejs
    sudo apt-get install build-essential
    ```

1. Port 80 auf 4000 weiterleiten:
    Soll bei jedem Neustart passieren. Daher in...
    ```
    sudo nano /etc/rc.local
    ```

    ...anfügen:
    ```
    sudo iptables -t nat -A PREROUTING -i eth0 -p tcp --dport 80 -j REDIRECT --to-port 4000
    ```

1. Falls der Webserver eine andere URL benutzt, muss sie in ein paar Stellen im Code ersetzt werden (ausschliesslich in Views, also in [ViewsGenerieren.sql](https://github.com/FNSKtZH/apflora/blob/master/sql/ViewsGenerieren.sql))
1. apflora: Produktive Version bauen: lokal

    ```
    gulp prod
    ```

    Wichtig: in server.js muss die IP '0.0.0.0' lauten

1. dist-Ordner auf den Server kopieren, nach `/home/<username>/apflora`
1. Abhängigkeiten installieren:

    ```
    /home/<username>/apflora npm install
    ```

1. forever installieren:

    ```
    sudo npm install forever -g
    ```

1. apflora 'forever' starten:

    ```
    forever start /home/<username>/apflora/server.js
    ```


### Tägliche Datensicherung
1. skript erstellen:
    ```
    nano
    ```

    Skript-Code einkopieren:
    ```
    # dumped alexande_apflora
    # stellt dem Filenamen das Datum voran
    # komprimiert das File
    # kopiert das File auf die dropbox
    # entfernt das File
    FILENAME=$(date +"%Y-%m-%d_%H-%M-%S_apflora.sql")
    FILENAME_GZ=$FILENAME.tar.gz
    mysqldump --user root --password=<password> --databases alexande_apflora > $FILENAME
    tar cvzf $FILENAME_GZ $FILENAME
    /home/alex/dropbox_uploader.sh upload $FILENAME_GZ $FILENAME_GZ
    rm $FILENAME
    rm $FILENAME_GZ
    ```

    Datei speichern als: 'sichereApfloraAufDropbox.sh'

    Datei ausführbar machen:

    ```
    bash -c "/home/<username>/sichereApfloraAufDropbox.sh"
    ```

    Bash-Datei erstellen, welches sichereApfloraAufDropbox.sh aufruft: 
    ```
    nano
    ```

    Skript-Code einfügen:

    ```
    bash -c "/home/alex/sichereApfloraAufDropbox.sh"
    ```

    Cron-Job einrichten:

    ```
    crontab -e
    ```

    Cron-Code einfügen:
    ```
    PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/games:/usr/local/games
    SHELL=/bin/bash
    HOME=/home/<username>
    #täglich um 0 Uhr alexande_apflora dumpen und auf dropbox verschieben (Server scheint 6 Stunden verschoben)
    0 18 * * * /home/<username>/sichereApf.bash
    ```