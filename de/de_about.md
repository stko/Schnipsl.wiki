# Wie funkioniert Schnipsl?

Im allerersten Augenblick ist der Screen von Schnipsl einfach nur leer. Das ändert sich erst, wenn man über die Such- Funktion in den ganzen zur Verfügung stehenden Eingangsquellen etwas gesucht und ausgewählt hat, was man jetzt oder später sehen möchte.

![](asserts/home.png)

Für die Techniker:

Schnipsl ist geschrieben in Python. Bis auf ein paar Kernmodule sind alle Funktionen als eigenständige Module programmiert, die man nur ins plugin- Verzeichnis kopieren muß, um sie zu nutzen. So läßt sich Schnipsl einfach auf neue Signalquellen usw. anpassen.

Die Verbindung zwischen den Modulen ist bewußt einfach gehalten: Statt komplizierten API- Funktionen sprechen die Module über eine zentrale Event- Queue miteinander. Jeder, der was zu melden hat, schickt einen Event, und die anderen Module lauschen einfach nur, ob was Interessantes dabei ist und reagieren darauf.