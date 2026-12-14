# Agentic Workflows

Anstatt: "LLM request -> LLM response", kann man sich eine übergeordnete Entscheidungsebene vorstellen:

- Eine Aufgabe analysieren.
- Entscheiden, welche Aktion als Nächstes sinnvoll ist.
- Ein verfügbares Tool auswählen. (dazu müssen auch bekannte Tools verfügbar sein)
- Die Ergebnisse dieser Aktion auswerten.
- Bei Bedarf weitere Aktionen durchführen.
- Entscheiden, wann die Aufgabe abgeschlossen ist.

Das sind typische Bestandteile eines agentischen Workflows. Entscheidend ist dabei, dass ein LLM dynamisch Zwischenergebnisse auswertet und über das weitere Vorgehen entscheidet.

Beispielsweise:
- Das Backend legt fest, welche Tools überhaupt verfügbar sind.
- Das LLM entscheidet, welches Tool es verwenden möchte.
- Das Backend validiert und führt den Aufruf aus.
- Das LLM bewertet das Ergebnis.
- Das Backend begrenzt Iterationen und Laufzeit.

Das wären denkbare Leitplanken und Vorgaben innerhalb derer ein Agent / LLM entscheiden kann wie der Wokflow dann konkret abläuft.

## Begriffe

Agent: 				Ein System, bei dem ein LLM innerhalb vorgegebener Grenzen selbstständig Entscheidungen über die nächsten Schritte trifft.
Tools: 				Externe Funktionalität die durch ein Backend verfügbar gemacht werden
Agent Loop:			Verbindet wiederholte LLM-Entscheidungen mit der Ausführung von Tools
Dynamic Routing:	Nich deterministische Entscheidung über weiteres Vorgehen
State: 				State beschreibt den aktuellen Zustand einer laufenden Aufgabe bzw. eines Workflows.
Checkpointing: 		Zwischenspeichern des Workflow-States, sodass eine Ausführung später fortgesetzt werden kann.
Persistence: 		Dauerhafte Speicherung von State und Memory.
Context Management: Entscheidung, welche Informationen dem LLM bei einem Aufruf tatsächlich übergeben werden.
Memory Retrieval: 	Gezieltes Abrufen relevanter gespeicherter Informationen.
Dreaming:			Mechanismus, bei dem relevante Informationen aus vergangenen Gesprächen und anderen Kontextquellen asynchron herausgearbeitet und in Memry umgewandelt werden

## Agentenarchitekturen

1. Single-Agent: Ein Agent übernimmt die gesamte Aufgabe und verwendet bei Bedarf verschiedene Tools.
	- Einfach und übersichtlich
	- Für einfache Alltagsaufgaben
2. Multi-Agent: Mehrere spezialisierte Agenten arbeiten zusammen und teilen sich Aufgaben.
	- komplexer (wer hat welchen Kontext)
	- Spezialisierte Agenten für komplexere (Teil-)Aufgaben
	- Schritte können theoretisch paralell abgearbeitet werden
	- Keine Aussage über konkrte Implementierung (siehe 2.1 und 2.2)
	- Für komplexere Aufgaben mit gut trennbaren Teilaufgaben
	2.1 Supervisor Pattern:
	- Ein übergeordneter Agent koordiniert spezialisierte Agenten und delegiert Aufgaben.
	2.2 Orchestrator Pattern: 
	- Eine zentrale Steuerungsinstanz organisiert den Ablauf. Das kann deterministisch programmiert oder teilweise durch ein LLM gesteuert sein.

## Tool Calling und Agent Loop

### Tool Calling

Ein Tool ist im Grunde eine Funktion, die unserer Anwendung zur Verfügung steht und vom LLM angefordert werden kann.

Beispiele:

Tool					Funktion
web_search				Internet durchsuchen
get_weather				Wetterinformationen abrufen
search_documents		Eigene Dokumente durchsuchen
query_database			Datenbankabfrage ausführen
get_github_issue		GitHub-Issue abrufen

Das Backend ergänzt also jede Anfrage um mögliche Toolaufrufe. Das LLM entscheidet ob und inwiefern es zur Bearbeitung der Anfrage eines
der verfügbarenb Tools nutzen möchte. Ist das der Fall, führt das Backend den Toolaufruf aus und fügt das Ergebnis dem Kontext zur 
Bearbeitung durch den nächsten LLM Request hinzu. => NICHT DAS LLM SELBST FÜHRT DEN TOOLAUFRUF AUS!

#### Tool Calling in OpenAI API

Das LLM kennt unsere Tools nicht automatisch. Wir müssen sie bei jedem relevanten API-Aufruf als Teil des Requests übergeben.

Die OpenAI API bietet dafür den Parameter tools.

Vereinfacht sieht das so aus:

