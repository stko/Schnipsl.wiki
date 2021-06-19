# Wie funkioniert Schnipsl?

Im allerersten Augenblick ist der Screen von Schnipsl einfach nur leer. Das ändert sich, wenn man über die Such- Funktion in den zur Verfügung stehenden Eingangsquellen etwas gesucht und ausgewählt hat, was man jetzt oder später sehen möchte.

![](asserts/home.png)


Neue Schnipsl fügt man hinzu, indem man mit dem + Button auf den Such- Schirm wechselt und dort die gewünschte(n) Film- Quellen und -Anbietern auswählt und noch einen Suchbegriff hinzufügt.

Schnipsl sucht dann nach passenden Filmen

![](asserts/search.png)


Die gefundenen Filme kann man dann entweder durch Antippen direkt abspielen oder erstmal nur in die Liste der Aufnahmen übernehmen, um sie später zu schauen. Bei Live-Streams, die erst in der Zukunft beginnen (sowas nannte man früher Fernsehen mit Programmvorschau..) kann man den Stream auch als Aufnahme markieren. Schnipsl setzt dann einen Timer und nimmt den Stream zur passenden Zeit auf.

Beim Abspielen fragt Schnipsl, auf welchem der im Hausnetz entdeckten Abspielgeräte man den Film- Schnipsl ansehen möchte

![](asserts/deviceselect.png)


Und im Player hat man dann die üblichen Möglichkeiten, den Film vor-oder zurückzuspulen.

![](asserts/player.png)

Ein kleines persönliches Gimmick ist der "Bett"- Button für Livestreams: Damit wird die Wiedergabe angehalten, aber die restliche Sendung aufgenommen. So kann man in Ruhe ins Bett gehen, bevor's zu spät wird, und den Rest schaut man morgen :-) 

## Die heutigen Plugins

Im Moment unterstützt Schnipsl folgende Quellen und Ausgabegeräte:
### channels_satip
Benutzt SAT>IP Server als Quelle für Satelliten- Kanäle. 

### epg_sat
Filtert die aktuelle Programmvorschau aus den EPG- Streams der Satelliten- Kanäle

### mediathek_ard
Nutzt die Online- Datenbank des MediathekView- Projekts als Quelle für die deutschen öffentlich-rechtlichen Mediatheken.

### kodi_device
Bevorzugtes Wiedergabegerät: Spielt die Filme auf Kodi- Geräten im Netz ab. Die Kodis können als eigene Raspi- Geräte oder auch als App auf FireTV Sticks oder GoogleTV laufen.

Läuft Kodi jedoch eigenständig und ist per HDMI mit einem CEC- fähigen Fernseher gefunden, funktioniert sogar das selbstständige Ein- und Ausschalten des Fernseher und Schnipsl kann auch mit der normalen Fernbedienung zusammen arbeiten.

### chromecast
Spielt die Filme auf Chromecast- Geräten im Netz ab. Chromecasts können leider keine Satelliten- TS- Streams, sondern 'nur' normale HTTP- Quellen.

### channels_linvdr
Benutzt den PVR Server von LinVDR als Quelle für Satelliten- Kanäle.

### epg_xmltv
Holt die aktuelle Programmvorschau aus der Datensammlung des XMLTV- Projekts

### hd_recorder
Zeichnet Streams auf Festplatte auf


## Für die Techniker:

Schnipsl ist geschrieben in Python 3. Bis auf ein paar Kernmodule sind alle Funktionen als eigenständige Module programmiert, die man nur ins plugin- Verzeichnis kopieren muß, um sie zu nutzen. So läßt sich Schnipsl einfach auf neue Signalquellen usw. anpassen.

Die Verbindung zwischen den Modulen ist bewußt einfach gehalten: Statt komplizierten API- Funktionen sprechen die Module über eine zentrale Event- Queue miteinander. Jeder, der was zu melden hat, schickt einen Event, und die anderen Module lauschen einfach nur, ob was Interessantes dabei ist und reagieren darauf.

Schnipsl ist nichts anderes als ein Webserver, der dem Anwender seine Webseite zur Verfügung stellt, die als PWA läuft und so auf den Handy Endgeräten wie eine normale App benutzt werden kann, ohne das man sie extra installieren müßte.

Um in der Masse der Einträge suchen zu können, verwendet Schnipsl intern die [Woosh Text Suchmaschine](https://whoosh.readthedocs.io/en/latest/intro.html).
