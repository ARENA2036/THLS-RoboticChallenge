# Bedienungsanleitung Leitungssatz-Viewer

## 1 Überblick

Der Leitungssatz-Viewer zeigt einen Kabelbaum aus KBL- oder VEC-Daten, prüft die Daten und plant daraus Legebrett, Entnahmetafel und Montageablauf mit Zeiten und Kosten. Diese Anleitung beschreibt Version 4.0.

**Was der Viewer kann**

- KBL (VDA 4964) und VEC (VDA 4968) laden, anzeigen und in beide Formate exportieren.
- Daten prüfen: Struktur, Referenzen, Platzhalter, Leitungsrouten, Längen; XSD-Prüfberichte zuordnen.
- Legebrett und Entnahmetafel als Planungsentwurf anlegen, bearbeiten und speichern.
- Den Montageablauf Schritt für Schritt abspielen und Zeiten sowie Kosten je Stück und Los berechnen.
- Den Leitungssatz als Verwaltungsschale (AASX) exportieren und wieder einlesen.

**Was der Viewer nicht ist**

- Kein CAD- oder Konstruktionswerkzeug; Lagen auf dem Legebrett sind schematisch.
- Keine Freigabe: Ergebnisse sind Planungsstände, keine Konstruktions-, Fertigungs-, Beschaffungs- oder Roboterfreigabe.
- Keine Online-Anwendung: alle Dateien bleiben auf Ihrem Rechner.

<img width="1080" height="1120" alt="image" src="https://github.com/user-attachments/assets/1df59d56-430b-4e25-a636-10a1fefca37c" />


## 2 Start und Systemvoraussetzungen

Sie brauchen nur einen aktuellen Browser; der Viewer ist eine einzelne HTML-Datei ohne Installation.

**Voraussetzungen**

- Google Chrome oder Microsoft Edge in aktueller Version. Andere Browser sind nicht geprüft.
- Optional für die XSD-Prüfung: Python 3 mit dem Paket lxml (`python -m pip install lxml`).

**Erster Start mit dem Übungsprojekt**

1. Das ZIP-Paket vollständig entpacken; Ordner nicht umbenennen.
2. `Leitungssatz_Viewer_V4.0.html` per Doppelklick in Chrome oder Edge öffnen.
3. Im Ladefeld *1 · Leitungssatz* auf **Datei laden** klicken und `Projekte/04_Uebungsprojekt/Uebungsleitungssatz_25SR1_ENTWURF.kbl` wählen.
4. Im Ladefeld *2 · Bauteilliste* `Bauteile.csv` laden.
5. Im Ladefeld *3 · Geometrie* `Geometrie.json` laden und die Rückfrage bestätigen.
6. Im Ladefeld *4 · Layout* `Layout.json` laden.
7. Im Ladefeld *5 · Zeiten & Kosten* `Simulation.json` laden.
8. Reiter **5 · Montage** öffnen und **▶ Abspielen** drücken.

Im Übungsprojekt ergeben sich 2,92 Minuten serielle Zeit (175 s), 3,76 € Material und 8,26 € Gesamtkosten je Gutstück. Weichen Ihre Werte ab, ist eine Datei nicht oder in falscher Reihenfolge geladen.

## 3 Oberfläche im Überblick

Die Oberfläche ist von oben nach unten aufgebaut: Datenstand und Exporte, fünf Ladefelder, Kennzahlen, Arbeitsreiter mit Arbeitsbereich und rechts eine Seitenleiste.

| Bereich | Inhalt | Zweck |
| --- | --- | --- |
| Kopfzeile | Name und Version | Zeigt Version 4.0 und den Hinweis „Arbeitsstand, keine Fertigungsfreigabe“ |
| Datenstand-Leiste | Auswahl *Datenstand*, **Original exportieren**, **KBL exportieren**, **VEC exportieren**, **AASX exportieren**, **AASX importieren**, **Alles schließen** | Zwischen geladenen Leitungssätzen wechseln und exportieren |
| Ladefelder 1–5 | Leitungssatz, Bauteilliste, Geometrie, Layout, Zeiten & Kosten | Dateien einzeln laden oder austauschen; Status „Geladen“ mit Dateiname |
| Statuszeile | Meldung der letzten Aktion | Zeigt Erfolg, Hinweise oder den Grund einer Ablehnung |
| Kennzahlen | Schnittstellen, Verbindungen, Segmente | Schneller Plausibilitätscheck nach dem Laden |
| Reiter 1–5 | Übersicht, Daten prüfen, Legebrett, Entnahmetafel, Montage | Die Arbeitsschritte (Abschnitt 5) |
| Technische Details … | Auswahlliste rechts neben den Reitern | Tabellen der Rohdaten, Zeiten und Kosten, Verwaltungsschale (siehe unten) |
| Seitenleiste | „Was ist noch offen?“ bzw. Objektinspektor | Offene Punkte; nach Klick auf ein Objekt dessen Eigenschaften und Original-XML |
| Fußzeile | Herausgeber, Förderung, Lizenz | Aufklappbar: Lizenz und Haftungsausschluss |

