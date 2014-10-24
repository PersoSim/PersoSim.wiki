Die nachfolgende Anwenderdokumentation soll dem interessierten Anwender bei der Installation und den ersten Schritten im Umgang mit PersoSim helfen.

# Installation

Um PersoSim im vollen Umfang nutzen zu können, müssen zuerst folgende Komponenten installiert werden:
* Der Treiber für den virtuellen Kartenleser <add downlaod link>
* Der PersoSim Simulator <add download link>

## Treiber
Das Vorgehen für die Installation des Treibers ist betriebssystemabhängig. Im Folgenden wird die Installation für Linux und Windows beschrieben.

### Linux
Die folgende Anleitung zur Installation des Treibers unter Linux wurde für Ubuntu 12.04 LTS erstellt und dort getestet. Sie ist daher möglicherweise nicht oder nur eingeschränkt auf andere Systeme oder Versionen übertragbar. 

#### Voraussetzungen:
Zusätzlich zur Ubuntu 12.04 LTS Standardinstallation werden die folgenden Pakete benötigt:
* `pcscd`
* `pcsc-tools`
* `libpcsclite-dev`

Diese können per `sudo apt-get install pcscd pcsc-tools libpcsclite-dev` installiert werden.

#### Eigentliche Installation:
Nach dem Entpacken des Tar-Balls liegt der Treiber im Quellcode vor und muss zunächst noch kompiliert werden.
Dies geschieht mit Hilfe von `make`.
Die anschließende Installation erfolgt mit `sudo make install`.
Der TReiber wird beim nächsten Start des PCSC daemon automatisch geladen.

### Windows:
Beschreibung folgt

## Simulator

PersoSim erfordert keine Installation im klassischen Sinne und ist nach dem Entpacken der Zip-Datei bzw. des Tar-Balls sofort lauffähig. Der Start erfolgt betriebssystemabhängig über die PersoSim.exe unter Windows bzw. persosim.sh unter Linux.

![gui](https://github.com/PersoSim/PersoSim/blob/master/gui.png)

# Benutzung des PersoSim Simulators

## Benutzeroberfläche:
Die grafische Benutzeroberfläche von PersoSim gliedert sich grob in 2 verschiedene Bereiche.

![gui areas](https://github.com/PersoSim/PersoSim/blob/master/gui_areas.png)

Bereich 1 stellt die unmittelbare Kommunikation mit dem Simulator dar während Bereich 2 die Benutzeroberfläche des optional eingebundenen virtuellen Kartenlesers darstellt.

Innerhalb von Bereich 1 erlaubt das Eingabefeld den Simulator direkt mit Kommandos über die Kommandozeile zu versorgen.
Dies stellt jedoch nur eine der Möglichkeiten dar den Simulator zu steuern, auf die im Folgenden nur vereinzelt eingegangen wird.
Eine Liste der verfügbaren Kommandos lässt sich mit dem Kommando `-help` aufrufen.

Das Textfeld im Bereich 1 stellt das Log über sämtliche Kommandos an den Simulator sowie dessen Rückmeldungen dazu dar.

Bereich 2 enthält die Benutzeroberfläche des derzeit aktiven virtuellen Kartenlesers.
Im Falle des Standardlesers ist dies ein Pinpad mit Display, beim Basisleser lediglich eine Textbox und bei deaktiviertem Kartenleser ist der Bereich leer.

## Laden von Personalisierungen:
Personalisierungen innerhalb von PersoSim lassen sich sowohl über die Kommandozeile als auch mit Hilfe von Menüpunkten über die grafische Benutzeroberfläche laden. Wird keine Personalisierung explizit ausgewählt so wird standardmäßig das Profil 1 verwendet. Nach dem Laden einer Personalisierung ist diese sofort aktiviert. Praktisch entspricht dies also dem physikalischen Auflegen eines echten Ausweises auf einen Hardwareleser.

Für die Personalisierung stehen bereits 10 vorgefertigte Standardprofile zur Auswahl. Eine genaue Übersicht dazu findet sich unter [PersoSim Profiles](https://github.com/PersoSim/PersoSim/blob/master/HJP_SPEC_PersoSim Profiles_R1.1_20141021.pdf).

### Laden von Personalisierungen über die Kommandozeile:
Auf der Kommandozeile lassen sich Personalisierungen einfach über das Kommando `loadperso <Dateiname>` laden.
Alternativ kann statt des Dateinamens auch eine Zahl von 1 bis 10 angegeben werden, die als Abkürzung zu einem der zehn angebotenen Standardprofile dient.

### Laden von Personalisierungen über das Menü:
Über die grafische Benutzeroberfläche lassen sich beliebige Personalisierungen mit Hilfe des Menüpunktes "Select Personalization" --> "Select perso from File" laden.

![gui menu select personalization](https://github.com/PersoSim/PersoSim/blob/master/gui_menu_select_personalization.png)

In dem sich öffnenden Dateiauswahldialog kann dann eine beliebige Personalisierung als XML-Datei ausgewählt und geladen werden.
Alternativ kann als Schnellzugriff jedes der zehn angegebenen Standardprofile über einen eigenen Menüpunkt geladen werden. Die entsprechenden Menüpunkte finden sich unter "Select Personalization" --> "Select predefined Perso template".

![gui menu select personalization](https://github.com/PersoSim/PersoSim/blob/master/gui_menu_select_default_personalization.png)

## Wechseln des verwendeten Lesertyps:
Der virtuelle Kartenleser, der im Rahmen von PersoSim genutzt werden kann, kann so konfiguriert werden, dass er verschiedene reale Typen an Kartenlesern simuliert. Zur Auswahl stehen hier sowohl ein Basis- als auch ein Standardleser.

Standardleser verfügen sowohl über ein Display als auch eine Tastatur, über die z.B. Informationen angezeigt und Passwörter eingegeben werden können. Basisleser hingegen sind einfache Geräte ohne Display oder Tastatur.

Die Auswahl des Lesertyps erfolgt über den Menüpunkt "Reader Type".

![gui menu select reader type](https://github.com/PersoSim/PersoSim/blob/master/gui_menu_reader_type.png)

Wird nach dem Programmstart kein Lesertyp explizit gewählt so wird automatisch der Standardleser aktiviert. Über den zusätzlichen Menüpunkt "Disconnect Reader" besteht für erfahrene Benutzer die Möglichkeit den virtuellen Kartenleser auch gänzlich abzuschalten.

Bitte beachten Sie, dass die Eingabeelemente auf dem Pinpad des Standardlesers nur dann und so lange aktiviert werden wie sie im Rahmen einer Kommunikation mit dem simulierten Ausweis benötigt werden, d.h. zu Programmstart erstmal ohne Funktion sind.
Sobald eine Eingabe erforderlich ist erscheint auch ein entsprechender Hinweis auf dem Display.