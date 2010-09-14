# 1. rTorrent

## 1.1. Installation

### 1.1.1. Debian/ubuntu


für die Installtion von rTorrent werden zuerst einige Pakete aus dem Paketmanager Benötigt:
```bash
sudo apt-get install build-essential g++ libsigc++-2.0-dev pkg-config comerr-dev libcurl3-openssl-dev libidn11-dev libkrb5-dev libssl-dev zlib1g-dev libncurses5 libncurses5-dev subversion
```

Bei einer Debian Minimal-Installation müsst ihr euch zusätzlich noch das Programm "make" besorgen
```bash
sudo apt-get install make
```

Nun brauchen wir noch die Quellcode-Pakete von rTorrent, libtorrent und xmlrpc-c
```bash
wget http://libtorrent.rakshasa.no/downloads/rtorrent-0.8.6.tar.gz
wget http://libtorrent.rakshasa.no/downloads/libtorrent-0.12.6.tar.gz
svn checkout https://xmlrpc-c.svn.sourceforge.net/svnroot/xmlrpc-c/release_number/01.23.00 xmlrpc-c
```

Weiter geht es damit, die Heruntergeladenen Pakete zu kompilieren.

Zuerst xmlrpc-c
```bash
cd xmlrpc-c
./configure
make
sudo make install
cd -
```

dann libtorrent
```bash
tar -xvf libtorrent-0.12.6.tar.gz
cd libtorrent-0.12.6
./configure
make
sudo make install
cd -
```


und als Letztes noch rTorrent

```bash
tar -xvf rtorrent-0.8.6.tar.gz
cd rtorrent-0.8.6
```

**[Optional] Bitfield-Patch einpflegen**
bevor wir nun rtorrent kompilieren können wir noch den Patch des rtorrent-Users [i]wrtlprnft[/i] einpflegen.
Dieser ermöglicht es, dass wir, wie auf dem Peerlist-Screenshot zu sehen, Bitfelder zu jedem unserer Peers anzeigen können.
dazu laden wir den entsprechenden Patch aus dem Ticket-System von rTorrent herunter. Und bringen ihn in den Quellcode ein
```bash
wget http://libtorrent.rakshasa.no/raw-attachment/ticket/2053/rtorrent_p_get_bitfield.patch
patch -p0 < rtorrent_p_get_bitfield.patch
```



Nur noch rtorrent kompilieren und wir sind fast fertig.
```bash
./configure --with-xmlrpc-c
make
sudo make install
```


zum Schluss noch ldconfig ausführen damit alle libraries von rTorrent gefunden werden
```bash
sudo ldconfig
```


Wir legen einen neuen Benutzer, z.B. "rtorrent", an der zur Gruppe „users“ gehört und das Verzeichnis /home/rtorrent besitzt:
```bash
sudo adduser --home /home/rtorrent/ -shell /bin/bash --ingroup users rtorrent
```

### 1.1.2. Gentoo

## 1.2. Konfiguration


Nun müsst Ihr noch im Home-Verzeichniss des rtorrent-Users (/home/rtorrent, wenn ihr genau nach Tutorial vorgegangen seid) eine .rtorrent.rc anlegen und füllen.
Dazu könnt ihr entweder eine rTorrent.rc mit Hilfe der rTorrent-Homepage erstellen und den SCGI-Mount hinzufügen.
```bash
scgi_port = localhost:5000
```

** Alternativ könnt ihr die rtorrent.rc aus dem Support-Paket einfach an die richtige Stelle kopieren und diese Anpassen. Die wichtigsten Parameter zur Nutzung auf einem ALT sind genauso voreingestellt wie Andere Sachen. **

## 1.3. Starten

### 1.3.1. init-Script


da rTorrent standardmäßig nicht in den Hintergrund forked, sprich immer im Vordergrund bleibt und somit auch beim beenden der Bash stirbt, müssen wir ein bisschen drumrumarbeiten.
Für Debian-User ist es das einfachste, das rtorrent Script aus dem Support-Package zu nehmen und nach /etc/init.d/ zu verschieben.
Anschließend kann mann mit
```bash
service rtorrent start
```
und
```bash
service rtorrent stop
```
das starten, bzw. beenden von rtorrent steuern.

Alternativ könnt ich rTorrent mit dtach oder screen starten und dann mit einer Tastenkombination Hintergrund schicken.
Anschließend kann man rTorrent mit einem bestimmten Befehl wieder in den Vordergrund holen.

### 1.3.2. dtach


*Anmerkung: dtach hasst scheinbar Tastaturen. Die Pfeiltasten gehen nicht und es werden teilweise so lustige Tastenkombos wie "strg +/" verlangt (mit einer deutschen Tastatur unmöglich). Allerdings verbraucht es weniger RAM als screen. Wenn ihr aber sowohl mit Konsole als auch mit Webfrontend arbeiten wollt, sei euch screen dringenst ans Herz gelegt. Ansonsten könnt ihr ruhig dtach nach dem Motto "Hauptsache es läuft" benutzen.*

