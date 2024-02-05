SignoGDT hat zwei Betriebsarten. Im Folgenden wird die Anwendung in Kombination mit der Software signoSign/2 signotec beschrieben.
# 1. Konfiguration der Dokumenttypen
Die im PDF-Format vorliegenden zu unterzeichnenden Dokumente werden in signoSign/2 in Form von Dokumenttypen konfiguriert. Dabei können neben den Signaturfeldern auch Inhalte, die nach dem Öffnen des Dokuments automatisch eingefügt werden sollen, festgelegt und innerhalb des Dokuments positioniert werden. Bis zu zehn dieser Inhalte (z. B. Name, Geburtsdatum, Adresse...) werden signoSign/2 als Variablen in einer von SignoGDT erzeugten SMB-Datei via Startargument übergeben. Die Variablen können die vom PVS per GDT übergebenen Feldinhalte (Satzart 6302) enthalten (z. B. Felkennung 3102: Vorname, Feldkennung 3101: Nachname...). Nähere Informationen hierzu entnehmen Sie bitte der GDT-Schnittstellenbeschreibung Version 2.1 des Qualitätsrings medizinische Software e. V. (QMS).
<br />Zur Erzeugung der SMB-Datei muss SignoGDT die Bezeichnung des Dokumenttyps, den zugehörigen Pfad zum "leeren" Originaldokument , sowie die zugehörigen Inhalte der bis zu zehn Variablen kennen.
<br />Ein neuer Dokumenttyp kann durch Klick auf den Button "Neu..." in der linken Spalte des SignoGDT-Fensters angelegt werden. Anschließend wird in der mittleren Spalte mindestens ein Originaldokument-Pfad ausgewählt. Um nun einer oder mehreren Variablen den Inhalt eines GDT-Feldes zuzuweisen, wird in der rechten Spalte des SignoGDT-Fensters das gewünschte GDT-Feld in der Combobox rechts oben ausgewählt und durch Klick auf den Button ![button](https://github.com/retconx/signogdt/assets/97043467/2b0f6c7a-0973-406a-b2af-a3eaf94feedb) in das entsprechende Variablen-Textfeld eingefügt.
Optional können auch mehr als ein Originaldokument-Pfad angegeben werden, wodurch signoSign/2 entsprechend mehrere zu unterzeichnende Dokumente öffnet. 
<br />Durch Klick auf den Ok-Button wird die Konfiguration gespeichert und SignoGDT beendet.

## Beispiel
![hauptfenster](https://github.com/retconx/signogdt/assets/97043467/29d00c1f-919f-43b5-a784-e6f2b3773212)

# 2. Schnittstelle zwischen Praxisverwaltungssystem (PVS) und Unterschriftenpad