**Die Auswahl „Technische Details …“**

Diese Liste öffnet Tabellenansichten für Fachleute. Ein Klick auf eine Zeile zeigt das Objekt im Objektinspektor.

| Eintrag | Zeigt |
| --- | --- |
| Stecker | Steckervorkommen mit Teilenummer, Kammeranzahl und Knoten |
| Pins | Kontaktpunkte: Stecker, Kammer, Leitung, Kontaktteil |
| Leitungen | Verbindungen mit Signal, Querschnitt, Länge, Route und Endpunkten |
| Knoten | Topologieknoten mit Koordinaten und zugeordneten Bauteilen |
| Segmente | Segmente mit Start, Ende und Länge |
| Mechanik | Befestigungen, Tüllen und Schutzbereiche mit Lage auf dem Segment |
| Teile / BOM | Stückliste aus den Teiledefinitionen der Leitungssatzdatei mit Vorkommen |
| Vorkommen | Alle Bauteilvorkommen der Datei |
| Vergleich | Gegenüberstellung zweier geladener Datenstände |
| XML / Daten | Die geladene Datei als Text; bei VEC die überführte KBL |
| Bauteilliste extern | Inhalt der geladenen CSV-Bauteilliste |
| Zeiten & Kosten | Kalkulation und Bearbeitung der Zeit- und Kostensätze (Abschnitt 6) |
| AAS / AASX | Struktur der zuletzt exportierten oder importierten Verwaltungsschale |

## 4 Dateien laden

Laden Sie immer zuerst den Leitungssatz in Feld 1; alle anderen Dateien beziehen sich auf ihn. Mit **Austauschen** ersetzen Sie eine Zusatzdatei, ohne den Rest neu zu laden.

| Feld | Dateien | Pflicht | Hinweis |
| --- | --- | --- | --- |
| 1 · Leitungssatz | .kbl, .vec, .xml, Projekt-.json | ja | KBL 2.3 bis 2.5, VEC 2.x; **Weitere KBL laden** öffnet einen zweiten Datenstand |
| 2 · Bauteilliste | .csv (Semikolon) | für Kosten | Mengen, Preise, Fertigungsumfang, optional CO2-Faktor `pcf_kgco2e` |
| 3 · Geometrie | .json | nein | Lage von Knoten und Steckern; setzt ein bestehendes Layout zurück |
| 4 · Layout | .json | nein | Legebrett und Entnahmetafel; nach der Geometrie laden |
| 5 · Zeiten & Kosten | Simulation.json | für Kosten | Zeiten je Vorgang, Stundensätze, Losparameter |

**Empfohlene Reihenfolge:** Leitungssatz → Bauteilliste → Geometrie → Layout → Zeiten & Kosten.

<img width="1344" height="738" alt="image" src="https://github.com/user-attachments/assets/0bf1bed3-88c5-41af-851d-d30009aa2754" />

**VEC-Dateien**

- Eine VEC-Datei laden Sie wie eine KBL in Feld 1. Der Viewer überführt sie beim Laden in ein internes KBL-2.5-Modell; die Originaldatei bleibt unverändert.
- Die Datenzeile zeigt dann „VEC 2.0.0 · für die Anzeige in KBL 2.5 überführt“.
- Inhalte, die nicht abgebildet werden konnten (z. B. Varianten oder Schutzbereiche über mehrere Segmente), stehen unter *Daten prüfen* als Importhinweise.
- Stammen Bauteilliste und Zeitmodell aus der KBL-Fassung desselben Leitungssatzes, fragt der Viewer wegen des anderen Dateinamens nach. Nach dem Bestätigen müssen Sie die Vollständigkeit der Bauteilliste erneut bestätigen; bis dahin zeigt der Viewer die Gesamtkosten als „offen“.

