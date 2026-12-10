---
Authoren: Johannes Meya , René Schöne, Görel Hedin, Emma Söderberg, Thomas Kühn, Niklas Fors, Jesper Öqvist, Uwe Aßmann
Thema: Relational Reference Attribute Grammar
Jahr: "2020"
Source: "[[Relational RAGs.pdf]]"
tags:
  - incremental_model_evalluation
  - RAGs
  - grammar
  - JastAdd
  - relAST
---
## 1. Problem and Motivation

Moderne Softwaresysteme werden zunehmend komplexer und verändern sich kontinuierlich. Entsprechend müssen auch die zugrunde liegenden konzeptuellen Modelle regelmäßig angepasst und überprüft werden.

Eine einmalige Validierung reicht daher nicht aus. Stattdessen benötigen Entwicklungsumgebungen Mechanismen zur kontinuierlichen Modellvalidierung.

Für große Modelle ist dabei insbesondere eine effiziente inkrementelle Auswertung wichtig: Nach einer Änderung sollten möglichst nur die tatsächlich betroffenen Berechnungen erneut ausgeführt werden.

Reference Attribute Grammars (RAGs) bieten hierfür geeignete Mechanismen. Durch Dynamic Dependency Tracking können Abhängigkeiten zwischen Attributen verfolgt und nach Änderungen gezielt aktualisiert werden.

Allerdings besteht ein grundlegendes Problem bei der Verwendung von RAGs zur Beschreibung konzeptueller Modelle:

- Konzeptuelle Modelle besitzen häufig eine Graphstruktur.
    
- RAGs basieren auf einer Baumstruktur (Abstract Syntax Tree).
    
- Nicht-containment-basierte Beziehungen müssen in gewöhnlichen RAGs zusätzlich implementiert werden.
    
- Bidirektionale Beziehungen erfordern eine manuelle Synchronisierung beider Seiten.
    

Dadurch entstehen zusätzlicher Implementierungsaufwand und potenzielle Performance-Probleme.

Die zentrale Forschungsfrage lautet daher:

> [!QUESTION] Wie können RAGs um eine direkte Unterstützung für nicht-containment-basierte Beziehungen erweitert werden, ohne ihre Vorteile bei der inkrementellen Auswertung zu verlieren?

## 2. Approach: Relational RAGs

Die zentrale Idee besteht darin, nicht-containment-basierte Beziehungen direkt in der Grammatik deklarieren zu können.

Anstatt Referenzen und deren Verwaltung manuell zu implementieren, werden die gewünschten Beziehungen beschrieben. Ein Preprocessor generiert anschließend die notwendige Datenstruktur und API.

Relational RAGs unterstützen:

- Unidirectional Relations.
    
- Bidirectional Relations.
    
- Unterschiedliche Cardinalities.
    
- Automatische Synchronisierung bidirektionaler Beziehungen.
    
- Inkrementelle Auswertung durch die bestehenden Mechanismen von JastAdd.
    

Damit wird die natürliche Baumstruktur eines AST um explizite Graphbeziehungen erweitert.

Die Containment-Struktur bleibt weiterhin ein Baum. Die zusätzlichen Beziehungen bilden eine separate relationale Ebene.

## 3. Key Concepts

### 3.1. Semantic Mismatch: Tree vs. Graph

Ein wesentliches Problem bei der Verwendung von RAGs für konzeptuelle Modelle ist die unterschiedliche Struktur der beiden Ansätze.

**Containment Relations**

Containment beschreibt die hierarchische Struktur einer Modellinstanz.

Diese Struktur lässt sich direkt als AST darstellen.

**Non-containment Relations**

Konzeptuelle Modelle enthalten zusätzlich Beziehungen zwischen Elementen, die nicht in einer direkten Eltern-Kind-Beziehung stehen.

Gewöhnliche RAGs können solche Beziehungen grundsätzlich durch Reference Attributes ausdrücken. Allerdings fehlt eine komfortable und integrierte Unterstützung für deren Verwaltung, insbesondere bei bidirektionalen Beziehungen.

