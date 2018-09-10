![Zeit-Slider](images/uml_zeit_slider.png)
### Beschreibung
![Zeit-Slider](images/zeit_slider.png)

Mit diesem Slider kann der Nutzer den gewünschten Zeitschnitt des Indikators einstellen. Liegt nur ein Zeitschnitt vor, wird der Slider ausgeblendet.
### Paramter
| Paramter    | Beschreibung |
|-------------| -------------|
|**jahre**|Alle für den Indikator möglichen Jahre|
| **paramter**| URL Parameter, welcher das durch den Nutzer ausgewählte Jahr speichert. <br/> Hierbei wird die Position innerhalb des Möglichkeiten-Array als Integer gespeichert. Alle Möglichen Position liegen hierbei im Paramter **jahre**|

### Funktionen
|  Funktion |  Paramter | Beschreibung |
|-------------| -----------|-----------|
|**getContainerDOMObject**| | gibt den gesamten Container als JQuery Object zurück.|
|**getDOMobject**| |gibt das entsprechende JQuery Objekt zurück, welches nur den Slider beinhaltet|
|**getParameter**| |siehe [Url Paramter](Urlparameter "wikilink") |
|**setParameter**| value | siehe [Url Paramter](Urlparameter "wikilink")|
|**updateParamter**| value| siehe [Url Paramter](Urlparameter "wikilink")|
|**init**| jahre | initialisiert den Slider, anhand der übergebenen Jahre, welche für den Indikator zur verfügung stehen. Es werden alle Callbacks an den Slider gebunden: <ul><li>**stop:** Je nach räumlicher Visualisierung wird die Raster- bzw. die Gebietekarte generiert ([indikator_raster.init()](Indikator-Raster "wikilink") bzw. [indikatorJSON.init()](IndikatorJSON "wikilink")).</li><li>**mouseenter:** [Map dragging](https://leafletjs.com/reference-1.3.4.html#map-example) wird deaktiviert</li><li>**mouseleave:** [Map dragging](https://leafletjs.com/reference-1.3.4.html#map-example) wird aktiviert</li></ul> Im nächsten schritt wird die Beschriftung generiert (siehe [Pips](Pips "wikilink")).|
|**show**| | der Slider wird eingeblendet|
|**hide**| | der Slider wird ausgeblendet|
|**getTimeSet**| | die gewählte Zeit wird zurückgegeben|