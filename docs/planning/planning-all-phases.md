#### Initialer Plan für Vorgehen

1. Minimales Frontend + Backend + LLM-API, deployt (1,5 Wochen)
	- Copilot Pro abonnieren
	- Minimales Python-Backend mit API bauen
	- (Gemini) LLM-API abonnieren
	- Backend und LLM-API verbinden
	- Minimales TypeScript-Frontend bauen
	- Alles lokal verbinden und testen
	- STRATO VPS XL bestellen
	- Deployment-Strategie definieren und Pipeline bauen
	- Alles deployen und testen
	- Ergebnis: Ein minimaler Chatbot mit stateless Anfrage -> Antwort
2. Agentische Workflows ergänzen (3 Wochen)
	- Grundlagen agentischer Systeme und Tool Calling erarbeiten
	- Anfrageanalyse und Klassifizierung
	- Entscheidungslogik 
	- Erstes Tool definieren und integrieren
	- Agentische Planung und Ausführung implementieren
	- Zwischenergebnisse und Tool-Aufrufe nachvollziehbar machen
	- Ergebnisse überprüfen und gegebenenfalls weitere Untersuchungsschritte ausführen
	- Fehlerbehandlung und Begrenzung der Agenten-Ausführung ergänzen
	- Ergebnis: Nutzer sehen nicht nur eine Antwort, sondern können nachvollziehen, auf welchen Informationen sie basiert.
3. Agentic AI Deepening (1 Woche)
	- LangGraph und seine Möglichkeiten vertiefen
	- OpenAI API und Modellfunktionen genauer untersuchen
	- Ein bis zwei zusätzliche Tools integrieren
	- Mindestens ein eigenes Tool entwickeln
	- Fehlerbehandlung und Tool-Schnittstellen verbessern
	- Ergebnis: Mindestens ein eigenes zusätzliches Tool, tiefere LangGraph und OpenAI API Expertise
4. Personal Intelligence Briefing – MVP (1,5 Wochen)
	- Features
		- Briefing auf Anfrage erstellen.
		- Einen einfachen Research- und Briefing-Workflow implementieren.
		- Rechercheergebnisse strukturiert aufbereiten.
		- Briefing als lesbare Publikation im Frontend anzeigen.
		- Erste grundlegende Personalisierungsmöglichkeiten vorsehen.
	- Skills
		- Structured Outputs und strukturierte LLM-generierte Inhalte.
		- Aufbau datenbasierter Research- und Content-Workflows.
	- Ergebnis: Eine erste funktionierende Briefing-Anwendung. Nutzer können ein Briefing mit vorgegebenen Einstellungen erstellen und anzeigen lassen.
5. Persistence & Personalization (1,5 Wochen) 
	- Features
		- Briefings in PostgreSQL persistieren.
		- Briefing-Übersicht im Frontend.
		- Briefings anzeigen und löschen.
		- Weitere CRUD-Operationen.
		- Briefing-Einstellungen im Frontend bearbeiten.
		- Nutzerprofile bzw. gespeicherte Präferenzen.
		- Briefings anhand der gespeicherten Einstellungen generieren.
	- Skills
		- Datenmodellierung und Persistenz für AI-Anwendungen.
		- Konfigurierbare und personalisierte AI-Workflows.
	- Ergebnis: Eine Anwendung mit persistentem Briefing-Archiv und konfigurierbarer Generierung. Die bisherigen Briefings bleiben dauerhaft verfügbar.
6. RAG & Retrieval Engineering (2 Wochen)
	- Features
		- Triggerbare RAG-Verarbeitung für gespeicherte Briefings.
		- Dokumentenaufbereitung und Chunking.
		- Embedding-Erzeugung.
		- Speicherung in pgvector.
		- Statusanzeige der Verarbeitungsjobs.
		- Retrieval-Tool für den bestehenden Chat-Agenten.
		- Quellenangaben bei abgerufenen Briefings.
		- Fragen über historische Briefings beantworten.
	- Skills
		- Embeddings, Chunking und Document Processing.
		- Vector Databases und semantisches Retrieval.
		- RAG-Architekturen und Retrieval-Strategien.
	- Ergebnis: Eine funktionierende RAG-Pipeline. Der Chat-Agent kann auf Basis gespeicherter Briefings recherchieren und nachvollziehbare Antworten mit Quellenangaben liefern.
7. Evaluation & AI Quality (1 Woche)
	- Features
		- Testdatensätze und definierte Evaluationsfälle.
		- Retrieval-Evaluation.
		- Evaluation der generierten Antworten.
		- Bewertung von Quellenqualität und Groundedness.
		- Regressionstests für AI-Workflows.
		- Ergebnisse dokumentieren und Verbesserungen vergleichen.
	- Skills
		- AI Evaluation und Benchmarking.
		- Retrieval- und LLM-Qualitätsmetriken.
		- Systematische Qualitätsverbesserung von AI-Anwendungen.
	- Ergebnis: Die Qualität der RAG-Pipeline und der generierten Antworten ist messbar. Technische Verbesserungen können anhand reproduzierbarer Tests nachgewiesen werden.

Grundgedanke: Wir haben sehr früh ein tatsächlich erreichbares System und können anschließend jede neue Fähigkeit integrieren und damit demonstrieren.