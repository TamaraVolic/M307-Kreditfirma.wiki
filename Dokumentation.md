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
- Was für eine Bezeichnung soll das jeweiligen Formularfeld erhalten?
- Was für Informationen werden in den jeweiligen Formularfeldern erfasst?
Für das Erstellen eines Kredites müssen diese Felder befüllt werden:
<img width="674" alt="image" src="https://user-images.githubusercontent.com/69680222/167815376-65fafb46-8dc7-473b-b5b2-b6f301891d69.png">
- Was für ein Typ von Informationen werden in den jeweiligen Formularfeldern erfasst?


## Validierung
- Sind alle benötigten Daten vorhanden (alle Pflichtfelder ausgefüllt)?
Für das Erstellen eines Kredites werden Felder geprüft.

| Feld | Nutzen | Pflicht |
| -------- | -------- | -------- |
| Vorname/ Name | Um den Namen des Kredit-abheber zu kennen | Groß und klein Buchstaben müssen beinhaltet sein und keine Zahlen |
| E-mail | Um den Kunde eine Email zu hinterlassen | Es muss eine @ stehen und ein . |
| Telefonnummer | Falls man dem Kunden Anrufen muss | Es muss ein + am Anfang stehen und nur Zahlen beinhalten|
|  Anzahl der Raten | Definiert in wie vielen Raten der Kunde das zurückzahlen muss | Kann man max. auf 10 Raten zurückzahlen und mind. 1 Rate |
| Kredit Paket | Gewünschte Kredit Summe auswählen | Keine Validierung |

- Entsprechen die Daten dem gewünschten Format (Email, PLZ etc.)?

## Datenbank

## Testfälle

### Testfall 1

|--------|---------|
| Gegeben| Ich verbinde mich zu der Seite mit der /createcredit route. | 
| Wenn| Ich gebe die folgenden Angaben ein: <br> Vorname: Max <br> Nachname: Mustermann <br> E-Mail: max.mustermann@sluz.ch <br> Telefonnummer: +41 77 449 75 00 <br> Kredit Paket: Kredit Basic: 1k <br> Anzahl der Raten: 2 <br> Ich klicke auf den Kredit Erstellen knopf. | 
| Dann| Ein neuer Kredit wird in der Datenbank eingefügt |

## Roadmap
Unser TrelloBoard:
https://trello.com/b/Le5uRmlu/kreditfirma-kredihay
