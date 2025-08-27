# Windkraft-Standortanalyse im Harz (GIS-Projekt)

##  Projektbeschreibung

Dieses GIS-Projekt untersucht geeignete Standorte für die Errichtung von Windkraftanlagen im Harz. Ziel ist es, auf Grundlage technischer, topografischer und gesetzlicher Kriterien besonders geeignete Flächen zu identifizieren.

##  Projektziel

- Ausschluss ungeeigneter Flächen (Ausschlussgebiete)
- Bewertung der verbleibenden Flächen hinsichtlich ihrer Eignung
- Erstellung eines Eignungsindexes zur Priorisierung potenzieller Standorte

## Verwendete Tools

- ArcGIS Pro – Geoverarbeitung, Rasteranalyse, ModelBuilder
- Layout-Design für Kartenerstellung

##  Datenquellen

- BKG (VG250, DLM1000) – Verwaltungsgrenzen, Siedlungsflächen, Schutzgebiete
- Global Wind Atlas – Windgeschwindigkeit in 100 m Höhe
- WorldClim / SRTM – Höhenmodell (DEM) zur Berechnung von Höhe & Hangneigung
- Eigene Modellierung basierend auf Ausschlussregeln (Buffer-Analysen)

##  Methodik

1. Ausschlussanalyse:  
   - Entfernungspuffer zu Siedlungen, Straßen, Bahnlinien  
   - Ausschluss von Schutzgebieten (Natur-, Landschafts- und Wasserschutz)  
   → Ergebnis: sogenannte *Ausschlussgebiete*

2. Eignungsbewertung:  
   - Bewertung der verbleibenden Flächen anhand:  
     - Windgeschwindigkeit (≥ 5.5 m/s)  
     - Höhe über NN  
     - Hangneigung (≤ 15°)  
   - Normalisierung und Gewichtung der Kriterien zur Berechnung eines Eignungsindexes  
   → Ergebnis: abgestufte Eignungsklassen (1.6–4)

##  Ergebnis

Die resultierende Karte visualisiert Flächen im Harz, die sich besonders gut für die Errichtung von Windkraftanlagen eignen. Der Eignungsindex erlaubt eine priorisierte Betrachtung der besten Standorte.

##  Hinweise

Der vollständige Projektbericht sowie die zugrunde liegenden GIS-Daten können auf Anfrage bereitgestellt werden.