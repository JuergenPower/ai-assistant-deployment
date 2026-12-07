# Phase 1: Projekt Setup

## Ziel:

Ein Benutzer kann:
1. Die Anwendung über eine öffentliche URL aufrufen.
2. Sich authentifizieren.
3. Eine Frage in ein Frontend eingeben.
4. Die Frage an das Backend senden.
5. Eine Antwort von einem externen LLM erhalten und anzeigen.
Dabei müssen bereits folgende Grundlagen funktionieren:
- Sichere Kommunikation über HTTPS.
- Zugriffsschutz, sodass fremde Personen die Anwendung nicht nutzen können.
- Sichere Speicherung des LLM API Keys ausschließlich auf dem Server.
- Deploybares Setup mit nachvollziehbarem Deployment-Prozess.
- Eine Architektur, die spätere Erweiterungen nicht unnötig erschwert.

## Schritte:
Nr.		Arbeitspaket	Ergebnis
1		LLM API			Anbieter auswählen, Account einrichten, API Key beschaffen
2		Backend			Verantwortlichkeiten, API-Schnittstelle und LLM-Integration planen
3		Frontend		Technologie und grundlegende Struktur festlegen
4		Server			VPS-Anbieter und Tarif final auswählen und bestellen
5		Deployment		Deployment- und Infrastrukturstrategie festlegen
	1	Docker Engine und Compose installieren
	2	Backend containerisieren
	3	Frontend containerisieren
	4	Lokales Docker-Compose-Setup testen
	5	GHCR einrichten
	6	GitHub Actions Pipeline erstellen
	7	Images auf dem VPS deployen
	8	Reverse Proxy und HTTPS einrichten
	9	Gesamtsystem testen
	
	
Im Weiteren werden Enscheidungen und Konkretisierungen beim Vorgehen dokumentiert	


## LLM API

### Bekannte Provider

- OpenAI (GPT-Modelle): 						Einer der führenden Anbieter. Breites API-Angebot, Tool Calling, strukturierte Ausgaben, Embeddings und multimodale Modelle.
- Google DeepMind / Google (Gemini-Modelle): 	Leistungsfähige multimodale Modelle, lange Kontextfenster und Integration ins Google-Cloud-Ökosystem, multimodale Embeddings
- Anthropic (Claude-Modelle): 					Besonders bekannt für starke Sprachverarbeitung, Coding und agentische Anwendungen.
- Meta (Llama-Modelle): 						Bekannt für offene Modellgewichte, die auch selbst betrieben und angepasst werden können.
- Mistral AI: 									Europäischer Anbieter mit offenen und proprietären Modellen. Für uns auch wegen europäischer Datenverarbeitung interessant.
- DeepSeek: 									Bekannt für leistungsfähige Reasoning- und Coding-Modelle sowie vergleichsweise günstige API-Angebote.

### Kurze Auswertung der Ausschreibungen:

OpenAI: 	9
Gemini: 	4
Claude: 	5
Llama: 		3
Mistral: 	2
DeepSeek: 	1

Besonders relevant für unser Projekt:
- Textgenerierung
- Embeddings für RAG
- Agentic Workflows

OpenAPI bietet
- Textgenerierung
- Embeddings für RAG
- Function / Tool Calling
- Agentic Workflows
- MCP-Integration
- Strukturierte JSON-Ausgaben
- Multimodale Eingaben
- Streaming

Es bietet mit OpenAI GPT-6 Luna ein gutes und günstiges Modell.

=> Genug Gründe um mit OpenAI API zu starten.

## Backend

Für Phase 1 gibt es technisch kein zwingendes Arrgument für Python.

Der entscheidende Punkt ist: AI Engineering besteht nicht nur daraus, eine LLM-API aufzurufen. 
Python ist vor allem deshalb so verbreitet, weil sich rund um die eigentliche Modellintegration 
ein großes Ökosystem entwickelt hat. Python hat für diese Aufgaben ein besonders breites Ökosystem.

Kriterium				FastAPI			Flask			Django
API-Entwicklung			Sehr 			gut	Gut			Gut
Async / I/O				Sehr gut		Eingeschränkt	Gut
Automatische API-Doku	Ja				Erweiterung		Erweiterung
Schlanker Einstieg		Ja				Ja				Eher nein
Größere AI-Anwendung	Sehr gut		Gut				Gut

In den 50 betrachteten Ausschreibungen kommt nur FastAPI (6 mal) vor.

