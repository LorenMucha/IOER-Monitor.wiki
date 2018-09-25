![Raeumliche-Analyseebene](images/uml_raeumliche_analyseebene.png)
____
### Beschreibung
![Image](images/raeumliche_analyseebene.png)

Mit diesem Menu kann der Nutzer die gewünschte Raumgliederung für die gesamte Bundesrepublik festlegen. Im Moment werden folgende Optionen angeboten, welche je nach Indikator variieren:
+ Bundesländer(bld)
+ Raumordnungsregionen (ror)
+ Kreise (krs)
+ Landkreise (lks)
+ kreisfreie Städte (kfs)
+ Städte (g50)
+ Stadtteile (stt)
+ Gemeinden (gem)

Es ist ein GUI-Element der [Toolbar](Toolbar "wikilink").

### Parameter
Über das Objekt _**raeumliche_analyseebene**_ stehen folgende Parameter zur Verfügung:

| Parameter    | Beschreibung |
|-------------| -------------|
| **values**| Array in welchem alle Auswahlmöglichkeiten gespeichert sind, welche für einen Indikator zur Verfügung stehen. |
|**parameter**| URL-Parameter, welcher die gesetzte Räumliche-Analyseebene speichert |
### Funktionen
|  Funktion |  Parameter | Beschreibung |
|-------------| -----------|-----------|
| **getDOMObject**| | Gibt den JQuery Paramter zurück |
|**getParameter**| |siehe [Url Paramter](Urlparameter "wikilink") |
|**setParameter**| String:value | siehe [Url Paramter](Urlparameter "wikilink")|
|**updateParamter**| String:value| siehe [Url Paramter](Urlparameter "wikilink")|
| **getSelectionId**| | gibt die ID der gewählten Raumgliederung wieder|
|**setSelectionID**|String:id | setzt die gewählte Raumgliederung auf die übergebene _*id*_|
|**getSelectionText**| | gibt die gewählte Raumgliederung als Text zurück|
|**init**| |Initialisert das Menü indem: <ul><li>die Auswahlmöglichkeiten vom Server geholt werden ([Query](Query "wikilink")), liegt bereits eine Auswahl vor, wird diese übernommen, anderenfalls wird Sie auf *bld* gesetzt.</li><li>Es wird geprüft, ob der Indikator in der gewählten Raumgliedrung zur Verfügung steht, falls nein, kommt eine entsprechende Mitteilung.</li></ul>|