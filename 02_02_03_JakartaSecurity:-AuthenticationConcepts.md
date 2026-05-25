# Konzepte der Authentifizierung

Um die Verbindung zwischen Client und Server abzusichern, können nachfolgende Konzepte zur Authentifizierung umgesetzt werden.
Unter der Authentifizierung verseht man hier die technische Absicherung zur Sicherstellung, dass der User während der Nutzungsdauer auch 
tatsächlich der User ist, den man erwartet.

## Basic & Digest

### Basic

Die Basic Auth ist die einfachste Form der Authentifizierung. Der User sendet eine Anfrage an der Server. Dieser erkennt, dass keinerlei
Information zur Authentifizierung in dem Request existieren und Antwortet mit 401. Gleichzeitig wird in dem Client der Prozess zur Identifikation
über die Eingabe von User Name und Passwort angefordert. Die nachfolgenden Requests beinhalten den Http-Header: Authorization, der aus einer base64 encodeten Information aus dem User und Passwort besteht. Kann der Server den Http-Header erfolgreich auswerten, so bietet er seinen Service an, andernfalls sendet er erneut 401.

<img width="805" height="723" alt="Auth_Basic" src="https://github.com/user-attachments/assets/940fbed6-d7b9-432c-bdeb-588d8ea56267" />

Die Basic Auth hat den Nachteil, dass base64 einfach zu "knacken" ist und es daher durch HTTPS gesichert werden muss. Die Basic Auth ist so gut wie nie in Produktiven Umgebungen zu finden, da eine Reihe stärkere Methoden existieren.

### Digest

Die Digest Auth ist quasi wie die Basic Auth mit dem Unterschied einer anderen Verschlüsselung. Wie zuvor sendet der User eine Anfrage an der Server. Dieser erkennt, dass keinerlei Information zur Authentifizierung in dem Request existieren und Antwortet mit 401. Gleichzeitig wird in dem Client der Prozess zur Identifikation über die Eingabe von User Name und Passwort angefordert, wobei der Server zusätzliche Information, wie realm, nounce und response mit sendet. Die nachfolgenden Requests beinhalten den Http-Header: Authorization, der aus einer MD5 encodeten Information aus dem User realm, nounce und Response code, ohne dass ein passwort über den MD5 zurück verfolgbar ist. Kann der Server den Http-Header erfolgreich auswerten, so bietet er seinen Service an, andernfalls sendet er erneut 401.

<img width="805" height="797" alt="Auth_Basic_Digest" src="https://github.com/user-attachments/assets/e3004dd5-54c3-4495-958e-485c21b8a5b4" />

Die Digest Auth Methode ist eine Verbesserung der Basic Auth Methode, da sie MD5 Hashing verwendet. Dennoch gilt sie als veraltet und wird daher kaum noch produktiv eingesetzt.

### API Keys

### Session Cookie

## Session


## API Key


## JWT und Bearer


## Single Sign On (SSO)


## OAuth2 && ODIC