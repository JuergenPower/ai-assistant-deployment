# LLM Theorie

## Begriffe

- LLM (Large Language Model): Das eigentliche KI-Modell, beispielsweise Gemini, GPT oder Claude.
- LLM Provider: Der Anbieter, der das Modell betreibt und zur Verfügung stellt.
- LLM API: Die Schnittstelle, über die unsere Anwendung mit dem Modell kommuniziert.
- Inferenz: Anwendung eines bereits trainierten Modells auf neue Eingaben.
- Multimodale Modelle:  können unterschiedliche Arten von Daten verarbeiten und/oder erzeugen, nicht nur Text.


## LLM

Ein LLM ist ein Neuronales Netz das mit Textdaten trainiert wurde. Basierend auf Textinput entscheidet es welcher Token wahrscheinlich als nächstes folgt.

Es gibt aber auch Modelle die mit anderen "Modalitäten umgehen können:

Modalität	Beispiel
Text		Fragen beantworten, Texte generieren
Bild		Screenshots analysieren, Objekte erkennen
Audio		Sprache verstehen, Sprache erzeugen
Video		Videoinhalte analysieren
Dokumente	PDFs mit Text und visuellen Inhalten interpretieren

## LLM API

- HTTP POST Request (JSON)
	{
		"model": "cheap-model",
		"messages": [
			{
				"role": "user",
				"content": "What's RAG?"
			}
		]
	}
- Provider verarbeitet die Anfrage
	- Authentifizierung
	- Tokenisierung
	- Inferenz
	- Generierung
- HTTP Response (JSON)
	{
		"choices": [
			{
				"message": {
					"role": "assistant",
					"content": "RAG steht für Retrieval-Augmented Generation ..."
				}
			}
		]
	}
	
### Relevante Konzepte

- Modelle:					Welche Modelle bietet der Provider?
- Tokens:					Verarbeitung und Abrechnung von Text
- Kontext:					Wie viel Kontext kann ein Modell maximal verarbeiten?
- Input/Output Preis:		Kosten von Eingabe und Ausgabetokens
- System Prompt:			Wie definiert man Grundlegende Modellverhaltensregeln?
- Conversation History:		Gesprächskontext erhalten
- Streaming:				Übertragung von Antworten während Generierung
- Embeddings:				Umwandeln von Text in Vektoren
- Tool Calling:				Wie kann ein Modell externe Tool aufrufen

### Was kann eine LLM API?

Eine LLM API stellt Modellfunktionen bereit. Üblicherweise müssen Funktionen wie

- Gesprächsverwaltung
- Speichern von Chats
- Benutzerverwaltung
- RAG Funktionen und Dokumentenverwaltung
- Agentenlogik
- Tool Calling

selbst implementiert werden.

## Provider

### Einige der bekanntesten LLM Anbieter

- OpenAI (GPT-Modelle): 						Einer der führenden Anbieter. Breites API-Angebot, Tool Calling, strukturierte Ausgaben, Embeddings und multimodale Modelle.
- Google DeepMind / Google (Gemini-Modelle): 	Leistungsfähige multimodale Modelle, lange Kontextfenster und Integration ins Google-Cloud-Ökosystem, multimodale Embeddings
- Anthropic (Claude-Modelle): 					Besonders bekannt für starke Sprachverarbeitung, Coding und agentische Anwendungen.
- Meta (Llama-Modelle): 						Bekannt für offene Modellgewichte, die auch selbst betrieben und angepasst werden können.
- Mistral AI: 									Europäischer Anbieter mit offenen und proprietären Modellen. Für uns auch wegen europäischer Datenverarbeitung interessant.
- DeepSeek: 									Bekannt für leistungsfähige Reasoning- und Coding-Modelle sowie vergleichsweise günstige API-Angebote.

### Plattformen für verschiedene Modelle

- OpenRouter					Einheitliche API für zahlreiche Modelle und Provider
- Microsoft Azure AI Foundry	Modellplattform mit Enterprise- und Azure-Integration
- AWS Bedrock					Verschiedene Modelle über AWS
