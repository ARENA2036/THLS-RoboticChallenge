# <img width="167" height="64" alt="image" src="https://github.com/user-attachments/assets/d5a218b1-63be-4bd2-b6e7-704efeb2d228" />

**smartCable GmbH** ist ein innovatives Software- und Engineering-Unternehmen mit Sitz in Erlangen. 

Mit über 20 Jahren Erfahrung entwickelt smartCable leistungsstarke Software-Lösungen für die Entwicklung und Fertigungsvorbereitung von Kabelbäumen. Das Unternehmen unterstützt Automobilhersteller und Zulieferer bei der Bewältigung der zunehmenden Komplexität moderner Bordnetze durch durchgängige digitale Prozesse und einen einheitlichen digitalen Zwilling des Leitungssatzes.

**Website**: [www.smartcable.de](https://www.smartcable.de)

---

Der Beitrag von **SmartCable** zur **Robotik Challenge 2027** des **Transformations-Hub Leitungssatz** (gefördert vom BMWK) ist in diesem Repository hinterlegt zur transparenten Bereitstellung der Challenge-Daten und Förderung des offenen Innovationsaustauschs.

Ziel der Challenge ist die Entwicklung innovativer, robotergestützter Lösungen für die (teil-)automatisierte Montage von Leitungssätzen (Wire Harness). 

SmartCable stellt als **Spezialist für digitales Kabelbaum-Engineering** das realistische **digitale Modell** des für die Challenge verwendeten Leitungssatzes sowie die zugehörigen technischen Unterlagen bereit.

<img width="3815" height="2032" alt="image" src="https://github.com/user-attachments/assets/cb173a53-4a0d-457f-8260-4931b1bdd8d9" />

---

## Dateien

| Datei | Typ | Beschreibung | Link |
|-------|-----|-------------|------|
| **`README.md`** | Markdown | Diese Projektdokumentation | [Öffnen](README.md) |
| **`smartCable_LSRC4_BOM_V23.xlsx`** | Excel | **Bill of Materials (Stückliste)** – Auflistung aller Komponenten inkl. Mengen und Artikelnummern | [Herunterladen](smartCable_LSRC4_BOM_V23.xlsx) |
| **`smartCable_LSRC4_KBL_V23.kbl`** | KBL | Kabelbaum-Engineering-Daten (Version 1) – Vollständiges digitales Modell des Leitungssatzes | [Herunterladen](smartCable_LSRC4_KBL_V23.kbl) |
| **`smartCable_LSRC4_Konfiguration_V23.xlsx`** | Excel | Konfigurationsdatei – Detaillierte technische Parameter und Einstellungen | [Herunterladen](smartCable_LSRC4_Konfiguration_V23.xlsx) |
| **`smartCable_LSRC4_Leitungssatzzeichnung_V23.pdf`** | PDF | **Leitungssatzzeichnung** – Technische Zeichnung des gesamten Kabelbaums | [Öffnen](smartCable_LSRC4_Leitungssatzzeichnung_V23.pdf) |
| **`smartCable_LSRC4_Systemplan_V23.pdf`** | PDF | **Systemplan** – Übersichtliche Darstellung des Gesamtsystems und der Komponentenverbindungen | [Öffnen](smartCable_LSRC4_Systemplan_V23.pdf) |
| **`smartCable_LSRC4_WireList_V23.xlsx`** | Excel | **Wire List** – Detaillierte Liste aller Drähte mit Längen, Querschnitten, Farben und Enden | [Herunterladen](smartCable_LSRC4_WireList_V23.xlsx) |

---

SmartCable liefert mit diesen Dateien die notwendige digitale Grundlage für die teilnehmenden Robotik-Teams.

## Tooling

Für die Erstellung des Modells wurde das SmartCable-eigene Manufacturing-Tool „**MS_Cable**“ eingesetzt, welch auf der CAD-Plattform MicroStation CONNECT Edition basiert. Es ermöglicht eine durchgängige digitale Erstellung aller für die Fertigung von Kabelsätzen 
erforderlicher Dokumente. 

Eingabedaten werden flexibel aus KBL-, VEC-Formaten oder direkt aus **V5Harness** importiert. Erweiterbare Wissenskataloge unterstützen die Validierung, das generative Design sowie die Arbeitsplanung.

Das System erzeugt maßstäbliche Darstellungen und generiert Fertigungsanweisungen auf Basis standardisierter Zeitkataloge. Darüber hinaus erfolgt eine automatische Berechnung der Herstellkosten unter Berücksichtigung 
von Material- und Fertigungsaufwand.

**MS_Cable** erstellt NC-Daten sowie Prüfdaten für elektrische Tests. Die Arbeitsplanung nutzt Ergebnisse aus der Fertigungssimulation und verteilt die Arbeitsschritte effizient auf einzelne Stationen.

Das generative Design ergänzt automatisch notwendige Zusatzmaterialien – sowohl für das Produkt selbst als auch für den Fertigungsprozess.

---

**Weitere Informationen:**  
[Transformations-Hub Leitungssatz](https://www.leitungssatz-hub.de)  
[ARENA2036](https://arena2036.de)  
[smartCable GmbH](https://www.smartcable.de)

---

*Dieses Repository dient der transparenten Bereitstellung der Challenge-Daten und fördert den offenen Innovationsaustausch.*
