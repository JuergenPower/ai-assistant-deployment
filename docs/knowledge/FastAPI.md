# FastAPI Grundlagen

FastAPI ist ein Python-Backend-Framework: Es verbindet HTTP-Anfragen mit Python-Funktionen und hilft, daraus HTTP-Antworten zu erzeugen.

## Python und virtuelle Umgebungen

- Python-Interpreter: Das Programm, das Python-Code ausführt.
- Virtuelle Umgebung (venv): Ein projektbezogener Bereich für installierte Pakete. Sie nutzt eine installierte Python-Version, hält aber die Projektpakete von anderen Projekten getrennt.
- Die venv ist keine Sicherheitsgrenze und wird üblicherweise nicht eingecheckt.
- Aktivieren verändert den Suchpfad der aktuellen Shell. In einem neuen Terminal muss sie erneut aktiviert werden.
- Die venv selbst dokumentiert nicht, welche Python-Version das Projekt verwenden soll. Das wird separat festgelegt. Hier verwenden wir Python 3.14; getestet wurde mit 3.14.3.
- Eine Abhängigkeitsdatei hält fest, welche Pakete installiert werden sollen. Sie hilft, die Umgebung für andere Entwickler nachzubilden.

## Pakete, Module und python -m

- Ein Modul ist meist eine Python-Datei, zum Beispiel main.py, deren Modulname main ist.
- Ein Paket ist eine Sammlung von Modulen. FastAPI und Uvicorn sind installierte Pakete.
- python -m NAME startet ein Modul mit genau dem Python-Interpreter, auf den python gerade zeigt. Zum Beispiel startet python -m pip das passende pip für die aktive venv.
- requirements.txt listet unsere direkten Pakete. uvicorn[standard] bedeutet: Uvicorn plus sein optionales, von Uvicorn definiertes Extra standard. == legt die Paketversion fest.

## FastAPI, ASGI und Uvicorn

- FastAPI ist unsere Anwendung: Sie kennt die Routen und deren Python-Funktionen.
- ASGI ist die Schnittstelle, über die ein Python-Webserver mit einer Webanwendung kommuniziert.
- Uvicorn ist der ASGI-Server: Er startet, wartet auf HTTP-Anfragen und übergibt sie an FastAPI.

Startbefehl:

python -m uvicorn main:app --reload

- python -m uvicorn: Starte Uvicorn mit dem aktiven Python.
- main:app: Importiere das Modul main und verwende daraus das Objekt app.
- --reload: Starte Uvicorn bei Codeänderungen während der Entwicklung neu.

Uvicorn ist hier der Einstiegspunkt. Deshalb braucht die App zunächst keine eigene main()-Funktion.
