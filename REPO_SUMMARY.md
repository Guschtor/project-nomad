# Project N.O.M.A.D. – Repository-Zusammenfassung

> **N.O.M.A.D.** = Node for Offline Media, Archives, and Data

## 1. Projekt-Überblick

Project N.O.M.A.D. ist ein **Offline-first Wissens- und Bildungsserver**, der mehrere containerisierte Tools über Docker orchestriert und eine webbasierte Management-Oberfläche ("Command Center") bereitstellt. Ziel ist es, Bildungsinhalte, Wikipedia, Karten, KI-Chat und weitere Dienste ohne Internetverbindung verfügbar zu machen.

- **Version**: 1.29.1
- **Lizenz**: Apache 2.0
- **Autor**: Crosstalk Solutions, LLC
- **Node.js**: ≥ 22.12.0

---

## 2. Technologie-Stack

| Bereich | Technologie |
|---------|------------|
| **Backend-Framework** | AdonisJS 6 (TypeScript) |
| **Frontend** | React 19 + Inertia.js 2 (SSR) |
| **Styling** | Tailwind CSS 4 |
| **Bundler** | Vite 6 |
| **Datenbank** | SQLite (Standard) / MySQL 8 |
| **ORM** | Lucid (AdonisJS) |
| **Job Queue** | BullMQ + Redis |
| **AI / LLM** | Ollama (lokale Modelle) |
| **Vektor-Datenbank** | Qdrant (Semantic Search / RAG) |
| **Containerisierung** | Docker (Node 22-slim) |
| **CI/CD** | GitHub Actions + Semantic Release |

---

## 3. Verzeichnisstruktur

```
project-nomad/
├── admin/                        # Haupt-Backend-Anwendung (AdonisJS)
│   ├── app/
│   │   ├── controllers/          # 13 HTTP-Controller
│   │   ├── services/             # 16 Business-Logic-Services
│   │   ├── models/               # 10 Datenbank-Modelle (Lucid ORM)
│   │   ├── jobs/                 # 6 Background-Jobs (BullMQ)
│   │   ├── middleware/           # 3 Middleware-Dateien
│   │   ├── validators/           # 10 Request-Validierungen (VineJS)
│   │   ├── utils/                # 4 Hilfsfunktionen
│   │   └── exceptions/           # Custom Exception-Handler
│   ├── inertia/                  # React-Frontend
│   │   ├── pages/                # 18+ Seiten-Komponenten
│   │   ├── components/           # Wiederverwendbare UI-Komponenten
│   │   ├── layouts/              # Layout-Komponenten
│   │   ├── hooks/                # Custom React Hooks
│   │   ├── providers/            # Context-Provider
│   │   ├── context/              # React Context
│   │   ├── lib/                  # Frontend-Utilities
│   │   └── css/                  # Tailwind-Konfiguration
│   ├── database/
│   │   ├── migrations/           # 24 Datenbank-Migrationen
│   │   └── seeders/              # Seeder
│   ├── start/
│   │   ├── routes.ts             # Alle HTTP-Routen
│   │   ├── kernel.ts             # Middleware-Setup
│   │   └── env.ts                # Environment-Konfiguration
│   ├── config/                   # 13 Konfigurations-Dateien
│   ├── constants/                # 6 Konstanten-Dateien
│   ├── types/                    # 14 TypeScript-Typdefinitionen
│   ├── util/                     # Utility-Funktionen
│   ├── bin/server.js             # Server-Einstiegspunkt (Port 8080)
│   ├── tests/                    # Unit- & Integrationstests (Japa)
│   └── docs/                     # Eingebaute Dokumentation
├── collections/                  # Kuratierte Inhalte (JSON)
│   ├── kiwix-categories.json     # Wikipedia-Kategorien
│   ├── maps.json                 # Offline-Karten
│   └── wikipedia.json            # Wikipedia-Metadaten
├── install/                      # Installations- & Deployment-Skripte
│   ├── install_nomad.sh          # Hauptinstallation (Debian/Ubuntu)
│   ├── management_compose.yaml   # Docker Compose
│   ├── start_nomad.sh            # Dienste starten
│   ├── stop_nomad.sh             # Dienste stoppen
│   ├── update_nomad.sh           # Anwendung aktualisieren
│   └── uninstall_nomad.sh        # Deinstallation
├── .github/
│   └── workflows/                # CI/CD-Pipelines
│       ├── build-primary-image.yml
│       ├── build-disk-collector.yml
│       └── release.yml
├── Dockerfile                    # Multi-Stage Docker Build (5 Stages)
├── package.json                  # Root-Paket (Versionsverwaltung)
└── README.md                     # Projekt-Dokumentation
```

---

## 4. Kernfunktionen

### AI-Chat mit lokalen LLMs
- Integration von **Ollama** für lokal laufende Sprachmodelle
- Sitzungsbasierter Chat mit Nachrichtenverlauf
- Modelle können direkt über die UI heruntergeladen und verwaltet werden

