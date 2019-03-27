### Was ist eine NetCDF-Datei?
* Selbstbeschreibend, was bedeutet, dass eine netCDF-Datei Informationen zu den in der Datei enthaltenen Daten umfasst, beispielsweise dazu, wann Datenelemente erfasst wurden und welche Maßeinheiten verwendet wurden.
* Plattformunabhängig
* Skalierbar, insofern, dass eine kleine Teilmenge einer großen netCDF-Datei effizient aufgerufen werden kann, ohne dass die gesamte Datei gelesen werden muss.
* Die Daten in einer netCDF-Datei werden als Arrays gespeichert. Beispiel: Die Temperaturschwankungen an einem Ort im Zeitverlauf werden als eindimensionales Array gespeichert. Die Temperatur in einem Gebiet innerhalb eines bestimmten Zeitraums wird als zweidimensionales Array gespeichert.
#### Aufbau
* Dimensionen für Größen der Variablen
* Variablen für Daten
* Attribute für Metadaten
  * Global
  * Variablen spezifisch
* Verwendet vor allem für Klima- und Geodaten

### Welche Daten wurden aus den NetCDF-Files extrahiert?
* Druck (PRES)
* Salzgehalt (PSAL)
* Leitfähigkeit (CNDC)
* Temperatur (TEMP)


### Welche Herausforderungen sind im Umgang NetCDF-Dateien zu bewältigen?
* Mehrere Dimensionen
* Unterschiedliche Dimensionen
  * Dreidimensionale Daten (3D), z. B. Temperaturschwankungen in einem Gebiet in einem bestimmten Zeitraum,
  * Vierdimensionale Daten (4D), z. B. die Temperaturschwankungen in einem bestimmten Gebiet in Abhängigkeit von der Höhe und der Zeit, werden als Reihe von zweidimensionalen Arrays gespeichert.

![3-Dimensional](https://pro.arcgis.com/de/pro-app/help/data/multidimensional/GUID-D872A4C3-749E-4159-A6C0-FB6D3B47C5D8-web.gif)  ![4-Dimensional](https://pro.arcgis.com/de/pro-app/help/data/multidimensional/GUID-1D7240CD-54D4-45FF-A150-43B1AFFBF7D6-web.gif)