### 3.2. Encoding Non-containment Relations in Plain RAGs

Die Autoren untersuchen verschiedene Möglichkeiten, solche Beziehungen mit gewöhnlichen RAGs zu implementieren.

**1. Name Lookup Strategy**

Bei diesem Ansatz werden Beziehungen über eindeutige Namen oder IDs gespeichert.

Ein zusätzlicher Lookup-Mechanismus sucht anschließend die entsprechenden Modellobjekte.

Vorteil:
- Beziehungen können über IDs gespeichert werden.
- Die Modellstruktur muss nicht verändert werden.

Nachteile:
- Zusätzliche Suchmechanismen sind erforderlich.
- Es entstehen zusätzliche Berechnungsabhängigkeiten.
- Die inkrementelle Auswertung kann dadurch ineffizienter werden.

**2. Intrinsic Reference Strategy**

Hier werden direkte Referenzen auf die entsprechenden Modellobjekte gespeichert.

```
Sensor:
    monitors = [Segment A, Segment B]
```

Dadurch entfällt die zusätzliche Suche nach IDs.

Allerdings müssen die Referenzen und ihre Verwaltung selbst implementiert werden.

**Bidirectional Relations**

Bei bidirektionalen Beziehungen entstehen zwei zusätzliche Herausforderungen:
- Beide Seiten müssen konsistent gehalten werden.
- Änderungen an einer Seite müssen die andere Seite ebenfalls aktualisieren.

Die Autoren untersuchen hierfür zwei Varianten:

- **Double Unidirectional References:** Beide Richtungen werden unabhängig voneinander gespeichert. Die Synchronisierung muss manuell erfolgen.
- **Derived Inverse References:** Eine Richtung wird gespeichert, die Gegenrichtung wird aus der ersten abgeleitet.

Beide Varianten haben Nachteile hinsichtlich Implementierungsaufwand oder inkrementeller Auswertung.

### 3.3. Declarative Relations and Cardinality

Relational RAGs führen eine deklarative Beschreibung nicht-containment-basierter Beziehungen ein.

Für jede Beziehung werden insbesondere folgende Informationen definiert:

- Source Type.
- Target Type.
- Rollenname auf beiden Seiten.
- Cardinality auf beiden Seiten.

Die Cardinality bestimmt, wie viele Objekte miteinander verbunden werden dürfen.

Relational RAGs unterstützen drei Varianten:

|Cardinality|Bedeutung|
|---|---|
|`1`|Genau ein Objekt|
|`?`|Null oder ein Objekt|
|`*`|Null oder mehrere Objekte|

Die Cardinality wird für beide Seiten einer Beziehung separat definiert.

Die zentrale Verbesserung besteht darin, dass der Entwickler nur die Beziehungen deklarieren muss. Die technische Implementierung wird automatisch generiert.

### 3.4. Generated API

Für jede deklarierte Beziehung generieren Relational RAGs eine entsprechende API.

Die verfügbaren Methoden hängen von der Cardinality ab.

**Cardinality** `1`:

```
Component component();
void setComponent(Component component);
```

**Cardinality** `?`:

```
boolean hasComponent();
void clearComponent();
```

**Cardinality** `*`:

```
List<TrackElement> monitors();

void addToMonitors(TrackElement element);

void removeFromMonitors(TrackElement element);
```

Eine wichtige Eigenschaft ist, dass zurückgegebene Listen nicht direkt verändert werden dürfen.

Stattdessen müssen Änderungen über die generierten Methoden erfolgen.

Der Grund dafür ist die inkrementelle Auswertung: JastAdd muss Änderungen erkennen, um die betroffenen Attributwerte korrekt zu invalidieren.

Die Autoren verwenden geordnete Listen (`ArrayList`) anstelle von Sets. Dadurch bleiben die Reihenfolge der Elemente und die Serialisierung reproduzierbar.

