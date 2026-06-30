# Konzepte der Authentifizierung

Um die Verbindung zwischen Client und Server in Bezug auf Sicherstellung des zu erwarteten Nutzers abzusichern, können nachfolgende Konzepte zur Authentifizierung umgesetzt werden. Die Sicherstellung erfolgt hierbei durch technische Vorgänge, die während der gesamten Nutzungsdauer zumeist die Nutzung von HTTP-Header-Information verwendet.

## Basic & Digest

### Basic

Die Basic Auth ist die einfachste Form der Authentifizierung. Der User sendet eine Anfrage an der Server. Dieser erkennt, dass keinerlei
Information zur Authentifizierung in dem Request existieren und Antwortet mit 401. Gleichzeitig wird in dem Client der Prozess zur Identifikation
über die Eingabe von User Name und Passwort angefordert. Die nachfolgenden Requests beinhalten die Http-Header-Information: Authorization, der aus einer base64 encodeten Information aus dem User und Passwort besteht. Kann der Server den Http-Header erfolgreich auswerten, so bietet er seinen Service an, andernfalls sendet er erneut 401.

<img width="805" height="723" alt="Auth_Basic" src="https://github.com/user-attachments/assets/940fbed6-d7b9-432c-bdeb-588d8ea56267" />

Die Basic Auth hat den Nachteil, dass base64 einfach zu "knacken" ist und es daher mindestens durch HTTPS gesichert werden muss. Die Basic Auth ist so gut wie nie in Produktiven Umgebungen zu finden, da eine Reihe von wesentlich stärkere Methoden existieren. Basic Auth gilt als technisch veraltet.

### Digest

Die Digest Auth ist quasi wie die Basic Auth mit dem Unterschied einer anderen Verschlüsselung und basiert auf anderen Quellerten. Wie zuvor sendet der User eine Anfrage an der Server. Dieser erkennt, dass keinerlei Information zur Authentifizierung in dem Request existieren und Antwortet mit 401. Gleichzeitig wird in dem Client der Prozess zur Identifikation über die Eingabe von User Name und Passwort angefordert, wobei der Server zusätzliche Information, wie _realm_, _nounce_ und _response_ mit an den Client sendet. Die nachfolgenden Requests beinhalten den Http-Header: Authorization, der aus einer MD5 encodierten Information aus dem User _realm_, _nounce_ und _response_ code, ohne dass ein passwort über den MD5 zurück verfolgbar ist. Kann der Server den Http-Header erfolgreich auswerten, so bietet er seinen Service an, andernfalls sendet er erneut 401.

<img width="805" height="797" alt="Auth_Basic_Digest" src="https://github.com/user-attachments/assets/e3004dd5-54c3-4495-958e-485c21b8a5b4" />

Die Digest Auth Methode ist eine Verbesserung der Basic Auth Methode, da sie MD5 Hashing verwendet. Dennoch gilt sie ebenfalls als veraltet und wird daher kaum noch produktiv eingesetzt.

## API Key

Beim API Key wird für jeden Client ein eindeutiger und einzigartiger Schlüssel generiert und verteilt. Dieser Schlüssel wird bei jedem Request als Authorization Header mit an den Server mit gesendet. Der Server liest den Schlüssel aus und validiert diesen (häufig über Hashing verschattet) mit dem, der in der Datenbank gespeichert ist. Kann der Schlüssel erfolgreich validiert werden, so liefert die Datenbank die User Information und die Permission an den Server.

<img width="1059" height="733" alt="Auth_API_Key" src="https://github.com/user-attachments/assets/d44d618d-9e60-4d86-b6ac-30cc6ca40abf" />

Fehlt der Schlüssel oder ist er in der Datenbank unbekannt sendet der Server entsprechend die Fehlermeldungen: 400 oder 401.

