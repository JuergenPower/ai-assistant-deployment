# Langfuse

Langfuse ist eine Plattform für Observability von LLM-Anwendungen. Sie erfasst strukturierte Traces eines Anwendungsdurchlaufs und macht damit nachvollziehbar, was innerhalb eines Agenten-Workflows passiert ist.

Langfuse ist **kein Agenten-Framework** und führt den LangGraph-Workflow nicht aus. Die Workflow-Logik bleibt im Backend; Langfuse sammelt und analysiert Informationen über deren Ausführung.

## Wofür ist es nützlich?

Ein LLM-Workflow ist nicht immer deterministisch. Bei einer unerwarteten Antwort reicht es deshalb oft nicht, nur den finalen Text anzusehen. Ein Trace kann zeigen:

- welche Eingabe und welcher Prompt an ein Modell gesendet wurden
- welche Modellantwort zurückkam und welche Token-Nutzung gemeldet wurde
- welche Tools oder Retrieval-Schritte ausgeführt wurden
- wie lange einzelne Schritte dauerten und wo Fehler auftraten
- wie einzelne Schritte zu einem vollständigen Anwendungsdurchlauf gehören

Damit unterstützt Langfuse beim Debugging, beim Vergleichen von Ausführungen und beim Auswerten von Latenz, Nutzung und Kosten. Es ersetzt jedoch nicht allgemeines Infrastruktur-Monitoring für CPU, Speicher, Container oder Datenbanken.

## Zentrale Begriffe

| Begriff | Bedeutung |
| --- | --- |
| **Trace** | Zusammenhängender Durchlauf, zum Beispiel eine Anfrage vom Eingang bis zur finalen Antwort |
| **Observation** | Einzelner Schritt innerhalb eines Traces, zum Beispiel ein Tool-Aufruf oder Retrieval-Schritt |
| **Generation** | Observation für eine Modellgenerierung; kann Modell, Ein- und Ausgabe, Token-Nutzung, Latenz und Kosten enthalten |
| **Session** | Gruppierung zusammengehöriger Traces, zum Beispiel mehrere Nachrichten einer Unterhaltung |

Observations können verschachtelt werden. So lässt sich die Struktur eines mehrstufigen LangGraph-Workflows im Trace abbilden. Zusätzliche Attribute wie `user_id`, `session_id`, Tags, Umgebung oder Workflow-Version erleichtern später das Filtern und Vergleichen.

## Architektur im eigenen Backend

Für unser FastAPI-Backend sähe der Datenfluss grundsätzlich so aus:

```text
Frontend ── Anfrage ──> FastAPI / LangGraph
                            │
                            ├── Workflow-Schritte und Modellaufrufe
                            │
                            └── Langfuse SDK / Callback Handler
                                      │
                                      └── Trace-Daten ──> Langfuse API und Worker
                                                               │
                                                               └── Speicherung und Langfuse UI
```

Das SDK instrumentiert Modellaufrufe und Workflow-Schritte. Für LangChain- und LangGraph-Komponenten kann ein Langfuse-Callback-Handler Traces aufzeichnen; eigenen Code, der nicht über diese Callbacks läuft, kann man bei Bedarf zusätzlich manuell instrumentieren.

Die SDKs puffern Trace-Ereignisse und übertragen sie im Hintergrund gebündelt. So muss das Backend nicht für jeden einzelnen Schritt synchron auf die Langfuse-Oberfläche warten. Trotzdem sollte die Anwendung Fehler beim Versand und das Verhalten bei Shutdowns berücksichtigen, damit gepufferte Daten nicht unnötig verloren gehen.

Bei selbst gehostetem Langfuse nimmt der Web-Dienst API- und UI-Anfragen entgegen; ein Worker verarbeitet Ereignisse asynchron. Zur aktuellen Self-Hosting-Architektur gehören außerdem PostgreSQL, Redis/Valkey, ClickHouse und Objektspeicher. Langfuse ist daher mehr als ein einzelner Container und bringt bei Self-Hosting Betriebsaufwand für Ressourcen, Backups, Updates und Überwachung der eigenen Observability-Plattform mit.

## Kosten und Token-Nutzung

Langfuse kann Token-Nutzung und Kosten pro Modellaufruf speichern. Kosten können entweder aus der Modellantwort übernommen oder anhand der erfassten Nutzung und eines Modellpreises berechnet werden. Dafür muss die Integration die Nutzung liefern und das Modell korrekt benannt sein; für nicht enthaltene Modelle lassen sich eigene Preise konfigurieren.

Der angezeigte Wert ist nicht automatisch identisch mit der Provider-Rechnung. Preise, Rabatte, Batch-Nutzung und weitere Abrechnungsdetails können abweichen. Für eine Benutzeroberfläche sollten wir deshalb zwischen **geschätzten Workflow-Kosten** und einer **verbindlichen Abrechnung** unterscheiden. Langfuse zeigt Beobachtungs- und Nutzungsdaten, ist aber nicht die maßgebliche Rechnungsquelle von OpenAI.

## Langfuse und Status im Frontend

Langfuse eignet sich für die nachträgliche Analyse eines Traces. Es sollte aber nicht die Quelle für den Live-Status eines laufenden Workflows im Frontend sein.

Für eine Live-Anzeige sollte unser Backend den Workflow-Status selbst an das Frontend übertragen, zum Beispiel über Server-Sent Events oder WebSockets. Die Anwendung kann dabei einen eigenen Request- oder Run-Identifier verwenden und diesen auch als Trace-Metadatum in Langfuse speichern. So lassen sich eine Anzeige im Produkt und die zugehörige technische Analyse verbinden, ohne das Frontend direkt an Langfuse zu koppeln.

## Datenschutz und Betrieb

Traces können Prompts, Antworten, Tool-Eingaben und abgerufene Dokumentinhalte enthalten. Diese Daten können vertraulich oder personenbezogen sein. Vor der Aktivierung sollte daher festgelegt werden:

- welche Felder überhaupt erfasst werden
- ob sensible Werte maskiert oder ausgelassen werden
- wer Zugriff auf Traces hat und wie lange Daten gespeichert bleiben
- ob Cloud-Betrieb für die jeweiligen Daten zulässig ist oder Self-Hosting erforderlich ist

## Merksatz

**LangGraph steuert den Workflow; Langfuse macht dessen Ausführung beobachtbar.** Das Backend bleibt für Laufzeit, Benutzer-Status und Geschäftslogik verantwortlich. Langfuse ergänzt Tracing, Debugging und Auswertung.

## Weiterführende Links

- [Langfuse: Observability-Überblick](https://langfuse.com/docs/observability/overview)
- [Langfuse: Datenmodell](https://langfuse.com/docs/observability/data-model)
- [Langfuse: LangChain- und LangGraph-Integration](https://langfuse.com/integrations/frameworks/langchain)
- [Langfuse: Token- und Kostenverfolgung](https://langfuse.com/docs/observability/features/token-and-cost-tracking)
- [Langfuse: Self-Hosting und Architektur](https://langfuse.com/self-hosting)