**Bauteillisten aus Excel**

- Speichern Sie als „CSV UTF-8 (durch Trennzeichen getrennt)“. Normale Excel-CSV in Windows-1252 wird erkannt; die Statuszeile bittet dann, Umlaute zu kontrollieren.
- Dezimalzeichen Komma oder Punkt sind erlaubt, Tausendertrennzeichen nicht.
- Deutsches Excel macht aus „1.2“ ein Datum („01. Feb“). Formatieren Sie Preisspalten als Text oder verwenden Sie das Komma.
- Pflichtspalten zeigt die Vorlage `Vorlagen/Bauteile.csv`.

**Mehrere Datenstände**

Weitere Leitungssätze laden Sie über **Weitere KBL laden**; die Auswahl *Datenstand* schaltet um. **Alles schließen** entfernt alle Datenstände aus dem Browser.

## 5 Arbeitsschritte 1–5

Die fünf Reiter folgen dem Weg von den Daten zur Montage; jeder Reiter arbeitet auf dem aktiven Datenstand.

### 5.1 Übersicht

Die Übersicht zeigt die Topologie: Stecker als Quadrate, Knoten als Punkte, Schutzbereiche gold, Befestigungen und Tüllen als Raute.

- **Zoom:** Mausrad oder **−** / **+**; **Einpassen** zeigt den ganzen Leitungssatz.
- **Verschieben:** Darstellung mit gedrückter Maustaste ziehen.
- **Leitungsroute wählen …** hebt den Weg einer Leitung rot hervor.
- **Anklicken** eines Steckers oder Segments zeigt Details und Original-XML in der Seitenleiste.
- **Darstellungsoptionen und SVG-Export:** Ansicht (automatisch, Topologie schematisch, Koordinatenprojektion), Projektionsebene (XY, XZ, YZ, ISO) und Export der Grafik als SVG.
- Die Knöpfe **Bauteilliste** und **Zeiten & Kosten** springen direkt in die zugehörigen Tabellen.

### 5.2 Daten prüfen

Dieser Reiter ist die Qualitätsanzeige: Er listet alle Befunde und fasst oben zusammen, was noch offen ist.

- **Zusammenfassung:** XSD-Status, Herkunft der Geometrie, offene Leitungsrouten, Segment-Sollwerte und Anzahl der Importhinweise.
- **Befundliste:** Spalten Bewertung, Objekt, Befund. Der Filter wählt *Alle Befunde*, *Route prüfen*, *Layout prüfen* oder *Importhinweise*; das Suchfeld filtert nach Text.
- **Befunde exportieren** speichert die Liste als CSV.
- **XSD-Prüfbericht laden** ordnet einen Bericht des Prüfskripts zu (Abschnitt 7).

Geprüft werden unter anderem: wohlgeformtes XML ohne DTD, eindeutige IDs, auflösbare Verweise, Versionskennung und Namespace, Platzhalter wie /NULL und NaN, fehlende Längen, durchgängige Leitungsrouten von Stecker zu Stecker und Längenabweichungen im Layout gegenüber der Toleranz. Befunde sind Hinweise zur Klärung, keine Freigabe.

### 5.3 Legebrett

Im Legebrett-Editor legen Sie fest, wo Knoten, Stecker und Befestigungen auf dem Montagebrett liegen.

1. Brettgröße (**Breite mm**, **Höhe mm**), **Raster mm**, **Einrasten** und **Toleranz ± mm** einstellen.
2. Knoten mit der Maus ziehen oder in der Tabelle numerisch positionieren.
3. Ein Segment auswählen und Zwischenpunkte ergänzen, um Knicke für Platz auf dem Brett einzufügen; die Topologie bleibt dabei unverändert.
4. Die *Segmentlängenprüfung* vergleicht die gezeichnete Länge mit dem Sollwert; Abweichungen über der Toleranz erscheinen orange.
5. **Layout JSON speichern** sichert Legebrett und Entnahmetafel gemeinsam; **Layout laden** lädt einen Stand zurück.

