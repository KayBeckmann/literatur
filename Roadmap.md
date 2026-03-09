# Roadmap: KI-Roman-Generator mit n8n

## Uberblick

```
Meilenstein 1: Projektgrundlage       → Docker-Umgebung laeuft
Meilenstein 2: Frontend               → Benutzer kann Eingaben machen
Meilenstein 3: n8n Integration        → Webhooks und Workflow verbunden
Meilenstein 4: Roman-Generierung      → Claude schreibt Kapitel mit User-Review
Meilenstein 5: Lektorat               → Text wird automatisch geprüft
Meilenstein 6: PDF-Ausgabe            → Roman als PDF downloadbar
Meilenstein 7: Feinschliff            → Fehlerbehandlung und UX-Verbesserungen
```

---

## Meilenstein 1: Projektgrundlage

**Ziel:** Alle Container laufen lokal, Dienste erreichbar.

- [ ] Repository-Struktur anlegen (`/frontend`, `/n8n`, `/pdf-service`)
- [ ] `docker-compose.yml` mit Basis-Services erstellen (Frontend, n8n, PDF-Service)
- [ ] Nginx-Container konfigurieren (statischer Webserver für Frontend)
- [ ] Anthropic API Key als Umgebungsvariable in `docker-compose.yml` eintragen
- [ ] Alle Container mit `docker compose up` starten und erreichbar machen
- [ ] **Checkpoint:** `http://localhost` zeigt eine Seite, n8n-UI ist erreichbar

---

## Meilenstein 2: Frontend – Eingabeformular

**Ziel:** Benutzer kann Roman-Vorgaben eingeben oder eine Datei hochladen.

- [ ] `index.html` erstellen (Grundgerüst mit drei Schritten)
- [ ] **Schritt 1a – Formular** bauen:
  - [ ] Felder: Titel, Genre, Stil, Protagonist, Handlungsvorgaben
  - [ ] Felder: Kapitelanzahl, Wörter pro Kapitel
- [ ] **Schritt 1b – Upload** bauen:
  - [ ] Datei-Upload-Feld für `.txt`-Dateien
  - [ ] Umschalter zwischen Formular und Upload
- [ ] Formular-Submit sendet Daten per `fetch()` an n8n-Webhook
- [ ] Frontend speichert die zurückgegebene Job-ID (Session) im `localStorage`
- [ ] **Checkpoint:** Formular sendet Daten, Job-ID wird im Browser gespeichert

---

## Meilenstein 3: n8n Setup & Webhook-Verbindung

**Ziel:** n8n empfängt Anfragen vom Frontend und gibt eine Job-ID zurück.

- [ ] n8n-Workflow anlegen
- [ ] **Webhook-Trigger-Node** konfigurieren (empfängt POST vom Frontend)
- [ ] Anthropic-Credential in n8n mit dem API Key einrichten
- [ ] **Wait-Node** und Resume-Webhook verstehen und einrichten
  - [ ] Resume-URL-Format dokumentieren: `POST /webhook/<workflow-id>/resume/<execution-id>`
  - [ ] Execution-ID als Job-ID beim ersten Response ans Frontend mitgeben
- [ ] CORS-Header in n8n konfigurieren, damit Frontend Zugriff hat
- [ ] **Checkpoint:** Frontend sendet Daten → n8n antwortet mit Job-ID → Browser speichert sie

---

## Meilenstein 4: Roman-Generierung mit User-Review

**Ziel:** Claude schreibt Kapitel, User kann jede Zusammenfassung prüfen und freigeben.

### 4a – Exposé & Kapitelplan
- [ ] n8n-Node: Webhook-Daten parsen (Formularfelder oder hochgeladener Text)
- [ ] Claude-Node: Exposé und vollständige Kapitelübersicht generieren
- [ ] Erste Kapitelzusammenfassung ans Frontend senden, Wait-Node aktivieren

