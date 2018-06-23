Die folgenden Parameter werden von der Anwendung aus der URL ausgelesen und anschließend die gewünschte Karte visualisiert:
+ **opacity**: Gibt die Sichtbarkeit der Indikatorkarten an
+ **zoom**: der durch den Nutzer gesetzte Zoom wird mit diesem Parameter gespeichert
+ **lat**: Latitude (EPSG: 4326)
+ **lng**: Longitude (EPSG: 4326)
+ **baselayer**: gesetzte Hintergrundkarte
+ **ind**: Indikator ID
+ **time**: Der gewählte Zeitschnitt
+ **raumgl**: Die gesetzte Raumgliederung
+ **ags_array**: Wenn der Nutzer eine Auswahl spezifischer Gebiete getroffen hat, werden diese als AGS gespeichert
+ **raumgl_fein**: Falls eine erneute Feingliederung der Gebietskulissen erfolgte, wird diese hier hinterlegt
+ **klassifizierung**: Die Klassifizierung der Indikatorkarte 
  + ***haeufigkeit***:Gleiche Klassenbesetzung
  + ***gleich***: Gleiche Klassenbreite
+ **klassenanzahl**: Die gesetzte Klassenanzahl
+ **darstellung**: 
  + ***auto***:automatisch generierte Klassen
  + ***manuell*** durch den Nutzer festgelegt
+ **rasterweite**: Die gesetzte Rasterweite (Int Wert welcher auf den Wert im _Jahre Array_ verweist) [100m, 500m, 1000m, 5000m, 10000m]

