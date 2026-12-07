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
3. Eigenständige RAG-Pipeline (1,5 Wochen)
	- Grundlagen von RAG, Embeddings, Chunking und Retrieval erarbeiten
	- LLM-Anbieter und Embedding-Modell auswählen
	- Dokumentenquellen und unterstützte Formate festlegen
	- Dokumente einlesen und Text extrahieren
	- Chunking-Strategie implementieren
	- Embeddings erzeugen
	- Vektordatenbank auswählen und einrichten
	- Embeddings und Metadaten speichern
	- Semantische Suche implementieren
	- Retrieval anhand eigener Testfragen überprüfen und verbessern
Ergebnis: Eine eigenständig nutzbare Pipeline, die Dokumente verarbeitet und relevante Textabschnitte zu einer Anfrage findet.
4. RAG in die Anwendung integrieren (1,5 Wochen)
	- Schnittstelle zwischen Backend und RAG-Komponente definieren
	- RAG-Suche aus dem Backend aufrufen
	- Gefundene Textabschnitte als Kontext an das LLM übergeben
	- Antwortgenerierung mit Dokumentenkontext implementieren
	- Antworten mit und ohne passenden Kontext testen
	- Fehlerfälle und fehlende Suchergebnisse behandeln
Ergebnis: Die Webanwendung kann Fragen auf Basis einer eigenen Wissensbasis beantworten.
5. Quellen und Untersuchungsergebnisse im Frontend darstellen (2 Wochen)
	- Datenstruktur für Antworten und Quellen definieren
	- Backend um Quelleninformationen erweitern
	- Antwort und Quellen getrennt übertragen
	- Quellen im Frontend darstellen
	- Verknüpfung zwischen Antwort und verwendeten Dokumenten ermöglichen
	- Untersuchungsergebnisse und relevante Textauszüge nachvollziehbar darstellen
	- Darstellung und Nachvollziehbarkeit testen


Ergebnis: Das System kann eigenständig entscheiden, wie eine Anfrage untersucht werden soll, geeignete Informationsquellen verwenden und nachvollziehbare Ergebnisse liefern.

Grundgedanke: Wir haben sehr früh ein tatsächlich erreichbares System und können anschließend jede neue Fähigkeit integrieren und damit demonstrieren.