# (Strato) Server Grundwissen

STRATO ist nur ein Provider. Im Allgemeinen geht es also hier um Linux Server Grundwissen. Ich habe mich für ein Ubuntu 24.04 Betriebssystem entschieden

## Verbindung zum Server

Die Verbindung erfolgt über eine Secure Shell (SSH). Dafür muss der Server meinen public SSH Key kennen und ihm vertrauen und umgekehrt. Danach:

- ssh root@85.215.189.16

Auf diese Weise wird wird auch das root Passwort nicht benötigt. Stattdessen jedoch die Passphrase zum Zugriff auf den private SSH key. 

Ergebnis sollte sein:

root@ubuntu:~#         => user@host:        ~ = home/user Verzeichnis          # = root/Administrator session

- exit			=> beendet die SSH Sitzung

## Shell Befehle

- cat /etc/os-release			Zeigt Inhalt der datei /etc/os-release
- nproc							Zeigt Anzahl der Prozessoren
- free -h						Zeigt RAM Nutzung (human readable)
- df -h							Zeigt die verfügbaren Dateisysteme und deren Speicherplatz 
- pwd							Print working directory
- ls 							Zeigt Dateien und Verzeichnisse im aktuellen Verzeichnis
- ls /etc						Zeigt Dateien und Verzeichnisse in /etc
- ls -la /etc					Zeige zusätzliche metainfos (-l) und auch versteckte Dateien (-a)
- chmod u=rwx,g=rx,o=rx /home	Zetze Rechte für Ordner/Datei (alternativ: chmod 755 ordner)
- adduser admin					Erstellt u.a. Benutzerkonto admin, Benutzergruppe admin, home Verzeichnis /home/admin und grundlegende Benutzerkonfiguration
- adduser --ingroup users admin	Erstellt user und weist ihm direkt eine Primärgruppe zu
- usermod -aG sudo admin		Verändert das Benutzerkonto "admin", -a Bestehende Grupenmitgliedschaften beibehalten, -G sudo Benutzer zur Gruppe sudo hinzufügen
- id admin						Zeigt user ud gruppen IDs für user admin an
- sudo apt update				Lädt die aktuellen Paketlisten aus den konfigurierten Paketquellen herunter
- apt list --upgradable			Zeigt nur anhand der lokalen Paketlisten potentielle updates an
- sudo apt upgrade				Führt upgrades tatsächlich aus
- sudo ss -tulpen 				Zeigt offene Netzwerkports auf dem Server, welche Dienste darauf lauschen und über welche IP-Adressen sie erreichbar sind
- sudo ufw status				Zeigt status der "unkomplicated firewall"
- sudo ufw show added			Zeigt Regeln, auch wenn firewall "inactive" ist
- sudo ufw allow 22/tcp			Dieser Befehl erlaubt eingehende TCP-Verbindungen über Port 22 (üblicherweise eine SSH-Verbindung)
- sudo ufw enable				Aktiviert die UFW
- sudo apt install curl			Installiert curl
- sudo apt install ca-certificates										Installiert ca-certificates
- scp Caddyfile admin@85.215.189.16:/opt/ai-investigation-assistant/	Datei auf Server übertragen

## Verzeichnisstruktur

Keine Laufwerke wie C:\ oder D:\, alles hängt unter dem Wurzelverzeichnis /, z.B.:

Verzeichnis		Zweck
/etc			Konfigurationsdateien
/home			Persönliche Verzeichnisse normaler Benutzer
/root			Persönliches Verzeichnis von root
/usr			Programme und gemeinsam genutzte Ressourcen

## Benutzer, Gruppen und Rechte

Es gibt in Linux für jede Datei und jedes Verzeichnis standardmäßig 3 unterschiedliche Berechtigungsmodi für

- Owner
- Group
- Others

Jeder wird wiederum durch 3 Zeichen dargestellt die für lesen, schreiben und ausführen stehen. Zum Beispiel:

drwxr-xr-x

bedeutet also, es handelt sich um ein Verzeichnis:

- Owner kann lesen, schreiben und ausführen
- Group und Others können nur lesen und ausführen

Das heißt jeder User hat genau eine Primärgruppe, kann aber in vielen Gruppen sein.

Es gibt 2 Mechanismen die die Standardberechtigungen für Dateien und Verzeichnisse definieren:

Ausgangsstandardwerte:

- Dateien: 			666 → rw-rw-rw-
- Verzeichnisse: 	777 → rwxrwxrwx

umask:

Die sog. umask kann davon noch weitere Rechte "abziehen". Zum Beispiel wenn umask = 022 => Dateien: 644 → rw-r--r-- und Verzeichnisse: 755 → rwxr-xr-x

### Typische User

Typ				Rechte
root			Uneingeschränkte administrative Rechte, UID 0
Admin-User		Normale Benutzerrechte, kann über sudo administrative Befehle ausführen
Normaler User	Normale Benutzerrechte, kein sudo

Der sogenannte root user (mit der UID 0) ist ein besonderer User mit nahezu uneingeschränkten Rechten. Er kann zum Beispiel

- Rechte ändern auch ohne Owner zu sein
- Gruppen ändern
- normale User und Gruppen verwalten

### Gruppen

Zusätzlich zu der Primärgruppe kann ein User noch in weiteren Gruppen sein. Es gibt eine spezielle Gruppe "sudo" die auf den meisten Linux Systemen vorkonfiguriert ist.
Das führt dazu, dass Mitglieder der sudo Gruppe Befehle mit administrativen Rechten ausführen können. Dazu gibt es ein Programm namens sudo.

## Netzwerk Grundlagen

- Netzwerk				Miteinander verbundene Rechner
- IP Adresse			Adresse (ID) eines Rechners in einem Netzwerk
- Port					Eine Netzwerkverbindung adressiert nicht nur IP Adresse sondern Adresse + Port
							- Port 22:		SSH Programm
							- Port 80:		HTTP Webserver Programm
							- Port: 443:	HTTPS Webserver Programm
- TCP					Netzwerkprotokoll: Stellt sicher dass Daten zuverlässig und in der richtigen Reihenfolge übertragen werden (üblich bei SSH und HTTP)
- UDP					Netzwerkprotokoll: Weniger Zuverlässigkeitsgarantie, dafür weniger Protokollaufwand

## Firewall

Eine Firewall ist eine Sicherheitskomponente, die den Netzwerkverkehr anhand festgelegter Regeln kontrolliert.
Sie kann Zugriffsregeln auf Portebene definieren und Verbindungsanfragen blocken bevor sie überhaupt zu den entsprechenden Programmen durchkommen.
