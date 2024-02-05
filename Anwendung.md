SignoGDT hat zwei Betriebsarten. Im Folgenden wird die Anwendung in Kombination mit der Software signoSign/2 signotec beschrieben.
# 1. Konfiguration der Dokumenttypen
Die im PDF-Format vorliegenden zu unterzeichnenden Dokumente werden in signoSign/2 in Form von Dokumenttypen konfiguriert. Dabei können neben den Signaturfeldern auch Inhalte, die nach dem Öffnen des Dokuments automatisch eingefügt werden sollen, festgelegt und innerhalb des Dokuments positioniert werden. Bis zu zehn dieser Inhalte (z. B. Name, Geburtsdatum, Adresse...) werden signoSign/2 als Variablen in einer von SignoGDT erzeugten SMB-Datei via Startargument übergeben. Die Variablen können die vom PVS per GDT übergebenen Feldinhalte (Satzart 6302) enthalten (z. B. Felkennung 3102: Vorname, Feldkennung 3101: Nachname...). Nähere Informationen hierzu entnehmen Sie bitte der GDT-Schnittstellenbeschreibung Version 2.1 des Qualitätsrings medizinische Software e. V. (QMS).
SignogDT

## Beispiel
![hauptfenster](https://github.com/retconx/signogdt/assets/97043467/29d00c1f-919f-43b5-a784-e6f2b3773212)

# 2. Schnittstelle zwischen Praxisverwaltungssystem (PVS) und Unterschriftenpad
