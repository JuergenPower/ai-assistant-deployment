# LangSmith

LangSmith ist eine Plattform von LangChain für **Observability und Evaluation von LLM-Anwendungen**. Sie kann die Ausführung eines Agenten-Workflows aufzeichnen und in einer Weboberfläche untersuchbar machen.

LangSmith ist kein Agenten-Framework und führt unseren Workflow nicht aus. **LangGraph steuert den Ablauf; LangSmith zeichnet ausgewählte Informationen darüber auf und hilft, sie auszuwerten.**

## Wofür ist LangSmith nützlich?

Bei einer unerwarteten Antwort kann man einen einzelnen Durchlauf öffnen und nachvollziehen:

- welche Schritte und Modellaufrufe stattgefunden haben
- welche Ein- und Ausgaben die einzelnen Schritte hatten
- welche Tools aufgerufen wurden und welche Ergebnisse zurückkamen
- wie lange Schritte dauerten und wo Fehler auftraten
- welche Modellnutzung gemeldet wurde

Das hilft beim Debugging, beim Vergleichen verschiedener Durchläufe und beim Beobachten der Anwendung im Betrieb. LangSmith bietet außerdem Funktionen für Evaluation: Beispiele und Datensätze können genutzt werden, um Ausgaben anhand von Kriterien zu bewerten und Änderungen vergleichbar zu testen.

## Zentrale Begriffe

| Begriff | Bedeutung |
| --- | --- |
| **Run** | Ein einzelner Arbeitsschritt, zum Beispiel ein Modellaufruf, Tool-Aufruf oder Retrieval |
| **Trace** | Zusammenhängender Baum von Runs für eine Operation, zum Beispiel eine Nutzeranfrage samt Agentenschritten |
| **Thread** | Gruppierung mehrerer Traces, die zu einer Unterhaltung mit mehreren Nachrichten gehören |
| **Feedback / Score** | Bewertung eines Runs oder Ergebnisses, zum Beispiel durch einen Nutzer oder einen Evaluator |
| **Metadata / Tags** | Zusatzinformationen zum Filtern und Gruppieren, etwa Umgebung, Workflow-Version oder Feature |

Ein einzelner Chat-Turn ist normalerweise ein Trace. Mehrere Turns derselben Unterhaltung können über eine gemeinsame Thread-ID gruppiert werden. Runs innerhalb eines Traces behalten ihre Beziehungen zueinander, sodass der Ablauf eines Agenten als verschachtelte Struktur sichtbar wird.

## Architektur mit unserem Backend

Für unser FastAPI- und LangGraph-Backend sieht der Datenfluss vereinfacht so aus:

```text
Frontend ── Anfrage ──> FastAPI / LangGraph
                            │
                            ├── Modellaufrufe und Tools
                            │
                            └── LangSmith-Tracing
                                      │
                                      └── Trace-Daten ──> LangSmith Cloud
                                                               │
                                                               └── Web UI: Traces, Runs, Auswertung
```

Bei LangChain- und LangGraph-Komponenten kann LangSmith die Runs über die vorhandene Tracing-Integration automatisch erfassen. Typischerweise wird Tracing über Umgebungsvariablen und einen API-Schlüssel aktiviert. Für Anwendungsschritte außerhalb der instrumentierten Komponenten kann man eigene Runs ergänzen.

Damit LangSmith einen Trace einer bestimmten Umgebung zuordnet, werden Agent und Umgebung konfiguriert. Für eine Unterhaltung kann außerdem eine Thread-ID als Metadatum mitgegeben werden. Eine eigene Request- oder Run-ID kann helfen, den Backend-Request mit dem Trace in LangSmith zu verbinden.

## Was LangSmith nicht ersetzt

- **Live-Status im Frontend:** LangSmith ist für Aufzeichnung und Analyse gedacht, nicht als Transport für den aktuellen Fortschritt. Den Live-Status sollte unser Backend selbst liefern, etwa per Server-Sent Events (SSE) oder WebSocket.
- **Produktionsabrechnung:** Modellnutzung und Kosten können in Runs sichtbar sein, sofern Provider-Integration oder Anwendung die entsprechenden Nutzungsdaten mitschickt. Wir sollten prüfen, ob diese Werte für unsere konkreten OpenAI-Aufrufe vollständig und korrekt erfasst werden. Tavily-Credits sind separat im Backend zu erfassen; LangSmith kennt diese nicht automatisch.
- **Allgemeines Server-Monitoring:** CPU, RAM, Containerzustand und Datenbanken gehören weiterhin in Infrastruktur-Monitoring.

LangSmith-Kosten pro Run sind nützlich für Analyse und Schätzungen, aber nicht automatisch die verbindliche Rechnung des Modellanbieters. Für eine Anzeige im Produkt sollten die erfassten Werte mit der OpenAI-Abrechnung abgeglichen werden.

## Cloud und Datenschutz

Bei LangSmith Cloud werden Trace-Daten aus unserem Backend an LangSmith übertragen. Je nach Instrumentierung können diese Prompts, Modellantworten, Tool-Eingaben und Tool-Ergebnisse enthalten. Vor Aktivierung sollten wir daher festlegen, welche Daten erfasst oder maskiert werden, und prüfen, ob die Übertragung für unsere Daten zulässig ist. API-Schlüssel gehören in Umgebungsvariablen bzw. die Secret-Verwaltung und nicht in den Quellcode.

Der Vorteil der Cloud-Variante: Wir müssen keine eigene Observability-Plattform mit Datenbanken, Warteschlangen, Backups und Updates auf dem Ubuntu-Server betreiben.

## Merksatz

**LangGraph führt den Agenten aus; LangSmith zeichnet Runs zu Traces auf und macht sie auswertbar.** Den Live-Status und die anwendungsweite Kostenaggregation verantwortet weiterhin unser Backend.

## Weiterführende Links

- [LangSmith: Observability-Konzepte](https://docs.langchain.com/langsmith/observability-concepts)
- [LangSmith: LangChain-Tracing](https://docs.langchain.com/langsmith/trace-with-langchain)
- [LangSmith: Threads](https://docs.langchain.com/langsmith/threads)
- [LangSmith: Offizielle Dokumentation](https://docs.langchain.com/langsmith/)
