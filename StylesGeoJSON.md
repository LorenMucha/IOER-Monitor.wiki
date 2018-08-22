![UML](images/uml_gebietsauswahl.png)

Diese Klasse übernimmt die farbliche Gestaltung der generierten JSON. Dabei wird die entsprechende Farbe aus der Klasse [Klassengrenze](Klassengrenze.md "wikilink") geholt.
### Paramter
| Paramter | Beschreibung |
|----------|----------------|
| **klassen**: Object| Dieses Objekt beinhaltet die Klassengrenzen zur Einteilung der Farblichen Abstufung |
|**active**: Object | Gestaltung eines aktiven Layers |
### Optionen

| Funktion | Paramter | Beschreibung |
|----------|--------------|
| **getStandard** | Float | gibt die Standardmäßige Colorierung anhand der Ober- bzw. Untergrenzen, welche die Füllfarbe beinhaltet zurück |
| **getErrorStyle**| | Diese Methode verwendet das Plugin [Leaflet.pattern](https://github.com/teastman/Leaflet.pattern) um den Error Code zu visualisieren. Es wird ein Object mit dem neuen Paramter **fillPattern** zurückgegeben

![Error Pattern](images/error_pattern_example.jpg)
