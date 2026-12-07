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

- Workflow Infos: Was ist bei einer Anfrage konkret passiert
- Aggregierte Kosten Infos: Aggregierte Kosten aller APIs
	- OpenAI API Kosten
	- Tavily Credit Usage
	
In einem ersten Schritt wird untersucht ob und inwiefern LangSmith hier einzahlen kann.