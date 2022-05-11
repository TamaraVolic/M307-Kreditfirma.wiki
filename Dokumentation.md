# Kreditfirma
Robert Fodor & Tamara Volic

## Zweck des Dokumentes
Der Zweck des Dokumentes ist es, um unser wissen Dokumentieren zu können.
Auch wollen wir mir diesem Dokument, die verschiedenen Schritte eines Projekt aufzeigen.

## Sidemap und deren Zwecke
| Name | Route | Inhalt/Beschreibung |
| -------- | -------- | -------- |
| Home | /home | Startseite mit Navigation |
| Kreditliste | /creditlist | Alle Kredite werden aufgelistet |
| Kredit erfassen | /createcredit | Man kann einen neuen Kredit erfassen |
| Kredit editieren| /editcredit| Man kann seinen Kredit editieren |
| Register | UNBEKANNT | Neu Benutzer können sich Registrieren |
| Login | UNBEKANNT | Benutzer können sich Einloggen |


## Mockups
Willkommens Seite: <br>
<img width="623" alt="image" src="https://user-images.githubusercontent.com/69680222/167629264-85e3b6e7-9017-46be-8dc7-6f83ab6da923.png">

Login Seite: <br>
<img width="627" alt="image" src="https://user-images.githubusercontent.com/69680222/167629565-11fa353f-7760-4143-a0aa-a8da5a090fb3.png">

Register Seite: <br>
<img width="419" alt="image" src="https://user-images.githubusercontent.com/69680222/167629718-0406ad40-e342-430d-aa93-02b3c73b9a18.png">


Menu + Benutzer: <br>
<img width="637" alt="image" src="https://user-images.githubusercontent.com/69680222/167629955-ee5b006d-0be7-468b-b4b0-bc605f4282fd.png">


## Formulare
Datenbank basierend...
Die Typen der verschiedenen Formularfelder:

| Feld | Typ |
| -------- | -------- |
| Vorname | Varchar (100) |
| Name | Varchar (100) |
| E-mail | Varchar (100) |
| Telefonnummer | Varchar (100) |
| Anzahl der Raten | int (11) |
| Kredit Paket | int (11) |

Benutzerfreundlichkeit des Formulars ist gut zu verstehen, die Feldbeschreibungen sind klar und einfach zu bedienen.
Bearbeiten kann man das Feld in dem man das kleine Bearbeiten Icon anklickt: <br>
<img width="960" alt="image" src="https://user-images.githubusercontent.com/69680222/167833888-fddbd6e7-22f5-4e4b-ac9d-215a5e5bf6c1.png">

Für das Erstellen eines Kredites müssen diese Felder befüllt werden:<br>
<img width="674" alt="image" src="https://user-images.githubusercontent.com/69680222/167815376-65fafb46-8dc7-473b-b5b2-b6f301891d69.png">
<br> - Was für ein Typ von Informationen werden in den jeweiligen Formularfeldern erfasst?


## Validierung

Für das Erstellen eines Kredites werden die verschiedenen Felder geprüft.<br>
Werden die Validierungen nicht eingehalten gibt es für jeden Fehler eine Fehlerausgabe.
Die Serverseitige Validierung wird durch ValidationController.php gehandhabt, Clientseitig wird im Vordergrund wird das Datum validiert.

| Feld | Nutzen | Pflicht |
| -------- | -------- | -------- |
| Vorname/ Name | Um den Namen des Kredit-abheber zu kennen | Groß und klein Buchstaben müssen beinhaltet sein und keine Zahlen |
| E-mail | Um den Kunde eine Email zu hinterlassen | Es muss eine @ stehen und ein . |
| Telefonnummer | Falls man dem Kunden Anrufen muss | Es muss ein + am Anfang stehen und nur Zahlen beinhalten|
|  Anzahl der Raten | Definiert in wie vielen Raten der Kunde das zurückzahlen muss | Kann man max. auf 10 Raten zurückzahlen und mind. 1 Rate |
| Kredit Paket | Gewünschte Kredit Summe auswählen | Keine Validierung |

## Datenbank
Krediteintrag auf der Webseite:

<img src="https://media.discordapp.net/attachments/913723695967641600/973898770481819658/unknown.png">

Krediteintrag in der Datenbank:

<img src="https://media.discordapp.net/attachments/913723695967641600/973899379901603840/unknown.png">

Bearbeiteter Eintrag auf der Webseite:

