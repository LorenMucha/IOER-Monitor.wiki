![UML Split Map](images/uml_raster_split.png)
### Beschreibung
![Split Map](images/raster-split.png)
Mit diesem Element wird die Karte in zwei Teile geteilt, um Indikatoren miteinander vergleichen zu können.
Über ein Auswahlmenü erfolgt die Parametrisierung und hinzufügen der rechten Karte. Die Legende passt sich dynamisch an die Auswahl an. Die Funktion steht nur für den Rastermodus zur Verfügung.
Über _raster_split_ wird das Objekt aufgerufen, welches das _dialogObject_ beinhaltet. Dieses Objekt übernimmt die Steuerung des gesamten Auswahlprozesses, wohingegen _raster_split_ die Karte über einen Slider teilt.
### Paramter
#### raster_split
| Parameter    | Beschreibung |
|-------------| -------------|
|**control**| behinhaltet das [L.Control](https://leafletjs.com/examples/layers-control/) Element, welches initialisert wird. Hierbei wird das Object [Leaflet-side-by-side](https://github.com/digidem/leaflet-side-by-side) erweitert.|
|**button**|beinhaltet den Button, welcher das Dialog-Objekt aufruft|
#### raster_split.dialogObject
| Parameter    | Beschreibung |
|-------------| -------------|
|**jahre**| Array aller möglichen Jahre, des rechten Indikators (wird für die Generierung des Zeitsliders gesetzt)|
|**raumgliederung**| gesetzte Raumgliederung des zweiten Indikators|
|**jahre_set**| das durch den Nutzer festgelegte Jahr|

### Funktionen
#### raster_split
|  Funktion |  Parameter | Beschreibung |
|-------------| -----------|-----------|
|**getSplitterContainer**| | gibt den für die Kartenteilung notwendige Element als JQuery Objekt zurück|
|**setController**|Object:_controller|setzte [L.Control](https://leafletjs.com/examples/layers-control/)|
|**getButton**| |gibt das für die Öffnung des Dialoges verantwortliche Element als JQuery Objekt zurück|
|**remove**| | entfernt die Split-Map mit allen Funktionalitäten|
|**getState**| |**true**, wenn die Split Map initialisiert wurde und **false** wenn nicht|
#### raster_split.dialogObject
|  Funktion |  Parameter | Beschreibung |
|-------------| -----------|-----------|
|**getContainerObject**| |gibt das gesamte Dialogobjekt als JQuery Element zurück|
|**getDropdownDDMObject**| | gibt das für die Auswahl des Indikators zurständige Dropdown Menü zurück|
|**getTimeSliderSOMObject**| |gibt den Zeitslider als JQuery-Objekt zurück|
|**getSpatialSliderDOMObject**| |gibt den Auswahlslider der Rasterweite als JQuery-Objekt zurück|
|**openDialog**| |diese Funktion öffnet den Auswahl-Dialog und setzt alle notwendigen Callbacks der Dropdown Menüs, welche Hauptsächlich die jeweiligen Inhalte lädt. <ul><li>_InitElements()_ bei der Indikatorauswahl</li><li>_setLegende()_ bei den anderen Auswahl-Elementen</li></ul>|
|**initElements**| |setzt die Auswahlwerte des _Time-_ und _Rasterweite-Sliders_ anhand der vom Server empfangenen Möglichkeiten, für den Ausgewählten Indikator|
|** setLegende**| |erstellt für jede Auswahl die Legende, anhand vom Server empfangenen Daten|
|**getSettings**| |gibt die Nutzerauswahl als Objekt zurück. </br> ˋˋˋjson {"kat":kat,"ind":ind,"ind_text":ind_text,"time":time,"raumgl":raumgl_set,"klassifizierung":klassifizierung,"klassenanzahl":klassenanzahl}
ˋˋˋ|