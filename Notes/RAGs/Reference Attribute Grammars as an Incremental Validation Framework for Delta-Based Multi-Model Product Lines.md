---
Authoren: Andreas Domanowski, Karl Kegel und Uwe Aßmann
Thema: Unified Modeling and Incremental Consistency Validation (Delta Modeling)
Jahr: "2026"
Source: "[[3_paper.pdf]]"
tags:
  - deltamodeling
  - softwareproductlines
  - grammar
  - RAGs
  - relRAGs
  - JastAdd
  - consistency
  - multimodeling
---
## 1. Grundidee

Die Publikation untersucht, wie Reference Attribute Grammars (RAG) als einheitliche technische Grundlage für die Entwicklung und Validierung von Delta-basierten Multi-Model Software Product Lines (SPLs) verwendet werden können.

Eine Multi-Model SPL besteht aus mehreren miteinander verbundenen Modellen unterschiedlicher Domänen. Zusätzlich existieren Delta Models, welche Änderungen an diesen Modellen beschreiben, sowie ein Feature Model, das festlegt, welche Kombinationen von Features gültige Produkte ergeben.

Die zentrale Idee besteht darin, sämtliche Bestandteile einer solchen Produktlinie in einer gemeinsamen RAG-Struktur zu repräsentieren:

- Core Models und ihre Metamodelle
    
- Delta Models und ihre Delta-Operationen.
    
- Feature Models.
    
- Relationen zwischen unterschiedlichen Modellen.
    
- Validierungs- und Konsistenzprüfungen.
    

Durch diese einheitliche Repräsentation können RAG-Attribute sowohl lokale als auch modellübergreifende Abhängigkeiten ausdrücken.

Ein weiterer wichtiger Bestandteil ist die inkrementelle Auswertung der Attribute. Wenn sich ein Modell oder ein Delta verändert, werden nur diejenigen Attribute neu berechnet, deren Ergebnisse tatsächlich von dieser Änderung betroffen sind.

---
## 2. Motivation und Problemstellung

Software Product Lines ermöglichen die Entwicklung verschiedener Produktvarianten auf Basis gemeinsamer Funktionalität und konfigurierbarer Features.

In Model-Driven Engineering bestehen solche Produktlinien häufig nicht nur aus einem Modell, sondern aus mehreren miteinander verbundenen Modellen unterschiedlicher Domänen.

Die Autoren identifizieren zwei zentrale Herausforderungen.

### 2.1 Environment Consistency
Die verschiedenen Bestandteile einer Multi-Model SPL werden häufig mit unterschiedlichen Technologien und Formalismen entwickelt.

Dadurch entsteht eine heterogene Toolchain, in der verschiedene Artefakte separat entwickelt und gewartet werden müssen.

Eine Änderung an einem Artefakt kann andere Bestandteile unbemerkt ungültig machen, da keine gemeinsame Repräsentation existiert, die solche Abhängigkeiten automatisch überprüft.

### 2.2 Model Consistency
Alle Modelle einer Multi-Model SPL müssen untereinander konsistent bleiben.

Das betrifft sowohl die einzelnen Core Models als auch die daraus abgeleiteten Produktvarianten.

### 2.3 Forschungsfrage

Die Autoren formulieren folgende zentrale Forschungsfrage:

> [!Question] Kann ein einziger einheitlicher Formalismus gleichzeitig die Fragmentierung der Toolchain beseitigen und eine inkrementelle, kontinuierliche Konsistenzprüfung über alle Artefakte einer Multi-Model SPL ermöglichen?

**Ziel der Publikation:** Untersuchung, ob Reference Attribute Grammars diese beiden Herausforderungen durch eine gemeinsame Modellierungs- und Validierungsgrundlage lösen können.

---
## 3. Beschreibung des Ansatzes

### 3.1 Modellierung der Multi-Model SPL

Zunächst werden für alle beteiligten Domänen Grammatiken definiert.

Für jede Domäne existieren:

- Eine Grammatik für das Core Model
    
- Eine Grammatik für die zugehörige Delta Language
    

Zusätzlich werden eine Grammatik für das Feature Model und weitere Grammatiken zur Zusammenführung der Modelle definiert.