### 3.5. Ensuring Consistency

Relational RAGs übernehmen einen Teil der Konsistenzverwaltung automatisch.

Dabei unterscheiden die Autoren zwischen drei Aspekten.

**1. Bidirectional Consistency**

Wenn eine Beziehung auf einer Seite hinzugefügt oder entfernt wird, wird die Gegenseite automatisch aktualisiert.

Beispielsweise:

```
sensor.addToMonitors(segment);
```

führt automatisch zu:

```
sensor.monitors = [segment]
segment.monitoredBy = [sensor]
```

Der Entwickler muss die zweite Seite nicht separat aktualisieren.

**2. Upper Cardinality Bounds**

Die oberen Grenzen der Cardinality werden automatisch eingehalten.

Wenn beispielsweise ein Objekt nur mit einem anderen Objekt verbunden sein darf und eine neue Verbindung hinzugefügt wird, wird die bisherige Verbindung entsprechend entfernt.

**3. Lower Cardinality Bounds**

Die unteren Grenzen werden dagegen nicht nach jeder einzelnen Operation garantiert.

Das ist insbesondere beim Erstellen oder Verändern einer Modellinstanz wichtig: Während einer Änderungssequenz kann eine Beziehung vorübergehend fehlen.

Deshalb stellen Relational RAGs separate Prüfmechanismen zur Verfügung, mit denen die unteren Cardinality-Grenzen überprüft werden können.

|Eigenschaft|Unterstützung|
|---|---|
|Bidirectional Consistency|Automatisch|
|Upper Cardinality Bounds|Automatisch|
|Lower Cardinality Bounds|Separate Validierung|

Damit wird deutlich, dass Relational RAGs die Verwaltung von Beziehungen vereinfachen, aber nicht automatisch die vollständige semantische Korrektheit einer Modellinstanz garantieren.

### 3.6. RelAST: Implementation

Die Autoren implementieren Relational RAGs mit **RelAST**, einem Preprocessor für JastAdd.

RelAST erweitert die normale JastAdd-Grammatik um die deklarative Beschreibung von Beziehungen.

Dafür wird das Format `.relast` verwendet.

Dabei entstehen zwei wesentliche Dateien:

`.ast`
- Enthält die AST-Struktur.
- Enthält die notwendigen Intrinsic Attributes zur Speicherung der Beziehungen.

`.jadd`
- Enthält die generierte API.
- Implementiert Methoden zum Lesen und Verändern der Beziehungen.
- Berücksichtigt die Synchronisierung bidirektionaler Beziehungen.

Anschließend übernimmt JastAdd die Generierung der Java-Klassen und die Attributauswertung.

Damit bleibt JastAdd die eigentliche Laufzeit- und Auswertungsumgebung. RelAST ergänzt lediglich die notwendige Generierung der relationalen Infrastruktur.

## 4. Serialization and Deserialization

Neben der Modellvalidierung untersuchen die Autoren auch die Speicherung und Wiederherstellung relationaler Modelle.

Das Problem besteht darin, dass eine gewöhnliche Baumserialisierung die zusätzlichen Graphbeziehungen nicht automatisch erhält.

Die Autoren definieren vier Anforderungen:

|Requirement|Bedeutung|
|---|---|
|Efficiency|Effiziente Serialisierung und Deserialisierung|
|Human-Readability|Lesbares und editierbares Format|
|Stability|Kleine Modelländerungen sollen möglichst kleine Textänderungen verursachen|
|Interoperability|Kompatibilität mit verbreiteten Formaten wie XML, XMI und JSON|

### 4.1. Serialization

Die Autoren untersuchen zwei Möglichkeiten zur Darstellung von Referenzen.

**Identifiers**

Jeder Modellknoten erhält eine eindeutige ID.

Beziehungen werden durch Referenzen auf diese IDs dargestellt.