### 4b – Frontend: Kapitel-Review
- [ ] **Polling-Mechanismus** im Frontend (alle 3 Sekunden Status-Endpoint abfragen)
- [ ] **Schritt 2 – Review-Ansicht** bauen:
  - [ ] Kapitelzusammenfassung in editierbarem `<textarea>` anzeigen
  - [ ] Fortschrittsanzeige: "Kapitel X von Y"
  - [ ] "Kapitel schreiben"-Button
- [ ] Button sendet bearbeitete Zusammenfassung per POST an n8n Resume-Webhook

### 4c – Kapitel-Loop
- [ ] n8n-Loop: Für jedes Kapitel wiederholen:
  - [ ] Kapiteltext mit Claude generieren (Vorgaben + Zusammenfassung + Kontext)
  - [ ] Stilkonsistenz sicherstellen (Stil-Prompt aus Eingabe oder Beispieltext)
  - [ ] Nächste Kapitelzusammenfassung ans Frontend senden, auf Freigabe warten
- [ ] Alle Kapitel zu einem Gesamtdokument zusammenfügen
- [ ] **Checkpoint:** Roman mit 3 Kapiteln wird komplett durchgeneriert

---

## Meilenstein 5: Lektorat & Korrektur

**Ziel:** Der fertige Romantext wird automatisch geprüft und verbessert.

- [ ] **Lektorat-Pass** (Claude-Node): Handlung, Charakterkonsistenz, Spannungsbogen prüfen
- [ ] **Korrektorat-Pass** (Claude-Node): Rechtschreibung, Grammatik, Zeichensetzung korrigieren
- [ ] **Stilcheck** (Claude-Node): Wiederholungen, Satzbau, Wortwahl verbessern
- [ ] Lektorat-Ergebnis ans Frontend zurückgeben (optionale Vorschau)
- [ ] Optional: Änderungsprotokoll/Diff erstellen
- [ ] **Checkpoint:** Lektorierter Text unterscheidet sich sichtbar vom Rohtext

---

## Meilenstein 6: PDF-Ausgabe

**Ziel:** Der Roman kann als formatiertes PDF heruntergeladen werden.

- [ ] **PDF-Service** (Node.js + Puppeteer) als eigenen Docker-Container aufsetzen
- [ ] HTML-Template erstellen:
  - [ ] Titelseite (Titel, Genre, Autor)
  - [ ] Kapitel mit Überschriften und formatiertem Text
- [ ] REST-Endpoint `POST /generate-pdf` implementieren (nimmt JSON, gibt PDF zurück)
- [ ] n8n ruft PDF-Service auf und speichert Datei unter `/output/<job-id>.pdf`
- [ ] Download-Link ans Frontend zurückgeben
- [ ] **Schritt 3 – Download-Ansicht** im Frontend bauen:
  - [ ] PDF-Download-Button nach Fertigstellung anzeigen
- [ ] **Checkpoint:** Klick auf Download-Button liefert ein lesbares PDF

---

## Meilenstein 7: Feinschliff & Stabilisierung

**Ziel:** Das System ist stabil, benutzerfreundlich und produktionsreif.

- [ ] **Fehlerbehandlung** in n8n einbauen (Timeouts, API-Fehler, Retry-Logik)
- [ ] Frontend zeigt aussagekräftige Fehlermeldungen an
- [ ] **Konfigurierbare Romanlänge** im Formular (Kurzroman / Roman / Epos als Preset)
- [ ] **Mehrsprachigkeit** (DE/EN) – Sprachauswahl im Formular, Prompts angepasst
- [ ] End-to-End-Test: kompletter Durchlauf mit einem Beispiel-Roman
- [ ] README mit Setup-Anleitung schreiben
- [ ] **Checkpoint:** Anderer Nutzer kann das Projekt anhand der README aufsetzen

---

## Fortschritt

| Meilenstein | Status |
|---|---|
| 1 – Projektgrundlage | ⬜ Offen |
| 2 – Frontend Eingabe | ⬜ Offen |
| 3 – n8n Integration | ⬜ Offen |
| 4 – Roman-Generierung | ⬜ Offen |
| 5 – Lektorat | ⬜ Offen |
| 6 – PDF-Ausgabe | ⬜ Offen |
| 7 – Feinschliff | ⬜ Offen |
