# Literatur-Projekt: KI-Roman-Generator mit n8n

## Ziel
Ein System, das auf Basis von Benutzervorgaben (oder einer hochgeladenen Kurzgeschichte) automatisch einen Roman schreibt, lektoriert und Korrektur liest.

## Entscheidungen
- **LLM**: Anthropic Claude
- **Romanlänge**: vom User konfigurierbar (Kapitelanzahl + Wörter pro Kapitel)
- **Ausgabe**: PDF zum Download
- **Interaktiv**: Vor jedem Kapitel bekommt der User eine Kapitelzusammenfassung zur Freigabe

---

## Phase 1: Frontend (Docker + HTML/JS)

- [ ] `docker-compose.yml` erstellen
- [ ] Einfache HTML-Seite bauen (`index.html`)
  - [ ] **Schritt 1 – Vorgaben**: Formular mit Titel, Genre, Stil, Protagonist, Handlungsvorgaben, Kapitelanzahl, Wörter pro Kapitel
  - [ ] **Schritt 1 – Upload**: alternativ Kurzgeschichte als `.txt` hochladen (wird als Vorlage/Stil-Basis genutzt)
  - [ ] **Schritt 2 – Kapitel-Review**: Frontend pollt Status-Endpoint und zeigt sobald verfügbar die Kapitelzusammenfassung in einem **editierbaren Textarea** an
    - [ ] "Kapitel schreiben"-Button sendet (ggf. bearbeitete) Zusammenfassung an Resume-Webhook
    - [ ] Fortschrittsanzeige: "Kapitel X von Y"
  - [ ] **Schritt 3 – Download**: PDF-Download-Button nach Fertigstellung
- [ ] Session-/Job-ID im Frontend speichern (um Polling-Status abzufragen)
- [ ] Polling-Mechanismus: Frontend fragt n8n periodisch nach Status (z.B. alle 3s)
- [ ] Nginx als statischer Webserver im Container konfigurieren
- [ ] CORS und Verbindung zum n8n-Webhook sicherstellen

---

## Phase 2: n8n Setup

- [ ] n8n per Docker (im selben `docker-compose.yml`) aufsetzen
- [ ] Webhook-Trigger-Node konfigurieren (empfängt Daten vom Frontend)
- [ ] Anthropic API Key als Umgebungsvariable in `docker-compose.yml` hinterlegen
- [ ] n8n Anthropic-Credential konfigurieren
- [ ] n8n **Wait-Node** und zugehörigen **Resume-Webhook** verstehen und einrichten
  - Resume-URL hat Format: `POST /webhook/<workflow-id>/resume/<execution-id>`
  - Job-ID (= Execution-ID) muss beim ersten Response ans Frontend mitgegeben werden

---

## Phase 3: n8n Workflow – Roman schreiben

- [ ] **Eingabe verarbeiten**: Webhook-Daten parsen (Formularfelder oder hochgeladener Text)
- [ ] **Exposé + Kapitelplan erstellen**: Claude-Node – vollständige Kapitelübersicht mit Kurzbeschreibung je Kapitel generieren
- [ ] **Kapitelplan an Frontend senden**: n8n schickt Kapitel-1-Zusammenfassung ans Frontend und aktiviert **Wait-Node**
- [ ] **Warten auf User-Freigabe**: n8n pausiert; Frontend zeigt Zusammenfassung in editierbarem Textfeld an
  - [ ] User kann Text bearbeiten und auf "Kapitel schreiben" klicken
  - [ ] Frontend sendet bearbeitete Zusammenfassung per POST an n8n **Resume-Webhook** → Workflow läuft weiter
- [ ] **Kapitel schreiben** (Loop pro Kapitel):
  - [ ] Kapiteltext mit Claude generieren (Vorgaben + ggf. bearbeitete Zusammenfassung + Kontext vorheriger Kapitel)
  - [ ] Stilkonsistenz sicherstellen (Stil-Prompt aus Benutzervorgaben oder Beispieltext)
  - [ ] Nächste Kapitelzusammenfassung ans Frontend senden, Wait-Node aktivieren, auf Freigabe warten
- [ ] **Gesamttext zusammenfügen**: alle Kapitel zu einem Dokument mergen

---

## Phase 4: n8n Workflow – Lektorat & Korrektur

- [ ] **Lektorat-Pass**: LLM-Node – Handlung, Charakterkonsistenz, Spannungsbogen prüfen
- [ ] **Korrektorat-Pass**: LLM-Node – Rechtschreibung, Grammatik, Zeichensetzung korrigieren
- [ ] **Stilcheck**: Wiederholungen, Satzbau, Wortwahl verbessern
- [ ] **Diff / Änderungsprotokoll**: Änderungen dokumentieren (optional)
- [ ] Lektorat-Ergebnis ebenfalls ans Frontend zurückgeben (optionale Vorschau)

---

## Phase 5: Ausgabe

- [ ] **PDF-Service** als eigener Docker-Container (Node.js + `puppeteer`)
  - [ ] HTML-Template für den Roman: Titelseite (Titel, Genre, Autor) + Kapitel mit Überschriften
  - [ ] REST-Endpoint `POST /generate-pdf` empfängt JSON mit Romaninhalt, gibt PDF zurück
- [ ] n8n ruft PDF-Service auf und speichert die Datei unter `/output/<job-id>.pdf`
- [ ] Download-Link ans Frontend zurückgeben

---

## Phase 6: Feinschliff

- [ ] Fehlerbehandlung in n8n (Timeouts, API-Fehler)
- [ ] Fortschrittsanzeige im Frontend (Kapitel X von Y)
- [ ] Konfigurierbare Romanlänge (Kurzroman, Roman, Epos)
- [ ] Mehrsprachigkeit (DE/EN)

---

## Entscheidungen (PDF)
- **PDF-Generator**: `puppeteer` (headless Chrome, eigener Docker-Container)
- **Titelseite**: Ja – mit Titel, Genre, Autor (aus Benutzervorgaben)
