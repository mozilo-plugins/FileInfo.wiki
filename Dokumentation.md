# FileInfo
Das Dateiinformations-Plugin für moziloCMS

## Funktionalität
Das FileInfo Plugin stellt einen Downloadlink und verschiedene Informationen wie Typ, Größe und Anzahl der Downloads von moziloCMS Dateien zur Verfügung.  
Dabei werden Dateidownloads nur über den vom FileInfo Plugintag generierten Link gezählt. Nur diese Dateien (und nicht alle Dateien der moziloCMS Dateiliste) sind im Administrationsbereich aufgelistet.

## Vorraussetzungen
Folgende Vorraussetzungen sind für das FileInfo Plugin notwendig:
- moziloCMS ab Version 2.0
- Aktiviertes Javascript im Browser

## Download
[FileInfo-master.zip](https://github.com/devmount-mozilo/FileInfo/archive/master.zip) [~91 KB]

## Installation

#### moziloCMS Installer
Das Plugin kann im moziloCMS Backend unter _Plugins_ installiert werden. Dazu die gepackte Plugindatei auswählen (.zip-Datei mit exakt dem gleichen Namen wie das Plugin selbst) und mit _Install_ bestätigen. Das jetzt aufgeführte FileInfo Plugin kann nun aktiviert und konfiguriert werden.

#### Manuell
Zur manuellen Installation des Plugins, wird ein Serverzugang wie FTP oder SSH benötigt.
- Die .zip-Datei entpacken und den Ordner FileInfo in das Pluginverzeichnis: `<moziloroot>/plugins/` von Mozilo hochladen.
- Ordner- und Dateirechte (chmod) auf 777 für Ordner und 666 für Dateien setzen.
- Im Backend unter Plugins das jetzt aufgeführte FileInfo Plugin aktivieren und die gewünschte Konfiguration setzen.

## Pluginsyntax

    {FileInfo|<file>|<template>|<linktext>}

Zeigt gewünschte Inhalte des FileInfo Plugins an.

1. Parameter `<file>`:
Der Dateiname der betreffenden Datei, in der Form `@=Kategorie:Beispiel.zip=@`.
2. Parameter `<template>`:
Optional, Anordnung der Platzhalter. Mögliche Platzhalter sind: 
- `#LINK#` Fügt den Downloadlink ein. Dieser wird benötigt, wenn die Downloads gezählt werden sollen.
- `#TYPE#` Gibt den Dateityp aus.
- `#SIZE#` Gibt die Dateigröße aus.
- `#DATE#` Gibt das Datum der letzten Änderung der Datei aus.
- `#COUNT#` Gibt die Anzahl der Downloads aus.
3. Parameter `<linktext>`:
Optional, Text des Downloadlinks. Wird dieser Parameter nicht gesetzt, wird der Dateiname verlinkt.

Wird keiner der optionalen Parameter gesetzt `{FileInfo|<file>}`, so wird lediglich der Downloadlink eingefügt.

## Administratoreinstellungen
Für das FileInfo Plugin gibt es zur besseren Übersicht neben der Konfiguration einen eigenen Administrationsbereich, der über den Admin-Button geöffnet wird. Hier gibt es eine Liste der registrierten Dateien und entsprechender Funktionen.  
Durch Klick auf die Spaltennamen, kann die Liste beliebig sortiert werden. Durch Gedrückthalten der Shift-Taste können per Klick beliebig viele Spalten gleichzeitig gewählt werden.

Folgende Administratoreinstellungen sind für dieses Plugin möglich (Defaultwerte sind im Backend grau in eckigen Klammern dargestellt):

#### Format
- _Datumsformat_: Hier eine Zeichenkette zur Datumsformatierung eingeben, entsprechend der PHP [date()](http://php.net/manual/de/function.date.php) Funktion.

## Beispiel

    {FileInfo|@=Develop/moziloCMS/Plugins:FileInfo_v0.0.2014-02-16.zip=@|#LINK#
     Datetyp: #TYPE#
     Dateigröße: #SIZE#
     Datum: #DATE#
     #COUNT# Downloads}

Ausgabe:

![fileinfo](https://cloud.githubusercontent.com/assets/5441654/24459457/e60ad0a0-149b-11e7-85eb-85ee64566494.jpg)

## Lizenz
Das Plugin steht unter der GNU General Public License (GPL) v3, oder frei nach Wahl jede folgende Version. Jegliche Hinweise auf Autor und Urheber müssen erhalten bleiben.

## Sonstiges

#### Quellen
bsDatabase Klasse von Daniel Neef:  
https://github.com/black-night/mozilo-2.0-Bootstrap/blob/master/Bootstrap/classes.php

Icons von FatCow:  
http://www.fatcow.com/free-icons

Tablesorter von Christian Bach:  
http://tablesorter.com/docs/

#### Sprachen
- Frontend: Deutsch, Englisch
- Backend: Deutsch, Englisch

---

Falls dir dieses Plugin gefällt — ich freue mich immer über eine kleine Unterstützung:

<p align="center">
  <a href="https://www.buymeacoffee.com/devmount" target="_blank">
  <img alt="Spendiere mir einen Kaffee" title="Spendiere mir einen Kaffee" src="https://user-images.githubusercontent.com/5441654/44213163-60a91100-a16d-11e8-9d5d-7d862cae7b7c.png">
  </a>
</p>