Die Delta Languages unterstützen Operationen wie Add, Modify und Remove.

Die Autoren weisen darauf hin, dass die automatische Generierung solcher Delta Languages bereits in verwandten Arbeiten untersucht wurde. [[DeltaEcore—A Model-Based Delta LanguageGeneration Framework|1]] [[Engineering Delta Modeling Languages|2]] 

### 3.2 Unified Model Structure

Der zentrale Schritt besteht darin, alle Grammatiken unter einer gemeinsamen Root-Grammatik zusammenzuführen.

Dazu werden die Root-Nonterminals der einzelnen Grammatiken in einer gemeinsamen Struktur referenziert.

Die resultierende Struktur umfasst:

- Alle Core Models.
    
- Alle Delta Models.
    
- Das Feature Model.
    
- Die Beziehungen zwischen den verschiedenen Modellbereichen.
    

Dadurch wird die gesamte Multi-Model SPL als ein einziges zusammenhängendes Modell betrachtet.

Diese gemeinsame Struktur ermöglicht es, Attributfunktionen zu definieren, die auf Informationen aus unterschiedlichen Teilbäumen zugreifen können.

### 3.3 Consistency Validation

Die Autoren unterscheiden drei Kategorien von Konsistenzprüfungen.

**1. Feature-Product-Consistency**

Hier wird überprüft, ob die ausgewählte Feature-Konfiguration gültig ist.

Dazu wird kontrolliert, ob die ausgewählten Features alle notwendigen Abhängigkeiten zwischen ihren zugehörigen Deltas erfüllen.

Die Prüfung wird durch ein Synthesized Attribute im Feature Model realisiert.

**2. Delta-Consistency**

Hier wird überprüft, ob die einzelnen Delta-Operationen tatsächlich auf das aktuelle Core Model angewendet werden können.

Beispiele:

- Eine Add-Operation ist nicht anwendbar, wenn ein Element mit demselben Namen bereits existiert.
    
- Eine Modify-Operation ist nicht anwendbar, wenn das Zielobjekt nicht existiert.
    
- Eine Modify-Operation ist nicht anwendbar, wenn der neue Name bereits durch ein anderes Element verwendet wird.
    

Dazu werden Attribute in der Delta-Grammatik und unterstützende Attribute in den Modellgrammatiken definiert.

Inherited Attributes ermöglichen es, Informationen über das Core Model an die Delta-Knoten weiterzugeben.

**3. Intra-Model und Inter-Model Consistency**

Diese Kategorie umfasst domänenspezifische Konsistenzbedingungen.

Dabei unterscheiden die Autoren:

- **Intra-Model Consistency:** Beziehungen und Bedingungen innerhalb eines einzelnen Modells.
    
- **Inter-Model Consistency:** Beziehungen und Bedingungen zwischen verschiedenen Modellen.
    

Beide Arten von Bedingungen werden durch Attributfunktionen innerhalb der Modellgrammatiken beschrieben.

Für Inter-Model Consistency werden Informationen zwischen unterschiedlichen Teilbäumen über Inherited und Synthesized Attributes ausgetauscht.

### 3.4 Incremental Validation

Ein wesentlicher Vorteil der RAG-basierten Architektur ist die inkrementelle Auswertung.

JastAdd unterstützt eine demand-driven Evaluation mit Caching und Dynamic Dependency Tracking.

Das bedeutet:

- Attribute werden erst berechnet, wenn ihre Werte benötigt werden.
    
- Abhängigkeiten zwischen Attributen und Modellknoten werden dynamisch verfolgt.
    
- Änderungen an einem Modellknoten invalidieren nur die davon abhängigen Attribute.
    
- Bei der nächsten Auswertung werden ausschließlich die betroffenen Attribute neu berechnet.
    

Dadurch kann die Konsistenz der gesamten Multi-Model SPL kontinuierlich während der Modellierung überprüft werden.

---
## 4. Anwendung und Case Study

### 4.1 Electric Door Product Line

Die Autoren demonstrieren ihren Ansatz anhand einer Multi-Model SPL für ein elektrisches Türsystem.

