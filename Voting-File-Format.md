To create a list of votes you can use a markdown like file format. The file must start with a title for the voting and the date (in the format DD.MM.YYYY) the voting takes place. Start that line with a \#. For example

`# StuRa 09.05.17: 09.05.2017`

Each voting is stored in a group, for example a group "Financial Requests". Start a group with \#\#. For example

`## Financial Requests`

## Creating a Median Voting
To create a median voting give it a name with \#\#\# and start the next line with - REQUESTED VALUE. Requested value must be of the form XXX.XX, XXX,XXX or XXX.

## Creating a Schulze Voting
To creating a Schulze voting give it a name with \#\#\# and list all options in the next lines by starting them with a \*.

## Example
Here is a full example for a voting:
```
# StuRa 09.05.17: 09.05.2017

## TOP 5: Sonstige Anträge

### Verteilung von Mitteln (SVB-Gremium)
* Verteilung von Mitteln
* Ausschreibung
* Nein

### Stimmungsbild Semesterticket
* Preiserhöhung um 5€
* Nein (kein Semesterticket)

### Abstimmungen
* Quotierung Vorstand (Vorstand)
* Änderungsantrag 1 Quotierung (Chemie)
* Änderungsantrag 3 Quotierung (Sebastian Neufeld)

### Abstimmungen
* Quotierung Redeliste (Vorstand)
* Nein

### Abstimmungen
* Stellungnahme Naziangriff
* Nein

## TOP 0: Finanzanträge

### Exkursion an den obergermanischen Limes (Fachgruppe prov. Archäologie + FB Archäologie u. Allt.
- 1086,6

### Anarchistische Bibliothek (Anarchistische Gruppe Freiburg)
- 1050

### Druckkostenzuschuss ABS „BaWü-Kampagne“
- 750

### MUNBW 2017 (forUN Forum Vereinte Nationen)
- 736,05

### Gender Pay Gap (Gender-Referat)
- 157,2

```