**Startlayout** setzt den Entwurf zurück. **SVG exportieren**, **CSV exportieren** und **Knoten-CSV** geben Zeichnung und Koordinaten aus.

### 5.4 Entnahmetafel

Die Entnahmetafel zeigt, wie eine Schneid-Crimp-Steck-Maschine die bestückten Gehäuse ausgibt: je Steckervorkommen ein Nest auf der Tafel.

- Tafelgröße, Raster und Einrasten wie beim Legebrett einstellen.
- Nester verschieben, in der Größe ändern und drehen; der Pfeil ist eine frei gewählte Orientierungsmarke.
- Die *Nestliste* zeigt Platz, Stecker, Teilenummer, Mittelpunkt und Winkel.
- Nestmaße sind Platzhalter; die Rechteckprüfung ersetzt keine Greifer- oder Kollisionsprüfung.

### 5.5 Montage

Die Montage spielt den Ablauf Schritt für Schritt ab und zeigt Legebrett und Entnahmetafel synchron dazu.

- Die Phasenknöpfe **1 · Vorbereitung**, **2 · Kontaktieren & Verlegen**, **3 · Bündeln & Schützen** und **4 · Prüfen** springen an den Anfang der Phase.
- **◀ Zurück**, **▶ Abspielen**, **Weiter ▶** und **⏮ Anfang** steuern den Ablauf; das Zahlenfeld springt zu einem Schritt.
- Farben: orange ist der aktuelle Vorgang, türkis bereits durchlaufene Routen und Plätze, grau der Rest.
- Unter **Einzelschritte, Zeitannahmen und Export**: *Tempo* (1× bis 25×), *Reihenfolge* der Leitungen (Quelldatei, Signal / ID, viele Segmente zuerst), die Schritttabelle mit Prüfpunkt und Zeitannahme, Filter *Nur aktuelle Phase* sowie der Export als **Montageplan CSV** und **Prozessmodell JSON**.

Der Ablauf ist ein serieller Entwurf ohne Parallelisierung und keine Roboterbahn.

## 6 Zeiten und Kosten, CO2-Fußabdruck

Die Kalkulation verbindet Bauteilliste und Zeitmodell; sie öffnet über **Zeiten & Kosten** in der Übersicht oder über *Technische Details …*.

**Kennzahlen**

| Kennzahl | Bedeutung |
| --- | --- |
| Serielle Zeit / Ansatzstück | Summe aller Vorgangszeiten für ein Stück, ohne Parallelisierung |
| Fertigung ohne Material / Gutstück | Personal, Maschine, Rüsten und Fixkosten je fehlerfreiem Stück |
| Material-Teilsumme / Ansatzstück | Summe aus Menge × Preis der Bauteilliste |
| Gesamtkosten / Gutstück | Fertigung und Material inklusive Ausschuss und Gemeinkosten |

**Zeiten und Sätze bearbeiten**

1. *Zeiten und Stundensätze bearbeiten* aufklappen und je Phase Sekunden pro Vorgang sowie Personal- und Maschinensatz eintragen.
2. Unter *Losparameter* Gutstücke je Los, Ausschuss, Rüstzeit, Rüstkosten, Fixkosten und Gemeinkosten setzen.
3. **Simulation speichern** schreibt die geänderten Werte als neue Simulation.json; **Ergebnis JSON** speichert die Kalkulation.

Ohne Zeitdatei erzeugt **Leere Simulationsvorlage** einen Ausgangspunkt. Der Viewer rechnet die Gesamtkosten erst, wenn die Vollständigkeit der Bauteilliste bestätigt ist; vorher steht dort „offen“.

**Tipp zur Kalibrierung:** Mit gleichen Zeiten für alle Vorgänge beginnen, das Ergebnis mit einer gemessenen Montagezeit vergleichen, dann die Phasen verfeinern und nach großen, mittleren und kleinen Umfängen spreizen. Nach 10 bis 20 Leitungssätzen entsteht eine belastbare Grundlage.

**CO2-Fußabdruck**