Die Fallstudie umfasst zwei zentrale Modellierungsdomänen:

**State Machine Model**

Beschreibt das Verhalten des Systems.

Es enthält:

- State Machines.
    
- States.
    
- Transitions.
    
- Optionale Trigger-Signale.
    
- Guard Conditions.
    
- Action-Signale.
    

**Component Model**

Beschreibt die strukturelle Architektur.

Es enthält:

- Components.
    
- Input Ports.
    
- Output Ports.
    
- Component Connections.
    

Beide Modelle beschreiben unterschiedliche Aspekte desselben Systems und müssen deshalb miteinander konsistent bleiben.

```
Electric Door SPL
│
├── Component Model
│   ├── Components
│   ├── Ports
│   └── Connections
│
├── State Machine
│   ├── States
│   └── Transitions
│
└── Feature Model
    └── Available Features
```

### 4.2 Grammatikstruktur

Die Fallstudie verwendet insgesamt acht Grammatiken:

1. Eine Grammatik für die State-Machine-Domäne.
    
2. Eine Grammatik für die Component-Domäne.
    
3. Eine Delta-Language-Grammatik für die State-Machine-Domäne.
    
4. Eine Delta-Language-Grammatik für die Component-Domäne.
    
5. Eine Grammatik für das Feature Model.
    
6. Eine Grammatik für die DeltaUniverse.
    
7. Eine Grammatik für die ModelUniverse.
    
8. Eine UnifiedUniverse-Root-Grammatik.
    

Die UnifiedUniverse verbindet alle genannten Modellbereiche zu einer gemeinsamen Struktur.

### 4.3 Feature Model und Deltas

Das Feature Model beschreibt verschiedene Konfigurationsmöglichkeiten des elektrischen Türsystems.

Beispiele:

**Authentication**

- PIN.
    
- Face Recognition.
    

**Security**

- Lockdown.
    
- Intrusion Detection.
    
- Auto-Close.
    

Den Features werden jeweils Deltas zugeordnet, welche Änderungen an den State-Machine- und Component-Modellen durchführen.

Beispielsweise können Deltas:

- States hinzufügen oder verändern.
    
- Transitions hinzufügen oder verändern.
    
- Components hinzufügen oder verändern.
    
- Ports hinzufügen oder verändern.

### 5.4 Konsistenzbedingungen in der Case Study

Die Autoren demonstrieren mehrere konkrete Validierungsregeln.

**A. Feature-product-consistency**

**B. Delta Applicability**

**C. Region-Component Correspondence**

**D. Transition-Signal Correspondence**

### 4.5 Ergebnisse

Die Autoren implementieren die Fallstudie mit JastAdd.

Automatisierte Tests überprüfen unter anderem:

- Die Anwendbarkeit von Delta-Operationen.
    
- Die Region-Component-Korrespondenz.
    
- Die Transition-Signal-Korrespondenz.
    
- Die korrekte Ableitung von Produktvarianten.
    

Alle beschriebenen Prüfungen funktionieren innerhalb der gemeinsamen RAG-Struktur, ohne zusätzliche externe Validierungswerkzeuge zu benötigen.

Die inkrementelle Attributauswertung ermöglicht es, nach lokalen Änderungen nur die transitiv betroffenen Attribute erneut zu berechnen.

Damit demonstriert die Case Study die grundsätzliche Machbarkeit des Ansatzes.

---
## 5. Vorteile des Ansatzes

- Einheitliche Repräsentation
- Reduzierte Toolchain-Fragmentierung     
- Cross-Model Dependencies 
- Relationale Modellierung    
- Inkrementelle Validierung 
- Kontinuierliche Konsistenzprüfung    
- Bidirektionale Konsistenzprüfungen     
- Integration in JastAdd 
- Wiederverwendung von Validierungslogik

---
## 6. Nachteile und Limitationen

- Abhängigkeit von einem gemeinsamen technischen Formalismus
- Manuelle Definition der Attributfunktionen
- Skalierbarkeit noch nicht ausreichend untersucht
- Begrenzte Case Study
- Semantische Analyse noch ausbaufähig
- Delta Language Generation noch nicht integriert