```
Sensor:
    id = 101
    monitors = [205]

TrackElement:
    id = 205
    monitoredBy = [101]
```

**Path Expressions**

Alternativ können Pfade verwendet werden, um Elemente innerhalb der Baumstruktur zu identifizieren.

Beispiel:

```
/Railway/Region[0]/TrackElement[0]
```

Pfade sind gut lesbar, können sich jedoch verändern, wenn die Struktur des Baums angepasst wird.

Für stabile Referenzen sind daher IDs besser geeignet.

### 4.2. JSON Serialization

Die Autoren implementieren eine JSON-basierte Serialisierung.

Ein Modellknoten wird durch vier zentrale Informationen beschrieben:

|Feld|Bedeutung|
|---|---|
|`type`|Typ des AST-Knotens|
|`id`|Eindeutige ID|
|`children`|Containment-Struktur und Attribute|
|`relations`|Non-containment relations über IDs|

Damit werden Baumstruktur und zusätzliche Graphbeziehungen getrennt dargestellt.

### 4.3. Deserialization

Bei der Deserialisierung entsteht ein besonderes Problem: Eine Referenz kann auf einen Knoten zeigen, der noch nicht erstellt wurde.

Die Autoren lösen dies durch einen dreistufigen Prozess.

**1. JSON Parsing**

Das JSON-Dokument wird eingelesen und in eine interne Datenstruktur überführt.

**2. AST Creation**

Die AST-Knoten und ihre Containment-Beziehungen werden erstellt.

Für noch nicht auflösbare Referenzen werden sogenannte Placeholder Nodes verwendet.

Diese enthalten die ID des referenzierten Objekts, aber noch keine direkte Referenz auf das eigentliche Objekt.

**3. Reference Resolution**

Nach der Erstellung der AST-Struktur können die Placeholder durch echte Referenzen ersetzt werden.

Die Autoren unterstützen außerdem Lazy Resolution: Referenzen müssen nicht zwangsläufig sofort aufgelöst werden, sondern können erst bei tatsächlichem Zugriff aufgelöst werden.

Damit lässt sich die Graphstruktur auch dann wiederherstellen, wenn die referenzierten Elemente beim ersten Einlesen noch nicht existieren.

## 5. Evaluation

Die Autoren evaluieren Relational RAGs anhand des Train Benchmark.

Dabei wird eine Eisenbahnmodellierung mit verschiedenen Elementen und Beziehungen verwendet.

Die Evaluation untersucht insbesondere:

- die praktische Umsetzbarkeit;
- die Komplexität des generierten Codes;
- die Performance der Validierung;
- das Verhalten bei Modelländerungen.

### 5.1. Running Example: Train Benchmark

Das Modell enthält unter anderem:

- `TrackElement`: Basistyp für Segmente und Switches.
    
- `Segment`: Eisenbahnstreckenabschnitt.
    
- `Switch`: Weiche.
    
- `Sensor`: Sensor zur Überwachung von Elementen.
    
- `Route`: Eisenbahnroute.
    
- `Semaphore`: Signal zur Regulierung des Verkehrs.
    

Neben Containment Relations existieren zusätzliche Beziehungen, beispielsweise:

- `monitors / monitoredBy`: Sensor überwacht ein TrackElement.
    
- `requires`: Route benötigt einen bestimmten Sensor.
    

### 5.2. Queries and Transformations

Für die Evaluation verwenden die Autoren drei Validierungsanfragen.

**RouteSensor**

Prüft, ob alle für eine Route benötigten Sensoren tatsächlich mit dieser Route verbunden sind.

Eine Inkonsistenz entsteht, wenn ein erforderlicher Sensor fehlt.

**ConnectedSegments**

Sucht nach bestimmten fehlerhaften Konfigurationen, bei denen ein Sensor mehr als fünf miteinander verbundene Segmente überwacht.

**SwitchSet**

Prüft die korrekte Konfiguration von Switches und ihren Positionen innerhalb einer Route.

