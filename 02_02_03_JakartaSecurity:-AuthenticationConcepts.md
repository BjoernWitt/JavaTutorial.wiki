# Konzepte der Authentifizierung

Um die Verbindung zwischen Client und Server abzusichern können nachfolgende Konzepte zur Authentifizierung umgesetzt werden.
Unter der Authentifizierung verseht man hier die technische Absicherung zur Sicherstellung, dass der User während der Nutzungsdauer auch 
tatsächlich der User ist, den man erwartet.

## Basic & Digest

Die Basic Auth ist die einfachste Form der Authentifizierung. Der User sendet eine Anfrage an der Server. Dieser erkennt, dass keinerlei
Information zur Authentifizierung in dem Request existieren und Antwortet mit 401. Gleichzeitig wird in dem Client der Prozess zur Identifikation
über die Eingabe von User Name und Passwort angefordert. Die nachfolgenden Requests beinhalten den Http-Header: Authorization, der aus einer base64 encodeten Information aus dem User und Passwort ist. Kann der Server den Http-Header erfolgreich auswerten, so bietet er seinen Service an, andernfalls sendet er erneut 401.

<img width="805" height="723" alt="Auth_Basic" src="https://github.com/user-attachments/assets/940fbed6-d7b9-432c-bdeb-588d8ea56267" />

Die Basic Auth hat den Nachteil, dass base64 einfach zu "knacken" ist und es daher durch HTTPS gesichert werden muss. Die Basic Auth ist so gut wie nie in Produktiven Umgebungen zu finden, da eine Reihe stärkere Methoden existieren.



### API Keys

### Session Cookie

## Session


## API Key


## JWT und Bearer


## Single Sign On (SSO)


## OAuth2 && ODIC