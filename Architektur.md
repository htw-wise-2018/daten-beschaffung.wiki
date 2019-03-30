## Ablauf

[verwendeter FTP-Server](ftp://ftp.ifremer.fr/ifremer/argo/)

* tägliche FTP-Abfrage nach Veränderungen im Datenbestand
* Index-Datei lesen (`argo_index_this_week_prof.txt`)
* pro Eintrag die gewünschten Daten der entsprechenen Datei (aus `latest_data`) laden
* Parsen und Speicherung in Datenbank

### Skizze
Die Zeichnung ist mit draw.io erstellt worden und visualisiert die Abläufe des Programms.
Die Zeichnung kann durch importieren der zur Verfügung gestellten ECCO-Datenbeschaffung-Skizze.xml
Datei in draw.io überarbeitet werden.

**Hinweis:** 
für die Funktionsweise der einzelnen Scala-Komponenten bitte Kapitel [Files](https://github.com/htw-wise-2018/daten-beschaffung/wiki/Files) lesen.
![ECCO-Datenbeschaffung-Skizze](https://user-images.githubusercontent.com/24279888/55089652-07637180-50ae-11e9-8788-b309575c02c9.png)