``` Python
response = client.responses.create(
    model="gpt-5.2",
    input="Was sind die aktuellen Entwicklungen bei LangGraph?",
    tools=[
        {
            "type": "function",
            "name": "web_search",
            "description": "Search the web for current information.",
            "parameters": {
                "type": "object",
                "properties": {
                    "query": {
                        "type": "string",
                        "description": "The search query"
                    }
                },
                "required": ["query"],
                "additionalProperties": False
            },
            "strict": True
        }
    ]
)
```

Hält das LLM einen Toolaufruf für sinnvoll, wird es einen sog. "Function Call" zurückgeben:

``` JSON
{
    "type": "function_call",
    "name": "web_search",
    "arguments": "{\"query\":\"LangGraph latest developments\"}",
    "call_id": "call_123"
}
```

Die Anwendung führt den "Function Call" aus und liefert das Ergebnis zusammen mit dem bisherigen Kontext zurück an das Modell:

``` Python
response = client.responses.create(
    model="gpt-5.2",
    previous_response_id=response.id,
    input=[
        {
            "type": "function_call_output",
            "call_id": "call_123",
            "output": "Found 5 relevant articles..."
        }
    ]
)
```

#### Structured Output 

Structured Outputs ermöglichen es, das Ausgabeformat eines LLM durch ein JSON Schema verbindlich vorzugeben.

Funktionsweise:

- Das JSON Schema wird über text.format an die OpenAI Responses API übergeben.
- Mit strict: true wird die Generierung durch Constrained Decoding auf schema-konforme Ausgaben eingeschränkt.
- Die Einhaltung des Schemas wird damit technisch sichergestellt, statt lediglich vom Modell angefordert.
- Die fachliche Korrektheit der Inhalte wird dadurch nicht garantiert und muss gegebenenfalls separat geprüft werden.

Beispielaufruf:

``` Python
response = client.responses.create(
    model="gpt-5.2",
    input="Benötigt die Frage eine Websuche?",
    text={
        "format": {
            "type": "json_schema",
            "name": "search_decision",
            "schema": {
                "type": "object",
                "properties": {
                    "requires_search": {"type": "boolean"},
                    "reason": {"type": "string"}
                },
                "required": ["requires_search", "reason"],
                "additionalProperties": False
            },
            "strict": True
        }
    }
)
```

Typische Anwendungsfälle:

- Request Classification und Intent Detection
- Agent Routing und Workflow-Steuerung
- Information Extraction
- Strukturierte Evaluation von LLM-Ausgaben

### Agentic Loop

Die Agentic Loop besteht darin, dass das LLM bei jeder Anfrage entscheidet ob die Informationen ausreichen um die Aufgabe zu bearbeiten oder ob weitere 
Tool Calls gemacht werden. Um enlose Schleifen zu vermeiden können feste Kontrollmechanismen definiert werden.

Typische Kontrollmechanismen:

- Maximale Anzahl an Iterationen
- Timeouts
- Token- und Kostenlimits
- Tool-Berechtigungen
- Validierung von Tool-Parametern
- Fehlerbehandlung und Wiederholungsversuche
- Abbruchbedingungen

## Workflow-Steuerung

1. Sequenzen:		Schritte werden in einer definierten Reihenfolge ausgeführt.
2. Verzweigungen 
	- Abhängig von einer Bedingung wird ein anderer Pfad eingeschlagen.
	- Die Entscheidung kann durch klassischen Programmcode oder durch ein LLM getroffen werden.
3. Schleifen:		Ein Schritt oder eine Gruppe von Schritten wird wiederholt ausgeführt.
4. Dynamische Entscheidungen (Dynamic Routing)
	Das System entscheidet nicht nur anhand einfacher Bedingungen, sondern bestimmt abhängig von der aktuellen Situation selbstständig, welche Schritte sinnvoll sind.

## State und Memory

### State

Aktueller Zustand einer Anfrage, zum Beispiel:

- Task				Warum ist das so?
- Completed Steps	Tool Call 1, Search Database, Web research
- Current Step:		Philosophieren...
- Iterationen:		3/10
- ...

Kann nur während der Ausführung im Arbeitsspeicher oder persistent gespeichert werden.

### Gesprächskontext

Ist klar...

### Memory

Es ermöglicht einem System, relevante Informationen dauerhaft oder über längere Zeiträume zu speichern und bei Bedarf wiederzuverwenden.

Typ						Beschreibung
Short-term Memory		Informationen innerhalb einer laufenden Interaktion
Long-term Memory		Informationen über mehrere Interaktionen hinweg
Semantic Memory			Fakten und Wissen
Episodic Memory			Erinnerungen an vergangene Ereignisse und Erfahrungen


## Frameworks

- LangGraph
- OpenAI Agents SDK
- Pydantic AI