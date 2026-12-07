# Infos zu Copilot Pro

## Grundbegriffe

- **Instructions** geben dauerhaft oder für bestimmte Dateien/Projekte Regeln vor: etwa Sprachstil, Architekturkonventionen oder Testvorgaben.
- **Skills** liefern ein spezialisiertes Verfahren für bestimmte Aufgaben — zum Beispiel einen Ablauf, um eine Art Problem systematisch zu bearbeiten.
- **Tools** sind die konkreten Fähigkeiten, die ein Agent aufrufen kann: Dateien lesen, Code suchen, Tests ausführen oder Webseiten abrufen.
- **Agenten** verbinden Anweisungen, Kontext und Werkzeuge zu einem aufgabenorientierten Arbeitsmodus. Spezialisierte Agenten können etwa Code erkunden, Tests ausführen oder Änderungen überprüfen.
- **MCP-Server** können zusätzliche Werkzeuge und Datenquellen über ein standardisiertes Protokoll verfügbar machen.
- **Agentische Workflows** verbinden diese Bausteine: Ein Agent plant, holt Kontext ein, ruft passende Werkzeuge auf, prüft Ergebnisse und arbeitet gegebenenfalls iterativ weiter.

## Wie ein Agent arbeitet

Ein Agent besteht vereinfacht aus einem Modell und einer Laufzeitumgebung. Das Modell verarbeitet die Eingabe und den bisherigen Kontext und erzeugt als nächsten Schritt entweder eine Antwort oder einen Werkzeugaufruf. Die Laufzeit führt erlaubte Werkzeugaufrufe aus und gibt deren Ergebnis an das Modell zurück.

### Beispielhafter Ablauf

1. **Eingabe erhalten:** Der Agent bekommt eine Aufgabe sowie den dazu verfügbaren Gesprächs- und Projektkontext.
2. **Nächsten Schritt erzeugen:** Das Modell gibt entweder eine Antwort aus oder fordert ein Werkzeug mit bestimmten Eingaben an.
3. **Bei einer Antwort:** Die Laufzeit zeigt sie an und beendet diesen Durchlauf.
4. **Bei einem Werkzeugaufruf:** Die Laufzeit führt den Aufruf aus. Das Ergebnis wird dem Modell als neuer Kontext zurückgegeben.
5. **Weiterarbeiten oder beenden:** Das Modell verarbeitet das Ergebnis und erzeugt erneut eine Antwort oder einen weiteren Werkzeugaufruf.

```text
Aufgabe und Kontext
        ↓
Modell erzeugt nächsten Schritt
        ↓
   ┌────┴──────────┐
   │               │
Antwort        Werkzeugaufruf
   │               ↓
Ende         Laufzeit führt Aufruf aus
                   ↓
            Ergebnis zurück ans Modell
                   └────→ nächster Schritt
```

Das ist ein allgemeines Denkmodell, keine für alle Produkte verbindliche Schrittfolge. Das Modell kann zu früh antworten oder unnötig weitere Aufrufe erzeugen. Die Laufzeit und ihre Konfiguration bestimmen, welche Werkzeuge verfügbar sind.

## Instructions schreiben

**Instructions** sind wiederverwendbare Anweisungen für den Agenten. Sie halten persönliche Wünsche oder Projektregeln fest, damit sie nicht in jeder Anfrage erneut formuliert werden müssen. 

| Bereich / Aktivierung | Geltung |
|---|---|
| **User instruction** | Persönliche Vorgabe für unterstützte Agenten über mehrere Projekte hinweg |
| **Workspace instruction** | Vorgabe für ein bestimmtes Projekt |
| `applyTo` | Automatisch einbeziehen, wenn ein Dateimuster passt |
| `description` | Beschreibt, bei welchen Aufgaben die Instruction relevant ist |
| Manuell anhängen | Für eine einzelne Anfrage als Kontext bereitstellen |

## Skills und Agenten

### Skills

**Problem:** Wiederkehrende Aufgaben brauchen detaillierte Anleitungen. Würden sie immer geladen, wäre der Kontext überfüllt.
**Lösung:** Ein **Skill** ist ein Ordner mit einer Datei `SKILL.md` (Anleitung, optional Skripte). Er wird nur geladen, wenn er zur Aufgabe passt.

| Merkmal | Instruction | Skill |
|---|---|---|
| Wirkt | ständig oder nach Dateimuster | bei passender Aufgabe |
| Beantwortet | „Wie soll ich arbeiten?“ | „Wie löse ich diese Aufgabe?“ |

**Aufbau**
- Ordnername = `name` in der `SKILL.md`
- `description`: Der Agent sieht zuerst nur sie und entscheidet danach. Eine vage Beschreibung führt dazu, dass der Skill nie genutzt wird.

