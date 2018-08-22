Die folgenden Parameter werden aus der URL geparst und weißen den anschließenden Generierungsvorgang an, wie die Karte generiert werden soll.

| Paramter | Beschreibung |
|----------|----------------|
| **opacity** | Gibt die Sichtbarkeit der Indikatorkarten an |
| **zoom**| der durch den Nutzer gesetzte Zoom wird mit diesem Parameter gespeichert |
| **lat**| Latitude (EPSG 4326) |
| **lng**| Longitude (EPSG 4326) |
| **baselayer**| gesetzte Hintergrundkarte |
| **ind**| Indikator ID |
| **time**| Der gewählte Zeitschnitt |
| **raumgl**| Die gesetzte Raumgliederung |
| **ags_array**| Wenn der Nutzer eine Auswahl spezifischer Gebiete getroffen hat, werden diese als AGS gespeichert |
| **raumgl_fein**| Falls eine erneute Feingliederung der Gebietskulissen erfolgte, wird diese hier hinterlegt |
| **klassifizierung**| Die Klassifizierung der Indikatorkarte |
  | ***haeufigkeit***|Gleiche Klassenbesetzung |
  | ***gleich***| Gleiche Klassenbreite |
| **klassenanzahl**| Die gesetzte Klassenanzahl |
| **darstellung**| **auto**: automatisch generierte Klassen <br> **manuell**: durch den Nutzer festgelegt |
| **rasterweite**| Die gesetzte Rasterweite (Int Wert welcher auf den Wert im _Jahre Array_ verweist) [100m, 500m, 1000m, 5000m, 10000m] |
| **glaettung**| **0**:  Rasterkarte wird anhand der Resampling-Methode _Nächster Nachbar_ zur Verfügung gestellt. <br> <ul><li>**Nächster Nachbar**: Es erfolgt eine Zuweisung des nächsten Nachbarn. Dies ist die schnellste der Interpolationsmethoden. Sie wird vorwiegend für diskontinuierliche Daten verwendet (beispielsweise für eine Klassifizierung der Landnutzung), weil die Zellenwerte nicht geändert werden. Der maximale räumliche Fehler entspricht der Hälfte der Zellengröße. [Quelle](https://pro.arcgis.com/de/pro-app/tool-reference/data-management/resample.htm) </li></ul><br> **1**: Rasterkarte wird mit _Bilinear_- Methode erstellt. <br><ul><li>**Bilinear**:Es wird eine bilineare Interpolation durchgeführt und der neue Wert einer Zelle wird anhand eines gewichteten Entfernungsdurchschnitts der vier nächstgelegenen Eingabezellmittelpunkte ermittelt. Sie eignet sich für kontinuierliche Daten und bewirkt eine Glättung der Daten. [Quelle](https://pro.arcgis.com/de/pro-app/tool-reference/data-management/resample.htm)</li></ul>|
| **color_schema**| Dieser Paramter wird gesetzt, wenn der Nutzer ein neues Farbschema gewählt hat. Hierbei werden die minimalen und maximalen HEX-Farben durch ein Komma getrennt abgelegt. |
