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