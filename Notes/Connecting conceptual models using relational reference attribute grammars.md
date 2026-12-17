---
Authoren: René Schöne, Johannes Mey, Sebastian Ebert, Uwe Aßmann
Thema: Verbindung zwischen Modellen mit relational RAGs
Jahr: "2020"
Source: "[[Connecting conceptual models using relational reference attribute grammars.pdf]]"
tags:
  - relRAGs
  - multimodeling
  - JastAdd
---
## Problem

In cyber-physical systems (CPS) müssen häufig mehrere heterogene Modelle miteinander verbunden werden. Diese Modelle können unterschiedliche Modellierungsparadigmen verwenden, verteilt ausgeführt werden und schnelle, reaktive Kommunikation erfordern.

Manuelle Implementierungen solcher Verbindungen sind aufwendig und schwer wiederverwendbar.

## Approach

Die Autoren erweitern Relational Reference Attribute Grammars (Relational RAGs) um eine domänenspezifische Sprache (DSL) zur Beschreibung von Modellverbindungen.

Die DSL definiert:

- **Connection Endpoints:** Festlegung, welche Modellattribute Daten senden oder empfangen.
    
- **Mappings:** Transformation von Werten und Datentypen zwischen unterschiedlichen Modellen.
    
- **Update Definitions:** Festlegung, wann Aktualisierungen ausgelöst und Nachrichten versendet werden.
    

Für die Kommunikation wird ein Publish-Subscribe-Ansatz mit MQTT verwendet.

## Main Idea

Die Verbindung zwischen Modellen wird deklarativ beschrieben und anschließend automatisch in eine JastAdd-Spezifikation übersetzt.

Eingehende Nachrichten aktualisieren Token-Attribute. Berechnete Attribute können darauf reagieren und neue Nachrichten auslösen. Dadurch lassen sich mehrere Modelle reaktiv miteinander verbinden, ohne die gesamte Kommunikationslogik manuell implementieren zu müssen.

## Implementation and Evaluation

- Implementierung eines Preprocessors, der DSL-Beschreibungen in JastAdd- und RelAST-Spezifikationen überführt.
    
- Verwendung bestehender Werkzeuge JastAdd und RelAST.
    
- Anwendung in einem robotergestützten CPS-Szenario mit einer Safety Model und einer Application Model.
    
- 18 DSL-Zeilen für die Application Model erzeugen 281 Zeilen Java-Code.
    
- Mehr als 38.000 Positionsupdates führten lediglich zu 6 Geschwindigkeitsupdates.
    
- Die Implementierung ist prototypisch. Abhängigkeiten zwischen Attributen und Eingangstoken müssen teilweise manuell angegeben werden.
    
- Echtzeitverhalten kann nicht garantiert werden.
    