<img src="https://media.discordapp.net/attachments/913723695967641600/973902726306070528/unknown.png">

Bearbeiteter Eintrag in der Datenbank:

<img src="https://media.discordapp.net/attachments/913723695967641600/973903357154590770/unknown.png">

Datenbank Tabellen:

Kredit Pakete:

<img src="https://media.discordapp.net/attachments/913723695967641600/973899730637684756/unknown.png">

Kredite:

<img src="https://media.discordapp.net/attachments/913723695967641600/973899792633708594/unknown.png">

Beziehung:

<img src="https://media.discordapp.net/attachments/913723695967641600/973902046694608916/datenbang.png">


## Liste
Auf der Seite "Liste" kann man die verschiedenen Kreditbezuge sehen:
<img width="960" alt="image" src="https://user-images.githubusercontent.com/69680222/167834411-a4c05e71-3f9d-4337-8bf0-008ada901fbd.png">


## Testfälle
### Testfall Nummer 1

|Zustand|Aktion|
|--------|---------|
| Gegeben| Ich verbinde mich zu der Seite mit der /createcredit route. | 
| Wenn| Ich gebe die folgenden Angaben ein: <br> Vorname: Max <br> Nachname: Mustermann <br> E-Mail: max.mustermann@sluz.ch <br> Telefonnummer: +41 77 449 75 00 <br> Kredit Paket: Kredit Basic: 1k <br> Anzahl der Raten: 2 <br> Ich klicke auf den Kredit Erstellen knopf. | 
| Dann| Ein neuer Kredit wird in der Datenbank eingefügt |

### Testfall Nummer 2

|Zustand|Aktion|
|--------|---------|
| Gegeben| Ich verbinde mich zu der Seite mit der /createcredit route. | 
| Wenn| Ich gebe die folgenden Angaben ein: <br> Vorname: Max <br> Nachname: Mustermann <br> E-Mail: max.mustermann@sluz <br> Telefonnummer: +41 77 449 75 00 <br> Kredit Paket: Kredit Basic: 1k <br> Anzahl der Raten: 2 <br> Ich klicke auf den Kredit Erstellen knopf. | 
| Dann| Der Kredit wird nicht erstellt und ich erhalte eine Fehlermedung, die E-Mail ist nicht gültig. |

### Testfall Nummer 3

|Zustand|Aktion|
|--------|---------|
| Gegeben| Ich verbinde mich zu der Seite mit der /home route. | 
| Wenn| Ich klicke auf Kredit Übersicht. | 
| Dann| Ich komme auf die Korrekte View, im diesem fall /creditlist |

### Testfall Nummer 4

|Zustand|Aktion|
|--------|---------|
| Gegeben| Ich verbinde mich zu der Seite mit der /creditlist route. | 
| Wenn| Ich klicke auf den Bearbeiten knopf bei einer der Kredite. | 
| Dann| Ich komme auf die /editcredit route. |

### Testfall Nummer 5

|Zustand|Aktion|
|--------|---------|
| Gegeben| Ich befinde mich auf der /edit route. | 
| Wenn| Ich ändere die Angaben zum Kredit und Speichere. | 
| Dann| Die Daten in der Datenbank werden akutalisiert. |

### Testfall Nummer 6

|Zustand|Aktion|
|--------|---------|
| Gegeben| Ich befinde mich auf der /edit route. | 
| Wenn| Ich ändere die Angaben zum Kredit und Speichere. | 
| Dann| Die Daten in der Datenbank werden akutalisiert. |

### Testfall Nummer 7

|Zustand|Aktion|
|--------|---------|
| Gegeben| Ich befinde mich auf der /home route. | 
| Wenn| Ich ändere die route manuel auf /edit | 
| Dann| Ich erhalte den fehler "Id parameter is required" |

### Testfall Nummer 8

|Zustand|Aktion|
|--------|---------|
| Gegeben| Ich befinde mich auf der /editcredit route. | 
| Wenn| Ich klicke auf Abbrechen. | 
| Dann| Die ansicht der route /credilist wird angezeight.  

### Testfall Nummer 9

|Zustand|Aktion|
|--------|---------|
| Gegeben| Ich befinde mich auf der /home route. | 
| Wenn| Ich ändere die URL auf /test . | 
| Dann| Ich erhalte den fehler "Keine Route für diese URL gefunden."  | 

## Roadmap
Unser TrelloBoard:
https://trello.com/b/Le5uRmlu/kreditfirma-kredihay
