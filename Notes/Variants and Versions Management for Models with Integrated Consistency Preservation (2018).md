---
Authoren: Sofia Ananieva, Erik Burger, Heiko Klare, Ralf Reussner
Thema: Gemeinsame Verwaltung von Varianten und Versionen sowie die automatisierte Konsistenzerhaltung
Jahr: "2018"
Source: "[[Variants and Versions Management for Models with Integrated Consistency Preservation.pdf]]"
tags:
  - softwareecosystems
  - softwareproductlines
  - ecore
  - deltamodeling
  - multimodeling
---
## 1. Problem

Moderne Softwaresysteme werden häufig durch mehrere Modelle beschrieben, die unterschiedliche Sichten auf dasselbe System darstellen (Multi-View Modeling). Zwischen diesen Modellen bestehen Abhängigkeiten, weshalb Änderungen in einer Sicht entsprechende Änderungen in anderen Sichten erfordern.

Zusätzlich müssen Software Product Lines sowohl Variabilität (verschiedene Varianten) als auch Evolution (verschiedene Versionen) unterstützen. Die Kombination dieser Aspekte macht die Sicherstellung der Modellkonsistenz komplex.

## 2. Approach

Die Autoren stellen VaVe (Variants and Versions Management) vor. Der Ansatz erweitert das Framework Vitruvius um die gemeinsame Verwaltung von Varianten und Versionen sowie die automatisierte Konsistenzerhaltung.

Änderungen werden durch Delta Operations (Add, Change, Remove) beschrieben. Vitruvius verwendet diese Änderungen, um abhängige Modelle automatisch zu aktualisieren und ihre Konsistenz zu erhalten.

## 3. Main Idea

Die zentrale Idee besteht darin, Variabilität und Evolution gemeinsam mit der Konsistenzerhaltung zwischen verschiedenen Modellsichten zu verwalten.

VaVe unterscheidet zwei Dimensionen:

- Variability in Space: Verschiedene Varianten eines Systems.
- Variability in Time: Verschiedene Versionen eines Systems.

Durch die Kombination beider Dimensionen können Entwickler unterschiedliche Systemkonfigurationen erstellen. Änderungen an einer Variante oder Version werden mithilfe der Konsistenzmechanismen von Vitruvius auf abhängige Modelle übertragen.

---
→ Der Ansatz basiert jedoch nicht auf Grammarware und verwendet keine grammatikbasierte Spezifikation statischer Semantik. Er stellt daher einen alternativen Ansatz zur Konsistenzverwaltung dar.