- Tragen Sie in der Bauteilliste in der Spalte `pcf_kgco2e` den Faktor in kg CO2e je Mengeneinheit ein.
- Optional ergänzt `process_pcf_kgco2e_per_piece` in der Simulation.json einen Prozessanteil je Stück.
- Der Viewer summiert Menge × Faktor und schreibt das Ergebnis in das Submodell *CarbonFootprint* der AASX, zusammen mit einer Erläuterung der Datenlage.
- Die Faktoren im Übungsprojekt sind fiktiv; das Ergebnis ist eine vereinfachte Abschätzung, keine verifizierte Studie nach ISO 14067.

## 7 XSD-Prüfung

Der Viewer selbst validiert nicht gegen ein XML-Schema. Dafür liegt das Prüfskript `XSD_Pruefung.py` im Paket; es prüft KBL- und VEC-Dateien und schreibt einen Bericht, den der Viewer der geladenen Datei zuordnet.

**Prüfung ausführen**

1. Eine Eingabeaufforderung im Paketordner öffnen.
2. Einmalig lxml installieren: `python -m pip install lxml`
3. Das passende Schema aus dem Ordner `Standards` wählen:

| Datei | Schema |
| --- | --- |
| KBL 2.3 SR-1 | `Standards/kbl23_sr1.xsd` |
| KBL 2.5 SR-1 | `Standards/kbl2.5-sr1.xsd` (zusätzlich `kbl2.5-sr1-strict.xsd` für Referenzprüfung) |
| VEC 2.0.0 | `Standards/vec_2.0.0.xsd` (zusätzlich `vec_2.0.0-strict.xsd` für Referenzprüfung) |

4. Prüfung starten, zum Beispiel:

```
python XSD_Pruefung.py Projekte/04_Uebungsprojekt/Uebungsleitungssatz_25SR1_ENTWURF.kbl Standards/kbl2.5-sr1.xsd
```

5. Das Skript meldet *XSD-konform* oder listet die Fehler mit Zeilennummer und legt neben der geprüften Datei den Bericht `<Dateiname>.XSD_Pruefbericht.json` ab; mit `-o <Pfad>` wählen Sie einen anderen Ablageort.
6. Im Viewer unter **Daten prüfen** oder in der Seitenleiste **XSD-Prüfbericht laden** wählen und den Bericht öffnen.

**Wie der Viewer den Bericht zuordnet**

- Der Bericht enthält eine SHA-256-Prüfsumme der geprüften Datei. Der Viewer übernimmt ihn nur, wenn die Prüfsumme zur geladenen Datei passt.
- Ändert sich die Datei auch nur um ein Zeichen, gilt der Bericht als veraltet und der Status fällt auf „nicht geprüft“ zurück.
- Bei VEC-Dateien bezieht sich der Bericht auf die VEC-Originaldatei, nicht auf die intern überführte KBL.

Eine bestandene XSD-Prüfung belegt nur die formale Struktur, nicht die fachliche Richtigkeit oder Herstellbarkeit.

## 8 Export und Import: KBL, VEC, AASX

Alle Exporte beziehen sich auf den aktiven Datenstand und werden als Download im Browser gespeichert.

| Knopf | Ergebnis | Hinweis |
| --- | --- | --- |
| Original exportieren | Die geladene Datei unverändert | Zur Weitergabe der Quelle |
| KBL exportieren | KBL-Datei | Bei KBL-Quelle das Original; bei VEC-Quelle die überführte KBL 2.5 als `<Name>_aus_VEC.kbl` |
| VEC exportieren | VEC-Datei | Bei VEC-Quelle das Original; bei KBL-Quelle eine neu erzeugte VEC 2.0.0 |
| AASX exportieren | Verwaltungsschale als .aasx | Enthält Leitungssatz und alle geladenen Zusatzdateien |
| AASX importieren | Lädt eine .aasx | Stellt den Leitungssatz samt Zusatzdateien wieder her |

### 8.1 Umwandlung zwischen KBL und VEC

Die Umwandlung erhält Teile, Verbindungen, Stecker- und Kontaktbelegung, Topologie mit Knoten und Segmenten, Leitungsrouten, Schutzbereiche und Befestigungen. Im Test mit allen vier Beispielprojekten blieben diese Mengen bei KBL → VEC → KBL gleich, und alle Dateien bestanden die XSD-Prüfung.

Grenzen, die Sie kennen sollten:

