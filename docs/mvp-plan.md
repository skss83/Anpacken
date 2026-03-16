# MVP-Plan für Anpacken

## 1) Muss-Funktionen (MVP)

1. Aufgaben anlegen (inkl. Mini-Start-Schritte)
2. Motivations-Button mit sofortigem Vorschlag
3. Fokus-Modus mit Timer + „erledigt/stoppen“
4. Startseite mit max. 3 aktiven Aufgaben + Bereich „Später“
5. lokale Datenspeicherung
6. dunkler Modus

## 2) Sollte-Funktionen (Post-MVP)

- Liste sehr kleiner spontaner Aufgaben
- Fortschrittsanzeige für kleine Schritte
- druckfreie Erinnerungen (opt-in)

## 3) Kann-Funktionen (später)

- Cloud-Sync
- Kalenderintegration
- Wetterintegration
- Spracheingabe

## 4) Beispielhafte Datenstruktur

## Aufgabe
- id
- title
- description?
- estimatedRealMinutes?
- perceivedMinutes?
- category?
- status (active | later | done)
- createdAt
- updatedAt

## Schritt
- id
- taskId
- type (mini_start | small_block | large_block | micro_task)
- title
- description?
- estimatedMinutes
- isCompleted
- createdAt

## Fokus-Session
- id
- stepId
- plannedMinutes
- startedAt
- endedAt?
- result (completed | stopped | timeout_continue | timeout_stop)

## 5) UX-Akzeptanzkriterien

- App-Start bis erster Vorschlag: unter 3 Sekunden auf Referenzgerät.
- Nutzer kann einen Vorschlag mit maximal 2 Taps starten.
- Hauptscreen zeigt nie mehr als 3 aktive Aufgaben gleichzeitig.
- Jede Kernaktion ist in großer, klar beschrifteter Schaltfläche erreichbar.

## 6) Vorschlag Tech-Stack

- React Native (Expo) für iOS/Android
- SQLite lokal (z. B. expo-sqlite)
- Optional später: Cloud-Sync via Supabase/Firebase
- State-Management: Zustand oder Redux Toolkit (minimal halten)