### RAG (Retrieval-Augmented Generation)
- Dokument-Upload und Verarbeitung
- Vektorisierung via **Qdrant** für semantische Suche
- Wissensbasis aus hochgeladenen Dateien und extrahierten ZIM-Inhalten

### Offline-Wikipedia (ZIM)
- Verwaltung von **Kiwix**-ZIM-Dateien
- Kuratierte Kategorien und Sprachen
- Extraktion für RAG-Indexierung

### Offline-Karten
- Download und Bereitstellung von **ProtoMaps**-Kacheln
- MapLibre-basierte Kartenanzeige
- Regions- und Länderbasierte Downloads

### Docker-Container-Orchestrierung
- Verwaltung externer Dienste: Kiwix, Kolibri, CyberChef, FlatNotes, Dozzle
- Installation, Start, Stopp, Neustart und Updates über die UI
- Containerstatusverwaltung via **Dockerode**

### Hardware-Benchmarking
- CPU- und Speicher-Benchmarks
- Leistungsbewertung und Leaderboard
- Hilft bei der Auswahl geeigneter LLM-Modelle

### Easy-Setup-Wizard
- Geführter Ersteinrichtungsassistent
- Schritt-für-Schritt-Konfiguration aller Dienste

### Echtzeit-Updates
- Server-Sent Events via **AdonisJS Transmit**
- Live-Statusanzeigen für Downloads und Dienste

---

## 5. API-Endpunkte (Übersicht)

| Prefix | Bereich | Beschreibung |
|--------|---------|-------------|
| `/api/chat/` | Chat | Sitzungen erstellen, Nachrichten verwalten |
| `/api/ollama/` | LLM | Modelle verwalten, Chat-Nachrichten senden |
| `/api/rag/` | RAG | Dokumente hochladen, Wissensbasis durchsuchen |
| `/api/system/` | System | Systeminfo, Dienste installieren/verwalten, Updates |
| `/api/zim/` | Wikipedia | ZIM-Dateien auflisten, herunterladen, extrahieren |
| `/api/maps/` | Karten | Offline-Karten herunterladen und verwalten |
| `/api/benchmark/` | Benchmark | Hardware-Tests ausführen und Ergebnisse anzeigen |
| `/api/downloads/` | Downloads | Aktive Downloads verfolgen |
| `/easy-setup/` | Setup | Ersteinrichtungs-Wizard |
| `/docs/` | Doku | Eingebaute Dokumentation |

---

## 6. Frontend-Seiten

| Route | Komponente | Funktion |
|-------|-----------|----------|
| `/home` | `home.tsx` | Dashboard mit installierten Diensten |
| `/chat` | `chat.tsx` | AI-Chat-Interface |
| `/maps` | `maps.tsx` | Offline-Kartenansicht |
| `/settings/*` | `settings/` | Konfigurationsseiten |
| `/easy-setup` | `easy-setup/` | Setup-Wizard |
| `/about` | `about.tsx` | Über das Projekt |
| `/docs/*` | Markdoc-basiert | Dokumentation |

---

## 7. Controller

| Controller | Verantwortung |
|-----------|--------------|
| `HomeController` | Dashboard & Startseite |
| `ChatsController` | Chat-Sitzungen & Nachrichten |
| `OllamaController` | LLM-Modellverwaltung |
| `RagController` | Dokument-Upload & Wissensbasis |
| `SystemController` | Dienstverwaltung, Updates, Systeminfo |
| `SettingsController` | Konfigurationsseiten |
| `ZimController` | Wikipedia-Inhaltsverwaltung |
| `MapsController` | Offline-Karten |
| `BenchmarkController` | Hardware-Benchmarking |
| `DocsController` | Dokumentation |
| `EasySetupController` | Ersteinrichtung |
| `DownloadsController` | Download-Tracking |
| `CollectionUpdatesController` | Inhaltsaktualisierungen |

---

## 8. Services (Business Logic)

| Service | Funktion |
|---------|----------|
| `DockerService` | Container-Lifecycle (create, start, stop, restart, update) |
| `SystemService` | Hardware-Info, Internetstatus, Versionsprüfung |
| `ChatService` | Sitzungsverwaltung, Nachrichtenpersistenz |
| `RagService` | Vektor-Embeddings (Qdrant), semantische Suche |
| `OllamaService` | LLM-Modellverwaltung und Chat-Interaktionen |
| `ZimService` | Wikipedia/Offline-Inhaltsbibliothek |
| `ZimExtractionService` | ZIM-Dateien für RAG verarbeiten |
| `MapService` | Offline-Karten-Downloads und Verwaltung |
| `BenchmarkService` | Hardware-Scoring und Leaderboard |
| `DownloadService` | Download-Tracking und -Verwaltung |
| `SystemUpdateService` | Anwendungsupdates orchestrieren |
| `ContainerRegistryService` | Container-Image-Registry |
| `CollectionManifestService` | Inhaltssammlungs-Metadaten |
| `CollectionUpdateService` | Aktualisierungen kuratierter Inhalte |
| `DocsService` | Dokumentations-Rendering |
| `QueueService` | Job-Queue-Verwaltung |