- Ziel ist VEC 2.0.0; neuere Fassungen (2.1, 2.2) lassen sich laden, sofern sie die verwendeten Elemente nutzen, werden aber nicht erzeugt.
- Z-Koordinaten, Varianten und Module sowie herstellerspezifische Erweiterungen werden nicht übertragen.
- Lageangaben, für die VEC keine direkte Entsprechung hat (z. B. Ausrichtung einer Befestigung), stehen als CustomProperty `KBL:…` in der VEC.
- Unbekannte Einheiten werden als „Piece“ exportiert und als Hinweis gemeldet.
- Prüfen Sie eine umgewandelte Datei vor der Weitergabe mit dem Prüfskript (Abschnitt 7) und, wenn möglich, im Zielwerkzeug.

### 8.2 AASX-Export

1. Leitungssatz und gewünschte Zusatzdateien laden.
2. **AASX exportieren** klicken. Der Dialog fragt die Basis-IRI für die Kennungen, den Hersteller für das Typenschild mit Anschrift (Straße, Hausnummer, PLZ, Ort, Ländercode nach ISO 3166-1), die Methode für den CO2-Fußabdruck (z. B. ISO 14067, PACT, Catena-X) und den Dokumentstatus (InReview oder Released) ab. Nennt die KBL eine Firma, zeigt der Dialog sie als Hinweis. Die Eingaben merkt sich der Browser für den nächsten Export; die Kennungen bildet der Viewer aus Basis-IRI, Teilenummer und Version des Leitungssatzes.
3. **Exportieren** speichert die .aasx; der Reiter *Technische Details → AAS / AASX* zeigt die Struktur.

Die Verwaltungsschale enthält diese Submodelle:

