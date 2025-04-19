# JakartaFaces: Einleitung

Jakarta Faces ist ein Model-View-Controller Framework. Der Zweck von Jakarta Faces ist, auf einfache Art und Weise, wieder verwertbare Komponenten für Benutzerschnittstellen (User Interfaces) in Webseiten oder Webanwendungen bereit zu stellen. Zielführend sind hierfür nachfolgende Framework Features:
* User Interface Komponenten
* State Management
* Event Handling
* Eingabevalidierungen
* Web-Seiten Navigation und 
* Unterstützung für I18N und Zugriffssteuerung.

Die Historie der Jakarta Faces geht bis 2001 zurück. Seit dem wurde es kontinuierlich weiter entwickelt und ist seit vielen Jahren hoch stabil und weit verbreitet.

## Komponenten basierte Eigenschaft - Komponenten Baumstruktur

Im Prinzip parst Jakarta Faces, die für eine Webanwendung entworfenen, Definitionen und erstellt daraus in Java eine Komponenten basierte Baumstruktur. Üblicherweise werden diese Definitionen durch sogenannte Facelets mit Jakarta Tags in Dateien mit XHTML+XML Notation erstellt. Die Komponenten Baustruktur kann aber auch direkt durch Java angesprochen (und ggf. erstellt) werden, was aber aus Entwicklersicht schnell unübersichtlich werden kann. 

https://jakarta.ee/specifications/faces/