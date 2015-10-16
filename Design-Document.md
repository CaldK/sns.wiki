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

**Implementation Plan**

Zur Implementierung des Social Navigation System (SNS) werden wir die Game Engine von

Unity3D nutzen. Die Modellierung der Hochschule wird mit Blender3D entworfen.

Die QR­Codes werden mit hilfe eines Unity Plug­ins oder einer Android Libary angesprochen.

In einer MySql Datenbank werden die wichtigen Daten zu Räumen und sns abgespeichert.

Die Fortbewegung im Gebäude wird mit den Sensoren getrackt. Entweder werden Unity Plugins

dafür verwerdet oder die Android NDK.

Als Iteratives Entwicklungsverfahren verweden wir Scrum

User Stories:

Priorisierung:1 Test­Modell

Die Entwickler wollen die Game engine mit einem Model des Ergeschosses vom C­Gebäude

testen können um Weitere Funktionen Testen zu köennen.

Risiko:10 Schätzung:1 woche

Priorisierung:1 Unity­“Hello World“

Die Model­Designer brauchen ein Ausführbares Programm um das Model zu testen.

Risiko:10 Schätzung:2Tage

Priorisierung:1 „Ortung im Gebäude“

Der User möchte ich meinen Standort im Gebäude bestimmen können indem ich einen QR­Code

vom nächsten Raum einscanne.

Risiko:5 Schätzung:2

Wochen

Priorisierung „Navigation im Gebäude“

Der User möchte seine Fortbewegung im Modell angezeigt bekommen um besser Navigieren zu

können.(User eingabe)

Risiko:3 Schätzung:1 Woche

Priorisierung „Navigation im Gebäude“

Der User möchte seine Fortbewegung im Modell angezeigt bekommen um besser Navigieren zu

können.(Sensoren)

Risiko:3 Schätzung:6

Wochen

Priorisierung „Raum suche“

Der User möchte einen Raum suchen können um sich Informationen zu diesem Raum anzeigen zu

lassen.

Risiko: 3

Schätzung:2 Wochen

Priorisierung „Routen im Gebäude“

Der User möchte den Weg zu dem gesuchten Raum angezeigt bekommen um besser navigieren zu

können.

Risiko: 7 Schätzung:

2 Wochen

Priorisierung: „User muss Account erstellen können“

User möchte einen Account registrieren können um die Sozialen Funktionen benutzen zu können.

Risiko:1 Schätzung:1 Woche

Priorisierung: „sns über raumnutzung“

Lerngruppen wollen sich in Räumen treffen und dieses weiteren Studenten bekannt geben um sich

dem anzuschließen.

Risiko: 3

Schätzung:1 Woche

Priorisierung: „sns über raumnutzung durchsuchen“

Studenten wollen suchen ob sich derzeit Lehrngruppen zu bestimmten Fächern bekannt geben um

sich dem anzuschließen.

Risiko: 3

Schätzung:1 Woche

Priorisierung: „Raumübersicht“

User möchte sich derzeit leere Raume anzeigen lassen um diese für Lerngruppen benutzen zu

können

Risiko: 4 Schätzung:

2 Wochen

