###**Parameter**
+ _indikator_ : the ID of the indicator
+ _year_ : the year
+ _raumgliederung_ : the spatial extent
+ _ags_ : the municipality key

  + if multiple AGS: split with comma like 09,08...
  + the paramter is optional

###**Process**
![generate the SVG Map](images/GenerateSVGMap.png)

###**Result**
```json
{ "type": "FeatureCollection", "stat":{"wert_brd":"3233","grundakt_brd":"2/2016"},"features": [ {"type": "Feature", "geometry": {"type":"MultiPolygon","coordinates":[[[[10.0311698222903,54.6365752196855],[10.0281096510462,54.6067838838397],[10.0259328624161,54.5956282305887],[10.0275439408764,54.5837945135241],[10.0225071062657,54.5826540598022].....]]]}, "properties": {"value_comma":"158","hc":"0", "grundakt":"0","fc":"0","value":"157.8860015869","einheit":"m","id_indicator":"X02KG", "ags":"1502ROR","gen":"Anhalt-Bitterfeld-Wittenberg"}}]}
```
+ ####**Paramter**

  + **stat** :  
    - _wert_brd_: indicator value for the _BRD_
    - _grundakt_brd_ : the topicality of the indicator data in _BRD_
  + **feature** :
    - the geometry as MultiPolygon
  + **properties**
    - _value_comma_ : the value with the given rounding
    - _hc_ : if set the note code else 0
    - _grundakt_ : the topicality of the data for the given community key
    - _fc_ : the error code if set else 0
    - _value_ : the indicator value without rounding
    - _einheit_ : the indicator unit
    - _id_indicator_ : the indicator id
    - _ags_ : the community key
    - _gen_ : the name of the community