Der große Nachteil dieses Verfahrens ist, dass die Sicherheit komplett an dem vergebenen Schlüssel hängt. Wird dieser öffentlich, so kann jeder beliebige Nutzer sich über diesen Schlüssel anmelden. Das Verfahren kennt keinerlei periodischen update des Schlüssels, außer man implementiert diesen proprietär oder erweitert den Schlüssel um individuelle Komponenten. Einfachste Zusatzmaßnahme zur Sicherheit wäre hier die Validierung des Schlüssels in Verbindung mit der IP-Adresse des Senders.

Typische Anwendungsfälle sind öffentliche Dienste (Wetter, Maps, etc.), ein Einsatz in geschlossenen Netzwerken (internal Microservices) ohne Sicherheitsüberprüfung, einmalige Lizenzfreigaben für Softwarenutzung (Steam) oder einfach generell öffentliche Transaktionen. 

Das Prinzip der API-Token ist dem JWT-Token sehr ähnlich, jedoch nutzt der JWT-Token Serverspezifische Information, die den Schlüssel periodisch veränderbar machen, um so mehr Sicherheit zu schaffen, dazu aber später mehr.

## Session

Die Session Authentication ist die traditionelle Vorgehensweise für zustandsabhängige Web-Anwendungen. Nachdem die Credentials des Benutzers erfolgreich  ausgewertet wurden, erstellt der Web-Server eine SessionId (Session-Token), die als Cookie im Client gespeichert wird. Bei jedem Request wird der Cookie mit gesendet und vom Server ausgewertet, um die Web-Anwendung kontinuierlich in den Kontext (Zustand) des Benutzers zu bringen. Es können dann Sitzungsdaten oder auch Sitzungsübergreifende Information in Abhängigkeit zur Session gespeichert werden. Dies ist der Fall, wenn zusätzlich ein zentraler Session-Store eingesetzt wird, der auch für die Skalierbarkeit relevant ist, wenn bei zu hoher Last auf verschiedene Server ausgewichen wird. 

<img width="1012" height="742" alt="Auth_Session" src="https://github.com/user-attachments/assets/d79e33aa-39e8-4f97-bc72-bdab23f00994" />


Um die Sicherheit des Session-Tokens (SessionId) zu steigern, kann man kryptografisch sichere und unvorhersehbare Zufallsgeneratoren nutzen. Die Übertragung muss ausschließlich über HTTPS erfolgen. Setzen Sie für das Session-Cookie die Attribute HttpOnly (verhindert den Zugriff durch JavaScript) und Secure (wird nur bei HTTPS gesendet). Als Token-Bindung kann die SessionId zusätzlichen mit Merkmalen des Nutzers (z. B. der IP-Adresse oder dem User-Agent) generiert werden. Außerdem ist eine regelmäßige Rotation hilfreich (Login-Wechsel, Timeout, fixe Zeitperiode).

## JSON-Web-Token und Bearer Token

JSON-Web-Token (JWT) und Bearer Token (Überbringer Token) sind der heutige Standardansatz (RFC 7519) zur Authentifizierung in modernem API Design. Sie arbeiten schnell, kompakt und sind zustandslos. Durch die digitale Signierung eignet sich das JWT auch zur Authentifizierung, wenn durch dritte Parteien (Identity Provider - IdP) die Integrität des Token sicher gestellt wird. JWT basieren auf clientseitigen Session Information, durch die auf der Serverseite keine zwingende Speicherung der User-Daten mehr erforderlich ist. 

JWT ist inzwischen weit verbreitet, um Single-Sign-On zu realisieren, insbesondere in öffentlichen APIs. Ein weiterer häufiger Anwendungsfall ist der sichere Informationsaustausch zwischen zwei verteilten Teilnehmern. Durch die digitale Signierung (sowohl HEADER, wie auch PAYLOAD) kann auch geprüft werden, ob der Inhalt manipuliert wurde.

## OAuth2 && ODIC


## Single Sign On (SSO)
