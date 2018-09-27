![URL-Paramter](images/uml_urlparamter.png)
___
### Beschreibung
Dieses Objekt organisiert die Paramtrisierung der URL. Über den Paramter _urlparamter_ kann dieses aufgerufen werden.

### Funktionen
### Funktionen
| Funktion |  Parameter | Beschreibung |
|-------------| -----------|-----------|
|**getAllUrlParamter**| |diese Funktion gibt alle gesetzten Paramter als *Array* zurück|
|**setUrlParameter**| String:key,String:value|Anhand der übergebenen Paramter, setzt diese Funktion einen Paramter. Der *key* steht für die Id, unter welchem der Wert abgelegt wird|
|**removeUrlParameter**| String:key| diese Funktion entfernt einen Paramter und deren Werteausprägung aus der URL|
|**getUrlParameter**|String:key| gibt den Wert eines Parameters aus der URL zurück|
|**updateURLParameter**|String:key,String:value| setzt einen Paramter mit der gewünschten ID neu|