---

## 9. Datenbank-Modelle

| Modell | Tabelle | Beschreibung |
|--------|---------|-------------|
| `Service` | services | Docker-Container-Definitionen und Installationsstatus |
| `ChatSession` | chat_sessions | Gesprächssitzungen |
| `ChatMessage` | chat_messages | Einzelne Chat-Nachrichten |
| `BenchmarkResult` | benchmark_results | Hardware-Benchmark-Ergebnisse |
| `BenchmarkSetting` | benchmark_settings | Benchmark-Konfigurationen |
| `KvStore` | kv_stores | Key-Value-Konfigurationsspeicher |
| `InstalledResource` | installed_resources | Installierte Ressourcen-Tracking |
| `WikipediaSelection` | wikipedia_selections | Benutzer-Wikipedia-Auswahl |
| `ZimFileMetadata` | zim_file_metadata | ZIM-Datei-Metadaten |
| `CollectionManifest` | collection_manifests | Inhaltssammlungs-Manifeste |

---

## 10. Background-Jobs

| Job | Queue | Funktion |
|-----|-------|----------|
| `RunDownloadJob` | downloads | Asset-Downloads ausführen |
| `DownloadModelJob` | model-downloads | LLM-Modelle herunterladen |
| `EmbedFileJob` | downloads | Dateien vektorisieren (RAG) |
| `RunBenchmarkJob` | benchmarks | Benchmarks ausführen |
| `CheckUpdateJob` | – | Auf Updates prüfen |
| `CheckServiceUpdatesJob` | – | Service-Updates prüfen |

---

## 11. Infrastruktur & Deployment

### Docker Compose Services
Das `management_compose.yaml` definiert folgende Services:
- **nomad** – Haupt-Anwendung (Port 8080)
- **mysql** – MySQL 8 Datenbank
- **redis** – Redis für Job-Queues
- **dozzle** – Container-Log-Viewer
- **updater** – Watchtower für Auto-Updates
- **disk-collector** – Festplatteninfo-Sammler

### Multi-Stage Dockerfile
1. **Base** – Node 22-slim + Systemabhängigkeiten
2. **Dependencies** – `npm ci` (alle Abhängigkeiten)
3. **Production Dependencies** – `npm ci --omit=dev`
4. **Build** – AdonisJS Build
5. **Final** – Produktionsimage (Port 8080)

### CI/CD Workflows
- `build-primary-image.yml` – Docker-Image bauen und pushen
- `build-disk-collector.yml` – Sidecar-Image bauen
- `release.yml` – Semantic Release Automatisierung

---

## 12. Architektur-Muster

- **MVC-ähnlich**: Controller → Service → Model
- **Dependency Injection**: AdonisJS `@inject()` Decorator
- **Service Layer Pattern**: Geschäftslogik von Controllern getrennt
- **Job Queue Pattern**: BullMQ für asynchrone Hintergrundaufgaben
- **Repository Pattern**: Lucid ORM mit Migrationen
- **Middleware Chain**: Server- und Router-Middleware
- **SSR mit Inertia.js**: Server-Side Rendering mit React

### Datenfluss
```
Browser → HTTP-Route → Controller → Validator → Service → Datenbank
                                                         → Docker API
                                                         → Ollama API
                                                         → Qdrant API
       ← Inertia Render (React) / JSON Response
```

---

## 13. Integrierte Dienste

| Dienst | Beschreibung |
|--------|-------------|
| **Kiwix** | Offline-Wikipedia und Bildungsinhalte |
| **Kolibri** | Bildungsplattform |
| **Ollama** | Lokale KI-Sprachmodelle |
| **Qdrant** | Vektor-Datenbank für semantische Suche |
| **CyberChef** | Datenanalyse- und Transformations-Tool |
| **FlatNotes** | Markdown-Notizen |
| **Dozzle** | Container-Log-Viewer |
| **ProtoMaps** | Offline-Kartenkacheln |

---

## 14. NPM-Scripts

```bash
npm start              # Server starten (Produktion)
npm run dev            # Entwicklungsserver mit HMR
npm run build          # Produktions-Build
npm test               # Tests ausführen (Japa)
npm run lint           # ESLint
npm run format         # Prettier
npm run typecheck      # TypeScript-Typprüfung
npm run work:all       # Alle Job-Queues starten
npm run work:downloads # Download-Queue starten
npm run work:model-downloads  # Modell-Download-Queue
npm run work:benchmarks       # Benchmark-Queue
```

---

*Erstellt am 2026-03-19 – Automatische Repository-Analyse*
