# Produkt-Spezifikation: Anpacken

## 1. Produktziel

Anpacken unterstützt Menschen dabei, Aufgaben zu beginnen und in kleinen, machbaren Schritten umzusetzen.

**Leitprinzip:**
- Einstieg vor Optimierung
- kleine Erfolgserlebnisse
- spontane Motivation sofort nutzbar machen

## 2. Zielgruppe

- Menschen mit Prokrastination
- Menschen mit depressiver Symptomatik oder niedriger Motivation
- Menschen, die starten wollen, aber regelmäßig am Einstieg scheitern

## 3. Grundprinzipien der UX

- Große Aufgaben werden in kleine, klar definierte Schritte zerlegt.
- Komplexität wird aktiv reduziert.
- Entscheidungen im Moment des Starts werden minimiert.
- Die Hauptansicht zeigt nur wenige, relevante Inhalte gleichzeitig.

## 4. Kernfunktionen

### 4.1 Aufgaben anlegen

Jede Aufgabe kann enthalten:
- Titel (Pflichtfeld)
- Beschreibung (optional)
- geschätzter realer Zeitaufwand
- gefühlter Zeitaufwand
- Kategorie (optional)

### 4.2 Aufgabenstruktur in drei Ebenen

Jede Aufgabe kann in diese Schritt-Typen unterteilt werden:
- **Mini Start** (~5 Minuten)
- **Kleiner Block** (~15–20 Minuten)
- **Großer Block** (~60+ Minuten)

Die Schrittdefinition erfolgt durch den Nutzer.

### 4.3 Motivations-Button

Zentrale Interaktion:

> **„Ich habe gerade Motivation“**

Beim Drücken wird sofort eine kleine Aufgabe vorgeschlagen.

Quellen für Vorschläge:
- vorhandene Mini-Start-Schritte
- Liste sehr kleiner spontaner Aufgaben

Kriterien:
- klarer erster Schritt
- maximal ~10 Minuten Aufwand
- keine komplexen Entscheidungen

Nutzeraktionen:
- starten
- überspringen
- neuen Vorschlag erhalten

### 4.4 Fokus-Modus

Nach Start eines Schritts öffnet sich ein reduzierter Fokus-Screen mit:
- aktueller Aufgabe
- Timer (z. B. 10 oder 20 Minuten)
- Button „Aufgabe erledigt“
- Button „Aufgabe stoppen“

Nach Timer-Ende:
- Entscheidung „weitermachen“ oder „aufhören“

### 4.5 Liste sehr kleiner Aufgaben

Separater Bereich für Mikro-Aufgaben, z. B.:
- Programm öffnen
- eine Schublade prüfen
- eine Kiste anschauen
- eine einzelne Entscheidung treffen

Diese Liste kann ebenfalls durch den Motivations-Button abgefragt werden.

### 4.6 Übersicht ohne Überforderung

- Hauptansicht zeigt maximal **3 aktive Aufgaben**.
- Weitere Aufgaben liegen in **„Später“**.

Ziel: weniger visuelle Last, weniger Entscheidungsdruck.

### 4.7 Erinnerungen (optional)

Freundliche, druckfreie Erinnerungen, z. B.:
- „Vielleicht sind heute fünf Minuten möglich.“
- „Möchtest du eine kleine Aufgabe versuchen?“

Erinnerungen sind abschaltbar.

### 4.8 Fortschritt

Messung über kleine Bewegungen statt Output:
- Anzahl begonnener Aufgaben
- Anzahl abgeschlossener Mini Starts
- Anzahl erledigter kleiner Blöcke

## 5. UI/Design-Anforderungen

- sehr reduzierte Oberfläche
- große Buttons
- klare Hierarchie
- kurze Texte
- keine komplexen Menüs
- Dark Mode verfügbar

Priorisierte UI-Elemente:
1. Motivations-Button
2. aktuelle kleine Aufgabe
3. Liste aktiver Aufgaben

## 6. Technische Anforderungen

- Verfügbarkeit auf Android und iOS
- lokale Datenspeicherung als Standard
- optionale Cloud-Synchronisation
- sehr kurze Reaktionszeit: Vorschlag in wenigen Sekunden

## 7. Optionale Erweiterungen

- zufällige Auswahl von Mini-Aufgaben
- Kalenderintegration
- Wetterintegration für Aktivitäten im Freien
- Spracheingabe für schnelles Hinzufügen
- einfache Statistik (aktive Tage, erledigte Schritte)

## 8. Erfolgskriterium

Ein Nutzer soll innerhalb weniger Sekunden nach App-Start eine kleine Aufgabe beginnen können.
