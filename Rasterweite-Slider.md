![Rasterweite-Slider](images/uml_rasterweite_slider.png)
### Beschreibung
![Rasterweite-Slider](images/rasterweite_slider.png)

Mit diesem Slider kann der Nutzer die gewünschte Rasterweite einstellen. Er wird dann erstellt, wenn über die [Analyseebene](Raeumliche-Analyseebene "wikilink") der _Rastermodus_ gewählt wurde.

### Paramter
| Paramter    | Beschreibung |
|-------------| -------------|
|**steps**|Alle für den Indikator möglichen Rasterweiten|
| **paramter**| URL Parameter, welcher die durch den Nutzer ausgewählte Rasterweite speichert. <br/> Hierbei wird die Position innerhalb des Möglichkeiten-Array als Integer gespeichert. Alle Möglichen Position liegen hierbei im Paramter **steps**| 

### Funktionen
|  Funktion |  Paramter | Beschreibung |
|-------------| -----------|-----------|
|**getDOMobject**| |gibt das entsprechende JQuery Objekt zurück|
|**getParameter**| |siehe [Url Paramter](Urlparameter "wikilink") |
|**setParameter**| value | siehe [Url Paramter](Urlparameter "wikilink")|
|**updateParamter**| value| siehe [Url Paramter](Urlparameter "wikilink")|
|**getSelectText**| | gibt die gewählte Rasterweite als Text zurück (z.B. _Raster 100m_)|
|**init**| Array:steps | initialisiert den Slider, anhand der übergebenen Rasterweiten, welche für den Indikator zur verfügung stehen. Hierbei werden auch die Callbacks gesetzte:<br/><ul><li>**stop:** Ist die Wahl getroffen, wird die Rasterkarte über [indikator_raster.init()](Indikator-Raster "wikilink") generiert. Liegt die Karte im Vergleichsmodus vor, wird nur die linke Indikator-Karte angepasst.</li></ul> Im nächsten schritt wird die Beschriftung generiert (siehe [Pips](Pips "wikilink")).|