Um später rtorrent in der Konsole aufzurufen müsst ihr folgendes entweder als root oder als der User, unter dem rtorrent gestartet wurde, ausführen:
```bash
dtach -a /tmp/rtorrent.dtach -e ^Y
```
Mit „**strg + y**“ könnt ihr den rtorrent Bildschirm wieder verlassen. Die Kombination "strg + y" könnt ihr ändern, je nachdem, was ihr hinter "-e" schreibt.

Wenn euch das zu kompliziert ist, könnt ihr auch diesen neuen Eintrag in der ~/.bashrc des betreffenden Users erstellen:
```bash
alias rtorrent="dtach -a /tmp/rtorrent.dtach -e ^Y"
```
Jetzt wird der Befehl „rtorrent“ auf den Befehl „ dtach -a /tmp/rtorrent.dtach -e ^Y“ quasi umgeleitet. Es genügt also ein „rtorrent“ um den rtorrent-Bildschirm zu öffnen.

### 1.3.3. screen


** *Vorerst nur für Firsts Gentoo-Runscript* **
Eigentlich ganz einfach:
fügt in **/etc/rtorrent/.screenrc** die User hinzu, die bei screen attachen dürfen (root ist default)
danach startet ihr rtorrent schnell neu
```bash
/etc/init.d/rtorrentd restart
```

ab jetzt könnt ihr mit den entsprechenden Usern durch
```bash
screen -r rtorrent/rtorrent
```
attachen

wie immer kann man sich auch wieder ein alias anlegen:
In der ~/.bashrc des betreffenden Users den folgenden Eintrag erstellen:
```bash
alias rtorrent="screen -r rtorrent/rtorrent"
```
und schon wird mit rtorrent der client geöffnet.

detachen kann man mit der Tastenkombo
**strg+a+d**

# 2. Apache und PHP


Wir holen uns zunächst wieder ein paar Pakete und installieren diese, benötigt wird
*Apache 2
*PHP 5
*SCGI-Mod für Apache
*xmlrpc-Modul für PHP
```bash
sudo apt-get install apache2 php5 libapache2-mod-php5 libapache2-mod-scgi , php5-xmlrpc
```

Dann noch den mod scgi für Apache konfigurieren:
```bash
sudo nano /etc/apache2/apache2.conf
```

Und fügen folgendes hinzu (zum Beispiel am Ende):
```apache
#own configuration
SCGIMount /RPC2 127.0.0.1:5000
```

Wenn wir rTorrent und rEmote auf nur einem Server betreiben, wie es wohl die Meisten machen werden,
ist es das Sinnvollste, wenn wir den Zugriff auf RPC2 auf unseren Server beschränken.
Dazu können wir einfach folgende Zeilen an die Obige anhängen.

```apache
<Directory "/RPC2">
	Order Deny,Allow 
	Deny from all 
	Allow from 127.0.0.1
</Directory>
```

Jetzt starten wir den Apache2  bzw. starten ihn neu falls er bereits läuft:
```bash
sudo apache2ctl restart
```
# 3. MySQL


wieder werden ein paar Pakete benötigt. in unserem Fall:
* Den MySQL-Server
* Einen MySQL-Client
* Das MySQL-Modul für PHP

bei Debian/Ubuntu wieder:
```mysql
sudo apt-get install mysql-server mysql-client php5-mysql
```

Im Folgenden gilt: "remote", "remotepassword0815" und "remoteDB" sind nur Vorschläge und müssen (bzw. sollten) nicht übernommen werden.

Erstellt einen neuen User für rEmote mit entsprechendem Passwort
```mysql
CREATE USER 'remote'@'127.0.0.1' IDENTIFIED BY 'remotepassword0815';
```
und verseht ihn mit ein paar Rechten
```mysql
GRANT USAGE ON * . * TO 'remote'@'127.0.0.1' IDENTIFIED BY 'remotepassword0815' WITH MAX_QUERIES_PER_HOUR 0 MAX_CONNECTIONS_PER_HOUR 0 MAX_UPDATES_PER_HOUR 0 MAX_USER_CONNECTIONS 0;
```
erstellt die rEmote-Datenbank
```mysql
CREATE DATABASE IF NOT EXISTS `remoteDB`;
```
und weißt die Datenbank dem rEmote-User zu
```mysql
GRANT ALL PRIVILEGES ON `remoteDB` . * TO 'remote'@'127.0.0.1';
```
und ab dafür
```mysql
FLUSH PRIVILEGES;
```
jetzt beendet ihr MySQL
```mysql
quit
```
