# Phase 2: Agentic Workflows

## Ziel:

- Überblick über grundlegende Konzepte (dokumentiert)
- Entscheidung für ein geeignetes Framework (Begründung, Nachteile)
- Backend funktioniert weiterhin, enthält aber einen vorgeschalteten agentic Workflow
- Mindestens ein zusätzliches Tool/Feature + Entscheidungslogik um es einzusetzen
- Im Frontend sollten grundlegende Infos sichtbar sein
	- Workflow Infos
	- Kosten

Im Weiteren werden Enscheidungen und Konkretisierungen beim Vorgehen dokumentiert	

## Framework

LangChain ist eine Art Ökosystem mit 3 Produkten:

- LangChain: Komponentenbibliothek
- LangGraph: Framework für Agentenworkflows
- LangSmith: Plattform für Tracing, Debuggin, Evaluation und Monitoring

Es scheint eines der bekanntesten wenn nicht das bekannteste Tool für agentische Workflows zu sein.
Es passt gut in ein Showcaseprojekt und auch die Auswertung der Ausschreibungen bestätigt, dass es ein gefragtes Werkzeug ist.

=> Daher ist klar: LangChain macht Sinn

## Tools

Als erstes soll der Agent duch 2 Tools grundlegende Fähigkeiten bekommen:

- web_search: Suchanfragen im Internet
- web_extract: Suchergebnisse oder URLs vom User untersuchen

Google und auch Microsoft bieten ihre APIs seltsamerweise nicht mehr an. 

=> Tavily API (https://auth.tavily.com/)

## Infos

Im Frontend sollen sichtbar sein:

- Workflow-Infos: Was ist bei einer Anfrage konkret passiert
	- LangSmith zeichnet den Trace für Debugging und spätere Analyse auf
	- Den Live-Status eines laufenden Workflows liefert das Backend selbst, zum Beispiel per SSE oder WebSocket
	- Request-/Run-ID mit dem zugehörigen LangSmith-Trace verknüpfen
- Aggregierte Kosten Infos: Aggregierte Kosten aller APIs
	- OpenAI: Token-Nutzung und Kosten pro Modellaufruf in LangSmith erfassen und die Genauigkeit prüfen
	- Tavily: Credit-Nutzung im Backend erfassen und mit den OpenAI-Kosten aggregieren

Ergenis:

- Workflow-Infos: Was ist bei einer Anfrage konkret passiert
	- Die LangSmith Infos dienen eher als tiefe Einblicke für Debugging und Monitoring
	- Die Workflow Übersicht speist sich nicht aus LangSmith
	- Die Workflow Infos für unser Frontend werden beim Run selbst erstellt und direkt mit der response zurückgeschickt
- Aggregierte Kosten Infos: Aggregierte Kosten aller APIs
	- Wir verwenden keine Kostenschätzung sondern greifen direkt auf die entsprechenden usage API endpoints zu
	- Insbesondere bei Tavily liefert der endpoint leider nur Stände von vor etwa einer Stunde

## Monitoring Lösung

Einige Optionen wurden recherchiert:

- LangSmith
	- Self-hosted (nur in der teuren Enterprise-Version)
	- Cloud
- Langfuse
	- Self-hosted (braucht zu viele Ressourcen)
	- Cloud
- OpenTelemetry (viel größerer Aufwand)


=> Start mit der naheliegenden LangSmith-Cloud-Lösung
