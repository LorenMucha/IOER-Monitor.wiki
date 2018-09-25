![UML-Raeumliche-Visualisierung](images/uml_raeumliche_visualisierung.png)
____
### Beschreibung
![Raeumliche-Visualisierung](images/raeumliche-visualisierung.png)

Mit Hilfe des _Switchers_ können die Nutzer zwischen den beiden Visualisierungsarten *Raster* und *Gebiete* wechseln. Standardmäßig ist der _Gebietsmodus_ aktiviert. Bei einem Wechsel in den Rastermodus, erfolgt auch eine Anpassung des Menüs an die neuen Gegebenheiten.

### Paramter
| Parameter    | Beschreibung |
|-------------| -------------|
| **paramter**| URL Parameter, welcher die durch den Nutzer ausgewählten Visualisierungs-Art beinhaltet. |

### Funktionen
| Funktion |  Parameter | Beschreibung |
|-------------| -----------|-----------|
| **getDOMObject**| | Gibt den JQuery Paramter zurück |
|**getParameter**| |siehe [Url Paramter](Urlparameter "wikilink") |
|**setParameter**| String:value | siehe [Url Paramter](Urlparameter "wikilink")|
|**updateParamter**| String:value| siehe [Url Paramter](Urlparameter "wikilink")|
|**init**| |Es wird die [Indikatorauswahl](Indikatorauswahl "wikilink") initialisiert (*indikatorauswahl.init()*) und der _Change_-Callback aktiviert, welcher den jeweiligen Gebietsmodus setzt (*setRaster* und *setGebiete*)|
**setRaster**| |wird diese Funktion aufgerufen, erfolgt die Visualisierung des Indikators als Rasterkarte, falls dies möglich ist. Hierbei werden folgende Funktionen aufgerufen: <ul><li>[mainView.restoreView()](MainView "wikilink")</li><li>[rightView.close()](RightView "wikilink")</li><li>[indikatorJSONGroup.clean()](IndikatorJSONGroup "wikilink")</li><li>[indikatorauswahl.fill()](Indikatorauswahl "wikilink")</li><li>[indikatorauswahl.checkAvability(false,true)](Indikatorauswahl "wikilink")</li><li>[legende.init(true)](Legende "wikilink")</li><li>[panner.hide()](Panner "wikilink")</li><li>[glaetten.init()](Glaetten "wikilink")</li><li>[raster_split.init()](Raster-Split "wikilink")</li></ul>|
|**setGebiete**| |wird diese Funktion aufgerufen, erfolgt die Visualisierung des Indikators als Gebiete-Karte, falls dies möglich ist. Hierbei werden folgende Funktionen aufgerufen: <ul><li>[mainView.restoreView()](MainView "wikilink")</li><li>[indikatorRasterGroup.clean()](IndikatorRasterGroup "wikilink")</li><li>[indikatorauswahl.fill()](Indikatorauswahl "wikilink")</li><li>[indikatorauswahl.checkAvability(false,true)](Indikatorauswahl "wikilink")</li><li>[glaetten.remove()](Glaetten "wikilink")</li><li>[raster_split.remove()](Raster-Split "wikilink")</li><li>[panner.init()](Panner "wikilink")</li></ul>|
|**setChecked**| | aktiviert den Rastermodus|
|**setUnchecked**| | aktiviert den Gebietemodus|
|**getRaeumlicheGliederung**| |gibt die gewählte Raumgliederung als *String* zurück (_raster_ oder _gebiete_)|