=> Sprache: 			Python
=> Framework:  			FastAPI
=> API:					Schritt 1: POST Responses endpoint (https://api.openai.com/v1/responses)
=> Sicherheit:			Schritt 1: Einfacher Authentifizierungs-Token zum Schutz des Backends

## Server

Keine große Recherche. STRATO bietet solide Serverangebote aus Europa zu vernünftigen Preisen. 
STRATO ist der Testsieger bei https://www.vps-hosting-testsieger.de/de/vps/

=> STRATO Server it is!

Bestellt:
- Linux Server (VPS XL)
- 8 Kerne
- 480 GB NVMe
- 16 GB RAM
- 39 Euro/Monat

### Server Grundlagen

Der STRATO VPS kommt nicht mit einem installierten Betriebssystem. Zur Auswahl für die Installation stehen:

Distribution	Einordnung
Ubuntu			Sehr verbreitet, gute Dokumentation, großes Ökosystem
Debian			Sehr stabil, konservative Softwareauswahl, Grundlage von Ubuntu
AlmaLinux		Enterprise-orientiert, kompatibel zu Red Hat Enterprise Linux
Rocky Linux		Ebenfalls Enterprise-orientiert und RHEL-kompatibel

Ich bin kein Linux Server Experte. Um von der größtmöglichen Dokumentation und einem breiten Ökosystem zu profitieren starte ich mit Ubuntu.

### Grundlegende Schritte bei der Servereinrichtung

- Zugriff über SSH und einem SSH key
- admin user anlegen und der sudo gruppe zuweisen
- SSH-Zugang für admin user einrichten
- Passwortauthentifizierung über SSH ist deaktivieren
- Direkter Root-Login über SSH deaktivieren => nur noch admin user erlaubt
- system aktualisieren (apt)
- Firewall einrichten (ERST port 22/tcp freigeben dann ufw enablen!)
- Docker intallieren
- Docker compose installieren
- Reverse Proxy einrichten
- HTTPS einrichten
- Zugriff auf container registry einrichten
- Secrets (zum Beispiel openAI API Key) nur auf Server bereitstellen

## Frontend

Meine Projektidee beinhaltet nicht einfach eine Chat Oberfläche die man zum Beispiel mit OpenWebUI günstig haben könnte.

Der AI Investigation Assistant soll später beispielsweise:

- Untersuchungsschritte und Agentenaktivitäten darstellen.
- Rechercheergebnisse und Quellen präsentieren.
- Unterschiedliche Informationsquellen integrieren.
- Interaktive Ergebnisse und technische Analysen ermöglichen.

Dazu benötige ich mehr Freiheit und Flexibilität. Obwohl der Fokus des Projekts nicht Frontendentwicklung ist, werde ich das Frontend selbst bauen.

### Framework

Pragmatische Auswertung der 50 Stellenausschreibungen:

React: 		7
Angular: 	4
Vue: 		1

Das heißt 3 gute Gründe sprechen für React:

1. Arbeitsmarktrelevanz: React liegt in der Stichprobe vorne
2. AI-Ökosystem: Viele AI-Anwendungen und SDKs bieten React-Integrationen, beispielsweise für Streaming und Chat-Oberflächen
3. Geringer Lernaufwand: Nur Grundlagen, die für die Anwendung erforderlich sind

=> Zusammenfassung: Eigenes React Frontend

## Deployment

Wir verwenden eine Docker-basierte Deployment-Architektur mit GitHub Actions und GitHub Container Registry.
Das Ziel ist ein reproduzierbarer Prozess, bei dem wir Anwendungen über GitHub aktualisieren und anschließend kontrolliert auf unserem VPS bereitstellen.

### Architektur

#### Entwicklung

- GitHub Repository: 			React / TypeScript · FastAPI / Python · Dockerfiles
- CI - GitHub Action:			Images bauen und pushen
- GitHub Container Registry		Frontend und backend images

#### Betrieb

Betrieben wird das Ganze auf dem STRATO VPS mit Ubuntu Betriebssystem

- Docker						pullt images aus GHCR
- Frontend						Nginx + statische React-Dateien
- Backend API					FastAPI (Python)
- Reverse Proxy					HTTPS Weiterleitung an Frontend und Backend (Caddy)

###  Komponenten

Komponente					Technologie (potentielle neue Skills)
Container Runtime			Docker Engine
Container-Orchestrierung	Docker Compose
Image Repository			GitHub Container Registry
CI-Pipeline					GitHub Actions
Backend						FastAPI / Python
Frontend					React / TypeScript, als statische Dateien ausgeliefert
Reverse Proxy				Caddy
HTTPS						Erledigt Caddy mit

### Ablauf eines Deployments

1. Wir entwickeln lokal und committen den Code nach GitHub.
2. GitHub Actions baut die Docker Images.
3. GitHub Actions veröffentlicht die Images in GHCR.
4. Wir verbinden uns per SSH mit dem VPS.
5. Docker Compose lädt die neuen Images herunter.
6. Docker Compose aktualisiert und startet die Container.