**Grenzen**
- Gefunden heißt nicht benutzt: Der Skill wird nicht bei jeder passenden Anfrage garantiert geladen.
- Ein Skill ist nur Text. Er ist auf Eingaben angewiesen, die die Umgebung liefern muss.

**Zusammenfassung:** Skills bündeln Aufgabenwissen und laden es nur bei Bedarf. Die Beschreibung entscheidet über den Einsatz.

### Agenten

| Bestandteil | Zweck |
|---|---|
| `.agent.md` | Definiert einen wiederverwendbaren Custom Agent in VS Code |
| YAML-Frontmatter | Konfiguriert z. B. Name und Werkzeuge, optional auch ein Modell |
| Markdown-Text | Enthält die Arbeitsanweisungen |
| Agenten-Umgebung | Führt den Agenten aus und bestimmt verfügbare Werkzeuge und Aktionen |

- **Definition ≠ Ausführung:** Die Konfiguration führt selbst keine Aktionen aus.
- **Autonomie ≠ Befugnis:** Autonomie = nächste Schritte wählen; Befugnis = erlaubte Aktionen. Kritische Grenzen technisch erzwingen, nicht nur anweisen.
- **Subagent:** Delegierte Teilaufgabe. Auftrag mit Ziel, Kontext, erlaubten Aktionen und erwartetem Ergebnis; der Hauptagent prüft die Rückgabe. Im Local-Harness wird der Gesprächsverlauf nicht automatisch übernommen.

## Tools und MCP

| Begriff | Kurz erklärt |
|---|---|
| **Tool** | Aufrufbare Fähigkeit mit Name, Beschreibung und Eingabeschema |
| **MCP** | Standardisierte Schnittstelle, über die KI-Anwendungen externe Fähigkeiten und Kontext nutzen |
| **MCP-Host** | KI-Anwendung, z. B. VS Code |
| **MCP-Client** | Verwaltet im Host die Verbindung zu einem MCP-Server |
| **MCP-Server** | Stellt Tools, Daten oder Vorlagen bereit |

**MCP stellt drei Bausteine bereit:**

- **Tools:** Aktionen ausführen oder gezielt Informationen abrufen.
- **Resources:** Kontextdaten bereitstellen.
- **Prompts:** Wiederverwendbare Anfragevorlagen bereitstellen.

**Tool-Aufruf:**

1. `tools/list`: Client entdeckt verfügbare Tools samt Beschreibung und `inputSchema` (JSON-Schema für die Eingaben).
2. Das Modell wählt ein passendes Tool und erzeugt Argumente.
3. `tools/call`: Client übermittelt den Aufruf; der Server liefert das Ergebnis zurück.

Das Schema beschreibt die erwartete Eingabeform, ersetzt aber **keine serverseitige Validierung oder Autorisierung**.

**Transporte:**

| Transport | Kommunikation |
|---|---|
| **stdio** | Host startet einen lokalen Prozess; MCP-Nachrichten laufen zeilenweise über `stdin` und `stdout`, Logs über `stderr`. |
| **Streamable HTTP** | Nachrichten werden per HTTP POST übertragen; Antworten kommen als JSON oder bei Bedarf als SSE-Stream. |

MCP standardisiert die Kommunikation, nicht die interne Implementierung der Tools. Verfügbarkeit ist außerdem nicht gleich Berechtigung: Vertrauenswürdigkeit und Freigaben müssen gesondert berücksichtigt werden.

## Workflows

Ein **Workflow** orchestriert Schritte, Zustand und Übergänge, um ein Ziel zu erreichen. Schritte können Programmcode, Tools, Agenten oder menschliche Freigaben ausführen.

| Baustein | Steuert vor allem … |
|---|---|
| Instruction | übergreifende Regeln |
| Skill | wiederverwendbares Aufgabenwissen oder Vorgehen |
| Agent | Rolle, Kontext und verfügbare Fähigkeiten |
| Prompt | eine konkrete Anfrage |
| Workflow | Reihenfolge, Verzweigungen, Wiederholungen und Freigaben |

- Ein Prompt oder Skill kann einen Ablauf **beschreiben**; die Ausführung bleibt dabei modellgesteuert.
- Code- oder graphbasierte Orchestrierung macht Kontrollfluss und Übergangsbedingungen expliziter. Ein Graph kann feste Programmschritte mit flexiblen Agentenschritten verbinden.
- Für verlässliche Codeänderungen: Tests vorab als **Baseline** ausführen; danach sowohl Tests als auch die Erfüllung der Anforderungen prüfen.

**Beispiele:** LangChain bietet Agenten-Bausteine; **LangGraph** ist die explizite Orchestrierungsebene im LangChain-Ökosystem. Weitere Beispiele sind Microsoft Agent Framework, CrewAI Flows, LlamaIndex Workflows und der visuelle Workflow-Builder n8n.