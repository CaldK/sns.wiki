Muss am 18.10 hochgeladen werden.

* Einleitung (Sebastian)
Design Dokument: HBRC Social Navigation System

Name des Projekts: HBRC Social Navigation System
Autoren: Lisa Scheffler, Albert Adisaputra, Kevin Caldwell, Matthias Esser

Hintergrund:
Die Grundidee des Projektes ist es, eine neue App mit Unity3D zu entwerfen, die zunächst die Anforderungen an einen Raumplan bzw. an eine räumliche Darstellung der Hochschule Bonn Rhein Sieg erfüllt. Diese App soll dann mit nützlichen Funktionen erweitert werden. Dazu gibt es viele Möglichkeiten. Hier ein paar Ideen:

1. Durch Auslesen eines QR-Codes kann man direkt feststellen, an welcher Stelle der Hochschule man sich befindet, und von dort aus den kürzesten Weg zu einem anderen Raum anzeigen lassen.
2. Man kann Interaktiv jeden Raum auswählen, und Informationen zu diesem auslesen: Welche Veranstaltungen finden dort wann statt, wer ist zuständig für die Verwaltung des Raumes, wann ist er frei und daher benutzbar etc.
3. Bereitstellen einer Kommunikationsschnittstelle, um sich für ein Fach an einem bestimmten Tag in einem freien Raum treffen zu können.

Stand der Technik:
Interaktive 3D Raumplaner sind mittlerweile mit Tools erstellbar und daher nicht innovativ. Detaillierte interaktive Systeme zur Raumaufteilung der Hochschule gibt es jedoch nicht. Zur Umsetzung unseres Projektes wollen wir Unity3D nutzen. 
Für die Generierung von QR Codes gibt es mehrere frei verfügbare Programme, die wir nutzen möchten. Um diese in Unity auslesen zu können, gibt es im Asset Store ein kostenloses und mehrere kostenpflichtige Erweiterungen, mit denen wir das realisieren möchten.
Für den Einbau der Kommunikationsschnittstelle haben wir keine konkrete Ideen oder Beispiele, wie sich das Umsetzen lässt.
Für die Raumführung wollen wir an vorhandene Path-Finding Programme anknüpfen, und unser eigenes Skript zur Berechnung der Wegfindung kreieren.

* User and task analysis: (Lisa)

* Requirements and validation criteria: (Kevin)

**Anforderungen und Validierungskriterien**

**Funktionale Anforderungen:**

Auslesen von Marker:
Texterkennung oder QR-Codes zum Auslesen der Rauminformation. <br>
Priorität: 5

Indoor Routing:
Navigation von Ort zu Ort innerhalb der Hochschule Bonn-Rhein-Sieg Gebäudetrakt C
Der User kann sich eine Route von einem Standort (seinem Standort) zu einem anderen Standort anzeigen lassen. <br>
Priorität: 5

Indoor Positionsbestimmung:
Position des Users soll im Gebäudetrakt angegeben werden. <br>
Priorität: 4

Social Network:
User können sich auf dem System registrieren und anmelden (User können sich mit der Studienbenutzerkennzeichen anmelden.).
Kommunikationsschnittstelle zum Auffinden von öffentlichen freien Lehrgruppen für bestimme Fächer. Lerngruppen können erstellt werden und sind öffentlich einsehbar.
 Angemeldete User können öffentliche Nachrichten abschicken. Nachrichten können mit Hashtags z.B. zu bestimmten Lernveranstaltungen versehen werden. <br>
Priorität: 3

Raumplaner:                                                 
Es können Räume mit Veranstaltungen bzw. freie Räume gesucht werden. (z.b. Vorlesungen, Übungen). (Räume können von angemeldeten User online bis eine Woche im voraus gebucht werden.) <br>
Priorität: 2

Augmented Reality:
Zusammen mit dem Kamerabild können dem User Wegweiser, Routen und Rauminformation angezeigt werden. <br>
Priorität: 3

**Performenz Anforderungen**

Position des User soll 5 Meter genau dargestellt werden.

**Externe Schnittstellen**

Kamera zum Scannnen der QR-Codes und AR <br>
WLAN, Kompass, Beschleunigungssensor, Gyroskopsensor zur Bestimmung der Userposition. <br>
Externe Datenbank zum Verwalten der Usernachrichten.

**Design Constraints**

Flure und Räume des Gebäudetrakts werden in 3D modelliert. 

Die Position des Users wird im Gebäudemodell angezeigt.

Rauminformation werden als Infobox über das 3D-Modell angezeigt.

Belegte Räume, Räume mit Vorlesungen, Räume mit Übungen und freie Räume werden im 3D-Modell farblich hervorgehoben.


**Qualitätsanforderungen**

Funktionalität
Angemessenheit: normal <br>
Richtigkeit: normal <br>
Sicherheit: gut <br>

Zuverlässigkeit <br>
Zuverlässigkeit: normal <br>
Fehlertoleranz: normal <br>

Benutzbarkeit <br>
Verständlichkeit: gut <br>
Erlernbarkeit: gut <br>
Bedienbarkeit: sehr gut <br>

Effizienz <br>
Zeitverhalten: normal <br>
Verbrauchsverhalten: normal

* System architecture: (Albert)

* Implementation plan: (Matthias)