| Submodell | Inhalt |
| --------- | ------ |
| [Digital Nameplate (IDTA 02006-4-0)](https://github.com/admin-shell-io/submodel-templates/tree/main/published/Digital%20nameplate/4/0) | Identifikation: Hersteller, Bezeichnung, Teilenummer, Version, Seriennummer |
| [Handover Documentation (IDTA 02004-2-0)](https://github.com/admin-shell-io/submodel-templates/tree/main/published/Handover%20Documentation/2/0) | Die Originaldateien (KBL/VEC, Bauteilliste, Geometrie, Layout, Simulation) als Dokumente |
| [Technical Data (IDTA 02003-2-0)](https://github.com/admin-shell-io/submodel-templates/tree/main/published/Technical_Data/2/0) | Kennwerte: Anzahl Stecker, Leitungen, Segmente, Gesamtlänge, Quellformat |
| [Hierarchical Structures (IDTA 02011-1-1)](https://github.com/admin-shell-io/submodel-templates/tree/main/published/Hierarchical%20Structures%20enabling%20Bills%20of%20Material/1/1) | Stückliste (BOM) mit Mengen und Teilenummern |
| [Carbon Footprint (IDTA 02023-1-0)](https://github.com/admin-shell-io/submodel-templates/tree/main/published/Carbon%20Footprint/1/0) | CO2-Abschätzung aus der Bauteilliste (siehe Abschnitt 6) |
| [Process Parameters (IDTA 02031-1)](https://github.com/admin-shell-io/submodel-templates/tree/main/published/Process%20Parameters%20Type/1/0) | Montageablauf nach Produkt-Prozess-Ressource mit Schritten, Zeiten und Ressourcen; ProcessBoM verweist auf die Stückliste |

### 8.3 AASX-Import

**AASX importieren** wählen und die Datei öffnen. Der Viewer liest die hinterlegten Originaldateien aus den Handover-Dokumenten und lädt sie in die passenden Felder. AASX-Dateien ohne diese Dokumente werden angezeigt, aber nicht als Leitungssatz geöffnet.

## 9 Fehlerbehebung und häufige Fragen

| Problem | Ursache | Abhilfe |
| --- | --- | --- |
| Datei wird abgelehnt, Meldung „DTD/Entity nicht erlaubt“ | Die Datei enthält eine DOCTYPE-Deklaration; der Viewer blockiert sie aus Sicherheitsgründen | DOCTYPE im Quellwerkzeug abschalten oder aus der Datei entfernen |
| „Kein KBL\_container oder VecContent gefunden“ | Keine Leitungssatzdatei oder unbekannter Wurzelknoten | Export im Quellwerkzeug als KBL oder VEC wiederholen |
| Zusatzdatei wird mit Rückfrage geladen | Feld `source_file` in CSV/JSON nennt eine andere Leitungssatzdatei | Zugehörigkeit prüfen und bestätigen oder passende Datei wählen |
| Gesamtkosten zeigen „offen“ | Bauteilliste fehlt, Positionen ohne Preis oder Vollständigkeit nicht bestätigt | Fehlende Preise ergänzen und Vollständigkeit in *Zeiten & Kosten* bestätigen |
| Umlaute falsch dargestellt | CSV in Windows-1252 gespeichert | Als „CSV UTF-8“ speichern und neu laden |
| Preise wie „01. Feb“ | Excel hat Dezimalwerte als Datum interpretiert | Spalte als Text formatieren, Komma als Dezimalzeichen verwenden |
| Leitungsrouten offen | Segmentkette einer Leitung reicht nicht von Stecker zu Stecker | Unter *Daten prüfen → Route prüfen* betroffene Leitung ansehen und Quelle korrigieren |
| Layout passt nicht mehr | Geometrie nach dem Layout geladen | Erst Geometrie, dann Layout laden |
| XSD-Status „nicht geprüft“ trotz Bericht | Bericht gehört zu einer anderen Dateifassung (Prüfsumme) | Prüfung für die aktuelle Datei wiederholen |
| Nach Neustart sind die Daten weg | Der Viewer speichert nichts dauerhaft im Browser | Layout, Simulation und AASX vor dem Schließen speichern |

**Häufige Fragen**

**Werden meine Daten hochgeladen?** Nein. Der Viewer läuft vollständig lokal im Browser und lädt keine Inhalte aus dem Internet.

**Kann ich die VEC-Datei direkt in mein E-CAD-Werkzeug laden?** Die erzeugte VEC ist XSD-konform zu 2.0.0. Ob das Zielwerkzeug alle Inhalte übernimmt, hängt vom Werkzeug ab; prüfen Sie es mit einer Testdatei.

**Warum stimmen meine Zeiten nicht mit der Fertigung überein?** Das Zeitmodell ist ein Ansatz je Vorgang. Kalibrieren Sie es mit gemessenen Zeiten (Abschnitt 6).

**Kann ich mehrere Varianten eines Leitungssatzes vergleichen?** Laden Sie beide über **Weitere KBL laden** und wählen Sie *Technische Details → Vergleich*. Der Abgleich erfolgt über gleiche IDs.

**Ist das Ergebnis eine Fertigungsfreigabe?** Nein. Alle Ergebnisse sind Planungsentwürfe und müssen fachlich geprüft werden.

## 10 Lizenz, Haftung und Kontakt

**Herausgeber**

ARENA2036 e.V., Transformationshub Bordnetz. Gefördert durch das Bundesministerium für Wirtschaft und Energie (BMWE), Förderkennzeichen 16THB1003A.

**Lizenzen**

| Bestandteil | Lizenz |
| --- | --- |
| Software (HTML-Viewer, Prüfskript) | EUPL-1.2 (Copyleft) |
| Beispieldaten, Vorlagen und Dokumentation | CC BY-SA 4.0 |
| XML-Schemas KBL und VEC im Ordner `Standards` | Lizenz des Herausgebers prostep ivip (MIT-Lizenzhinweis in den Dateien) |

Die Spezifikationen VDA 4964 (KBL) und VDA 4968 (VEC) sind Eigentum von VDA und prostep ivip; der Viewer enthält keine Texte dieser Spezifikationen. Hersteller-, Produkt- und Werkzeugnamen gehören ihren Inhabern und dienen nur der Bezeichnung.

**Haftungsausschluss**

Der Viewer wird ohne Gewähr bereitgestellt. Ergebnisse sind Planungsentwürfe und ersetzen weder eine Konstruktions-, Fertigungs- oder Beschaffungsfreigabe noch eine Sicherheits- oder Normprüfung. Der vollständige Text steht in `LIZENZ_UND_HAFTUNG.txt` und in der aufklappbaren Fußzeile des Viewers.

**Kontakt**

Markus Rentschler, ARENA2036 e.V., Pfaffenwaldring 19, 70569 Stuttgart, markus.rentschler@arena2036.de

Rückmeldungen zu Fehlern und Wunschfunktionen bitte mit Viewer-Version, Browser und, wenn möglich, einer neutralisierten Beispieldatei.