Zusätzlich verwenden die Autoren zwei Arten von Modelländerungen:

- **Inject:** Führt gezielt eine Inkonsistenz in die Modellinstanz ein.
    
- **Repair:** Korrigiert eine zuvor erkannte Inkonsistenz.
    

Damit können sowohl die Validierung als auch die erneute Auswertung nach Änderungen untersucht werden.

### 5.3. Code Complexity

Ein wichtiges Ergebnis ist, dass Relational RAGs den Implementierungsaufwand reduzieren.

Die deklarative Beschreibung von Beziehungen und die automatische Generierung der notwendigen API vermeiden wiederkehrenden Boilerplate Code.

Insbesondere die Verwaltung bidirektionaler Beziehungen wird deutlich vereinfacht.

Die Autoren zeigen damit, dass die Erweiterung nicht nur die Ausdrucksmöglichkeiten verbessert, sondern auch die Implementierung relationaler Modelle erleichtert.

### 5.4. Performance Evaluation

Die Autoren vergleichen Relational RAGs unter anderem mit VIATRA und TinkerGraph.

Dabei unterscheiden sie drei Szenarien.

**Read Phase**

Hier wird ausschließlich die Modellinstanz geladen.

Die spezialisierten, generierten Mechanismen von Relational RAGs sind dabei deutlich schneller als die untersuchten Reflection-basierten Ansätze.

Allerdings kann die Initialisierung der inkrementellen Auswertung zusätzliche Kosten verursachen.

**Read and Check**

Hier wird die Modellinstanz geladen und anschließend vollständig validiert.

Relational RAGs zeigen in den untersuchten Experimenten eine gute Performance und sind bei den betrachteten Konfigurationen besonders schnell.

**Transformation and Recheck**

Hier wird eine Modelländerung durchgeführt und anschließend erneut validiert.

Die Ergebnisse hängen stark von der Art der Änderung ab.

- Bei lokalen Änderungen können viele zuvor berechnete Attribute wiederverwendet werden.
    
- Bei Änderungen an Beziehungen kann die inkrementelle Auswertung besonders effizient sein.
    
- Bei komplexen transitiven Abhängigkeiten können dagegen zahlreiche Berechnungen betroffen sein.
    

Ein wichtiger Befund ist, dass die Verwaltung inkrementeller Abhängigkeiten selbst Kosten verursacht.

Bei bestimmten Änderungen kann dieser zusätzliche Aufwand größer sein als der Nutzen des partiellen Neuberechnens.

**Fazit:** Relational RAGs ermöglichen eine effiziente kontinuierliche Modellvalidierung. Die tatsächliche Performance der inkrementellen Auswertung hängt jedoch wesentlich von der Struktur der Abhängigkeiten und der Art der Modelländerungen ab.

## 6. Limitations and Future Work

Die Arbeit zeigt mehrere Möglichkeiten zur Verbesserung der Modellvalidierung, lässt aber auch einige Aspekte offen.

**1. Lower Cardinality Bounds**

Die unteren Cardinality-Grenzen werden nicht automatisch nach jeder einzelnen Modelländerung garantiert. Dafür sind separate Validierungsschritte erforderlich.

**2. Incremental Evaluation Overhead**

Die inkrementelle Auswertung ist nicht in jedem Szenario schneller als eine vollständige Neuberechnung. Insbesondere komplexe transitive Abhängigkeiten können zusätzliche Kosten verursachen.

**3. Semantic Validation**

Relational RAGs stellen eine Infrastruktur zur Beschreibung und Verwaltung von Beziehungen bereit. Die fachliche Bedeutung dieser Beziehungen muss weiterhin durch eigene semantische Regeln definiert werden.

**4. Future Extensions**

Die Autoren diskutieren unter anderem die Verwendung von Higher-Order Attributes und Circular Attributes sowie die Möglichkeit, RAG-Attribute automatisch aus deklarativen Graphmustern zu generieren.