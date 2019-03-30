## Aufbau
Das Programm ist in fünf 'Packages' gegliedert mit jeweils einer Scala-Datei. Zu jeder Scala-Datei wird im Folgenden die zugehörige Funktion innerhalb des Programms beschrieben um einen Überblick
über die Komponenten zu erhalten.

### eccoutil/ArgoFloatException.scala
Die Datei 'ArgoFloatException' enthält wie der Name bereits andeutet eine eigene Exception um
dem Nutzer des Programms ggf. eine sinnvolle Fehlermeldung zurückzugeben.

### main/RunProcedure.scala
In 'RunProcedure' befindet sich das Object mit der *main*-Methode um das Programm zu starten.
Des Weiteren enthält die Datei die notwendigen Spark und MongoDB Konfigurationen, so wie zwei
Methoden welche die erhobenen Daten in die Datenbank speichern.

Die *main*-Methode startet einen Akka actor, der die Datenquelle (FTP-Server) beobachtet.
Bei dem Akka actor wird eine 'callback'-Methode registriert, sodass bei Veränderungen die
callback Methode aufgerufen wird, welche die neuen Daten herunterlädt und in die Datenbank
speichert.

Die Methode *saveAllFromThisWeekList* lädt den Index zu den neu hinzugekommenen Daten auf dem  FTP-Server herunter und erstellt daraus eine Liste von Pfaden, wobei jeder Pfad zu einer neuen
Meeresdaten-Datei zeigt. Für jedes Element der Liste wird dann die Methode *saveDataMongoDB*
aufgerufen.

Die Hilfsmethode *saveDataMongoDB* bekommt einen Pfad zu einer Meeresdaten-Datei und
speichert die Daten in einem vereinfachten Format in die Datenbank. Das vereinfachen
der Meeresdaten übernimmt die Klasse *BuoyData*.

### netcdfhandling/BuoyData.scala
Die Klasse *BuoyData* wird mit einer URL zu einer NetCDF Datei initialisiert, die
auf einem FTP Server liegt. Diese NetCDF-Datei kann dann in den Arbeitsspeicher in
ein [Java NetCDF Objekt](https://www.unidata.ucar.edu/software/thredds/current/netcdf-java/documentation.htm) gelesen werden. Das Java NetCDF Objekt kann dann über die BuoyData Klasse in
verschiedene Formate umgewandelt werden. Die Formate sind:
* **Scala immutable Map**, wobei die Schlüssel die Variablennamen sind und die Werte die jeweiligen Daten
* **Spark RDD**, dabei enthält jede Spark Row die Daten zu einem Messzyklus einer Boje
* **Spark DataFrame**, das Schema für das DataFrame wird automatisch aus den NetCDF Dateien
 gefolgert

### observer/FtpObserver.scala
Die FtpObserver Klasse ist als Akka actor implementiert. Damit entspricht jede
Instanz der Klasse einem Worker Thread. Wir benötigen für unseren Anwendungsfall
nur einen Worker Thread.

Die Aufgabe dieser Klasse ist es den FTP Server periodisch (bisher ein mal täglich) nach Veränderungen der Index Datei abzufragen. Wenn eine Änderung erkannt wurde, dann wird eine
Callback-Methode aufgerufen die beim erstellen einer Instanz der Klasse übergeben werden kann.

Akka actors kommunizieren über Nachrichten, dafür müssen die Nachrichten die empfangen werden können zuvor definiert werden. Der FtpObserver definiert drei Nachrichten:
* **Start:** Dies startet den Initialisierungsprozess und setzt einen Akka timer mit dem der actor sich selbst die Polling Nachricht in einem bestimmten Zeitintervall (einen Tag) übermittelt
* **Polling:** Startet eine Anfrage an den FTP Server ob der Index sich verändert hat
* **Stop:** Dies beendet den Actor (Wird momentan nicht genutzt, da der Downloader langfristig laufen soll)

### preprocessing/ThisWeekList.scala
Die Klasse ThisWeekList lädt den Index zu den neu hinzugekommenen Daten auf dem FTP-Server
in ein Spark DataFrame. Dabei enthält jede Spark Row des DataFrames die Daten zu einer
der neu hinzugekommenen Dateien. Von den Daten werden bisher nur die relativen Pfade
der Dateien genutzt.