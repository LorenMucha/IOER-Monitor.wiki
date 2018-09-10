![Transparenz-Slider](images/uml_opacity_slider.png)
____
### Beschreibung
![Transparenz-Slider](images/opacity_slider.png)

Mit diesem Slider kann der Nutzer die gewünschte Transparenz der Indikatorkarte anpassen. Wenn die Transparenz bei 0 liegt, werden die Hintergrundkarten farbig dargestellt.

### Paramter
Über das Objekt _**opacity_slider**_ stehen folgende Paramter zur Verfügung:

| Paramter    | Beschreibung |
|-------------| -------------|
| **paramter**| URL Parameter, welcher die gewählte Transparenz speichert.<br/>**0** steht für höchste- und **1** für keine Transparenz.| 

### Funktionen

|  Funktion |  Paramter | Beschreibung |
|-------------| -----------|-----------|
|**getDOMobject**| |gibt das entsprechende JQuery Objekt zurück|
|**getParameter**| |siehe [Url Paramter](Urlparameter "wikilink") |
|**setParameter**| value | siehe [Url Paramter](Urlparameter "wikilink")|
|**updateParamter**| value| siehe [Url Paramter](Urlparameter "wikilink")|
|**getOpacity**| | gibt die gewählte Transparenz zurück|
|**init**| | initialisiert den Transparenz-Slider und fügt den entsprechenden URL-Paramter hinzu. Im nächsten schritt wird die Beschriftung generiert (siehe [Pips](Pips "wikilink")).|
|**setOpacity**|value| setzt die übergebene Transparenz für alle Indikatorkarten in der entsprechend gewählten [Analyseebene](Raeumliche-Analyseebene "wikilink"). |