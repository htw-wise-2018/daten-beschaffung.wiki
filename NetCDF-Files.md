### Was ist eine NetCDF-Datei?
* _Selbstbeschreibend_ <br>eine NetCDF-Datei umfasst Informationen zu den in der Datei enthaltenen Daten <br>
(z.B wann Datenelemente erfasst wurden und welche Maßeinheiten verwendet wurden)
* _Plattformunabhängig_
* _Skalierbar_ <br>eine kleine Teilmenge einer großen NetCDF-Datei kann effizient aufgerufen werden, ohne dass die gesamte Datei gelesen werden muss
* Die Daten in einer NetCDF-Datei werden als Arrays gespeichert.<br>Beispiel: Die Temperaturschwankungen an einem Ort im Zeitverlauf werden als eindimensionales Array gespeichert. Die Temperatur in einem Gebiet innerhalb eines bestimmten Zeitraums wird als zweidimensionales Array gespeichert.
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

