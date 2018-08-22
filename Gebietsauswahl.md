![Gebietsauswahl](images/gebietsauswahl.png)
### Parameter
Über den Paramter _**gebietsauswahl**_ stehen folgende Paramter zur Verfügung:

| Paramter    | Beschreibung |
|-------------| -------------|
| **mapLayer**| Array in welchem die zur Karte hinzugefügten Gebiete gespeichert werden |
|**mapLayerGrund**| Array in welchem die zur Karte hinzugefügten Layer der Grundaktualität gespeichert werden, diese werden automatisch generiert |
| **addedAGS** | Array in welchem die entsprechenden AGS der Auswahl gespeichert werden |

### Funktionen

|  Funktion |  Paramter | Beschreibung |
|-------------| -----------|-----------|
| ** getDOMObject**| | Gibt den JQuery Paramter zurück |
| **getContainer**| | Gibt das HTML Element zurück |
| **setMapLayer**| Array | setzt den Paramter **mapLayer** neu |
| **setMapLayerGrund** | Array | setzt den Paramter **mapLayerGrund** neu |
| **setAddedAGS** | Array | setzt den Paramter **addedAGS** neu |
| **getMapLayer** | | gibt den Paramter **mapLayer** zurück |
| **getMapLayerGrund** | | gibt den Paramter **mapLayerGrund** zurück |
| **getAddedAGS** | | gibt den Paramter **addedAGS** zurück |
| **init** | | Diese Funktion prüft ob das Menü noch nicht initialisiert wurde, indem geschaut wird, wie viele _Tags_ bereits vorhanden sind (Funktion **countTags**). Sind keine Vohanden, erfolgt die initialisierung. <br> 1. **fill** <br/> 2. **extent**: hier wird die Klasse **dropdown** der JS-Bibliothek [SemanticUI](https://semantic-ui.com/) verwendet, um das hinzufügen (**onAdd**) und entfernen (**onRemove**) zu realisieren. |
