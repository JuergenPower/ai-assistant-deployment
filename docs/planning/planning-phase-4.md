# Phase 4: Personal Intelligence Briefing – MVP

## Ziel: 

Entwicklung einer ersten funktionierenden Anwendung zur Erstellung, Speicherung und Anzeige personalisierter Intelligence Briefings.

Das MVP soll einen vollständigen Workflow von der Recherche bis zur fertigen Publikation abbilden. Gleichzeitig schaffen wir die Grundlagen für eine spätere Erweiterung um Personalisierung, unterschiedliche Briefing-Formate und komplexere agentische Redaktionsprozesse.

## Backend & Data Engineering

Ziel: Persistente Datenhaltung und eine Multi-User-fähige Grundlage schaffen.

### PostgreSQL integrieren
- PostgreSQL in die bestehende Docker-Compose-Umgebung integrieren.
- Datenbankverbindung im FastAPI-Backend einrichten.
- ORM integrieren.
- Alembic für Datenbankmigrationen einführen.

### Datenmodell entwickeln

Vorgesehene Entitäten:

| Entität | Zweck |
| --- | --- |
| users | Benutzer und Zugangsdaten |
| briefing_workflows | Benutzer und Zugangsdaten |
| briefing_configs | Briefing-Konfigurationen |
| briefings	| Erstellte Briefing-Ausgaben |
| articles | Einzelne redaktionelle Beiträge |

Die endgültige Modellierung erfolgt bei der Implementierung. Insbesondere die separate Speicherung von Artikeln müssen wir noch konkretisieren.

### Authentifizierung
- Benutzer über ein Backend-Skript anlegen.
- Login und Logout implementieren.
- Passwörter sicher gehasht speichern.
- Authentifizierten Benutzer im Backend identifizieren.
- Nutzerspezifische Datenzugriffe absichern.
Keine Registrierung, keine Admin-Rolle und keine User-Management-Oberfläche.

**Ergebnis**: Persistente Datenbank mit nutzerspezifischer Datenhaltung und einfacher Authentifizierung.

## Research & Briefing Workflow

**Ziel**: Einen ersten vollständigen Research-to-Publication-Workflow implementieren.

Ein agentischer Workflow der basierend auf den Inputs:

- Zeitraum
- Briefing Content Preferences

ein struktusiertes Briefing mit mindestens einem "Artikel" erstellt. Das resultierende "Briefing" wird in einer Datenbank persistiert.

**Ergebnis**: Ein funktionierender Workflow, der aus einer Rechercheanfrage ein strukturiertes und persistiertes Briefing erzeugt.

## Briefing Presentation / Frontend

**Ziel**: Die erzeugten Briefings als eigenständige Publikationen im Frontend darstellen.

- Briefing Workflow triggern (inklusive Zeitspanne)
- Briefing Workflows mit Status anzeigen
    - Laufende Workflows
    - Abgeschlossene Workflowws inklusive Steps
- Briefing Content Preferences
    - Anlegen / Editieren
    - Anzeigen
- Alle fertigen Briefings als Liste, jeweils mit
    - Löschen
    - Anzeigen
    - Zugrundeliegende Briefing Content Preferences

**Ergebnis**: Erstellte Briefings können im Frontend gelesen und erneut aufgerufen werden.


## Skills und beruflicher Nutzen

Structured Outputs: Strukturierte Briefing- und Article-Generierung

## Perspektivische Erweiterungen – nicht Bestandteil des MVP

Die Architektur soll folgende Weiterentwicklungen ermöglichen, ohne sie jetzt umzusetzen:
- Redaktioneller Workflow mit separater Themenauswahl.
- Spezialisierte Agenten zur Erstellung einzelner Artikel.
- Eigenständige Wiederverwendung und Verarbeitung von Rechercheergebnissen.
- Unterschiedliche Briefing-Templates und Darstellungsstile.
- Individuelle Gewichtung und Priorisierung von Themen.
- Generierung von Bildern.
- Diagramme in Artikeln
- Wiederkehrende und automatisierte Briefing-Erstellung.
- Erweiterte Recherche- und Quellenverwaltung.

## Definition of Done
Phase 4 ist abgeschlossen, wenn:
1. Ein Benutzer sich anmelden kann.
2. Er seine persönlichen Einstellungen konfigurieren kann.
3. Er ein Briefing mit einem definierbaren Recherchezeitraum erstellen kann.
4. Ein Briefing-Workflow die Anfrage verarbeitet.
5. Das Ergebnis als strukturiertes Briefing erzeugt wird.
6. Das Briefing dauerhaft in PostgreSQL gespeichert wird.
7. Der Benutzer seine bisherigen Briefings aufrufen kann.
8. Die Briefings als lesbare Publikationen im Frontend erscheinen.

## Unsetzung

### Entscheidungen

- Datenbank: PostgreSQL (gute JSON Unterstützung und Erweiterbarkeit durch pgvector)
- SQLAlchemy: Etabliert, direktes SQL auch noch möglich
- Alembic: Bietet sich in der Kombination mit SQLAlchemy an
- psycopg 3: wird aktiv weiterentwickelt, unterstützt synchron/asynchron, wird von SQLAlchemy direkt unterstützt

### Initiale Überlegungen zur Datenstruktur

Hier wird nur der Plan vor der Umsetzung dokumentiert. Die einzig wahre Quelle wird der Code, dieser Plan wird nicht aktualisiert!

#### 1. Users und Sessions

Benutzertabelle für Authentifizierung, Benutzerverwaltung und Sessionhandling:

- id
- username
- password_hash
- is_active
- is_admin
- current_preferences_id
- created_at

Dazu noch eine Session Tabelle:

- id
- user_id
- session_token_hash
- csrf_token
- expires_at
- created_at

#### 2. Briefings

Speichert die erzeugten Briefings.

| Field | Description |
|---|---|
| `id` | Primary Key |
| `user_id` | Foreign Key → users |
| `preferences_id` | Foreign Key → preferences |
| `workflow_id` | Foreign Key → workflows, UNIQUE |
| `title` | Titel des Briefings |
| `created_at` | Erstellungszeitpunkt |
| `period_start` | Beginn des recherchierten Zeitraums |
| `period_end` | Ende des recherchierten Zeitraums |

Ein Briefing gehört genau einem User und entsteht aus genau einem Workflow.

Ein Briefing kann mehrere Artikel enthalten.

#### 3. Preferences

Speichert die bei der Erstellung verwendeten Nutzerpräferenzen.

| Field | Description |
|---|---|
| `id` | Primary Key |
| `user_id` | Foreign Key → users |
| `content` | Freitextbeschreibung der gewünschten Briefing-Inhalte |

Die Preferences werden als Snapshot pro Briefing gespeichert. Dadurch bleibt nachvollziehbar, mit welchen Einstellungen ein Briefing erzeugt wurde.

#### 4. Articles

Speichert die einzelnen Artikel eines Briefings.

| Field | Description |
|---|---|
| `id` | Primary Key |
| `briefing_id` | Foreign Key → briefings |
| `title` | Überschrift des Artikels |
| `content` | Vollständiger Artikeltext |

Ein Briefing enthält mehrere Articles. Jeder Article gehört genau einem Briefing.

Die Articles sollen langfristig auch als Input für RAG dienen. RAG-spezifische Daten wie Chunks und Embeddings werden zu einem späteren Zeitpunkt modelliert.

#### 5. Sources

Speichert die Quellen, auf denen ein Artikel basiert.

| Field | Description |
|---|---|
| `id` | Primary Key |
| `article_id` | Foreign Key → articles |
| `url` | URL der Quelle |
| `title` | Titel der Quelle |
| `publisher` | Herausgeber bzw. Website |
| `published_at` | Veröffentlichungsdatum, optional |

Jeder Article kann mehrere Sources besitzen. Jede Source gehört genau einem Article.

Sources werden zunächst nicht global wiederverwendet oder dedupliziert. Auch wenn dieselbe Quelle in mehreren Artikeln verwendet wird, wird sie jeweils neu gespeichert.

#### 6. Workflows

Speichert die Ausführungen des Briefing-Generierungsprozesses.

| Field | Description |
|---|---|
| `id` | Primary Key |
| `user_id` | Foreign Key → users |
| `status` | Workflow-Status |
| `started_at` | Startzeitpunkt |
| `finished_at` | Abschlusszeitpunkt, optional |
| `steps` | JSONB – Liste der Workflow Steps |

Mögliche Workflow-Statuswerte:

- `pending`
- `running`
- `completed`
- `failed`

Ein Workflow gehört genau einem User. Er kann ohne Briefing existieren, beispielsweise wenn die Ausführung noch läuft oder fehlgeschlagen ist.

Ein erfolgreich abgeschlossener Workflow erzeugt maximal ein Briefing.

##### JSONB: Workflow Steps

Die Steps werden als JSON-Array in der Spalte `steps` gespeichert.

```json
[
  {
    "node": "research",
    "message": "Research completed",
    "status": "ok"
  },
  {
    "node": "article_writer",
    "message": "Article generation failed",
    "status": "error"
  }
]
```

Struktur eines einzelnen Steps:

| Field | Type | Description |
|---|---|---|
| `node` | string | Name des Workflow-Nodes |
| `message` | string | Beschreibung bzw. Ergebnis des Steps |
| `status` | `"ok" \| "error"` | Ausführungsstatus |

Die Reihenfolge ergibt sich aus der Position im JSON-Array.

Workflow Steps werden nach Abschluss der Workflow-Ausführung gesammelt persistiert. Eine laufende Aktualisierung einzelner Steps ist nicht vorgesehen.

---

#### Entity Relationships

| Relationship | Cardinality |
|---|---|
| User → Briefings | 1:n |
| User → Workflows | 1:n |
| Briefing → Workflow | n:1, pro Briefing verpflichtend |
| Workflow → Briefing | 0:1 |
| Briefing → Preferences | 1:1 |
| Briefing → Articles | 1:n |
| Article → Sources | 1:n |

#### Deletion Behavior

Abhängige Datensätze werden beim Löschen ihres übergeordneten Datensatzes kaskadierend gelöscht.

- User löschen → zugehörige Briefings und Workflows und Preferences löschen.
- Briefing löschen → zugehörige Articles, Sources löschen.
- Workflow löschen → zugehörige Briefing-Daten und Workflow Steps löschen.

Workflow Steps werden als JSONB zusammen mit dem Workflow-Datensatz gelöscht.

#### Design Principles

- Relationale Tabellen für fachlich eigenständige Datenobjekte.
- JSONB für die kompakte Speicherung der Workflow Steps.
- Keine vorzeitige Modellierung zukünftiger RAG-Funktionalität.
- Keine Wiederverwendung von existierenden Sources.
- Preferences als Freitext statt eines starren Feldkatalogs.
- Kaskadierendes Löschen abhängiger Datensätze (Achtung: keine Preferences löschen die "current preferences" eines Nutzers sind, außer Nutzer wird gelöscht).