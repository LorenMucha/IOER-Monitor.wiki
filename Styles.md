![UML](images/uml_style.png)

Diese Klasse übernimmt die farbliche Gestaltung der generierten JSON. Dabei wird die entsprechende Farbe aus der Klasse [Klassengrenze](Klassengrenzen.md "wikilink") geholt.
### Paramter
| Paramter | Beschreibung |
|----------|----------------|
| **klassen**| Dieses Objekt beinhaltet die Klassengrenzen zur Einteilung der Farblichen Abstufung |
|**active**| Gestaltung eines aktiven Layers |
|**startMap**| Gestaltung der leeren Deutschland-Karte, welche gezeigt wird, wenn kein Indikator gewählt wurde |
|**autobahn**| Gestaltung des Autobahn-Layers|
|**fernbahnnetz**| Gestaltung des Fernbahnnetz-Layers|
|**gewaesser**| Gestaltung des Gewässer-Layers|
|**laendergrenzen**| Gestaltung des Ländergrenzen-Layers|
|**kreisgrenzen**| Gestaltung des Kreisgrenzen-Layers|
|**gemeindegrenzen**| Gestaltung des Gemeindegrenzen-Layers|
|**disable**| Gestaltung eines deaktivierten Layers|
### Optionen

| Funktion | Paramter | Beschreibung |
|----------|--------------|----------|
| **getStandard** | | gibt die Standardmäßige Kolorierung eines Indikator-Layers zurück |
| **getErrorStyle**| | Diese Methode verwendet das Plugin [Leaflet.pattern](https://github.com/teastman/Leaflet.pattern) um den Error Code zu visualisieren. Es wird ein Object mit dem neuen Paramter **fillPattern** zurückgegeben, welches die jeweiligen SVG-Pattern beinhaltet. ![Error Pattern](images/error_pattern_example.jpg)|
|**getLayerStyle**| Float:layer_value|Gibt die Kolorierung für den übergebenen Wert zurück, welcher den generierten [Klassengrenzen](Klassengrenzen "wikilink") über _getColor_ entnommen wird.|
|**getActive**| | gibt den Style für die Hervorhebung eines Layers zurück, was beispielsweise bei _mouseenter_ geschieht.![Active](images/active_style.png)|
