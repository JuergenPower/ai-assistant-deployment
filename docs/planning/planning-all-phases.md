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
Ergebnis: Ein minimaler Chatbot mit stateless Anfrage -> Antwort
2. Agentische Workflows ergänzen (3 Wochen)
	- Grundlagen agentischer Systeme und Tool Calling erarbeiten
	- Anfrageanalyse und Klassifizierung
	- Entscheidungslogik 
	- Erstes Tool definieren und integrieren
	- Agentische Planung und Ausführung implementieren
	- Zwischenergebnisse und Tool-Aufrufe nachvollziehbar machen
	- Ergebnisse überprüfen und gegebenenfalls weitere Untersuchungsschritte ausführen
	- Fehlerbehandlung und Begrenzung der Agenten-Ausführung ergänzen
Ergebnis: Nutzer sehen nicht nur eine Antwort, sondern können nachvollziehen, auf welchen Informationen sie basiert.
3. Agentic AI Deepening (1 Woche)
	- LangGraph und seine Möglichkeiten vertiefen
	- OpenAI API und Modellfunktionen genauer untersuchen
	- Ein bis zwei zusätzliche Tools integrieren
	- Mindestens ein eigenes Tool entwickeln
	- Fehlerbehandlung und Tool-Schnittstellen verbessern
Ergebnis: Mindestens ein eigenes zusätzliches Tool, tiefere LangGraph und OpenAI API Expertise
4. RAG & Retrieval (2 - 3 Wochen)
	- Grundlagen von RAG, Embeddings, Chunking und Retrieval erarbeiten
	- Dokumentenverarbeitung und Chunking
	- Embeddings und Vector Search
	- Retrieval-Pipeline
	- Integration in den Agenten
	- Quellenanzeige und nachvollziehbare Antworten
	- Retrieval-Qualität untersuchen und verbessern
Ergebnis: Man kann eigene Dokumente als Wissensbasis hinzufügen => Automatischer Verarbeitungsjob. Die Webanwendung kann Fragen auf Basis der eigenen Wissensbasis beantworten.
5. Evaluation & Quality 
- Testdatensätze und Evaluationsfälle
- Retrieval- und Antwortqualität messen
- Tool-Auswahl und Agentenverhalten bewerten
- Regressionstests
- Ergebnisse dokumentieren und Verbesserungen nachweisen
Ergebnis: Die Qualität und Zuverlässigkeit der AI-Anwendung ist messbar und vergleichbar

Grundgedanke: Wir haben sehr früh ein tatsächlich erreichbares System und können anschließend jede neue Fähigkeit integrieren und damit demonstrieren.