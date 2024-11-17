[Apache TomEE](https://de.wikipedia.org/wiki/Apache_TomEE) ist ein Apache Tomcat Servlet Container, der um Jakarta EE Komponenten erweitert ist. 

### Allgemeine Hinweise und Tips
Prinzipiell könnte man den "normalen" Apache Tomcat Servlet Container nutzen und Jakarta EE Bibliotheken als zusätzliche Bibliotheken hinzufügen. Allerdings erfordert dies eine Reihe von internen Einstellungen und Änderungen innerhalb des Tomcats, weshalb die direkte Nutzung von TomEE einfacher und zu empfehlen ist. In diesem How-To wird die Distribution "Plume" verwendet. In der [Vergleichsübersicht](https://tomee.apache.org/comparison.html) der Distributionen kann man mitgelieferten Inhalte einsehen. "Plume" liefert die Faces Implementierung von Mojarra und die JPA Implementierung Eclipse Link mit.

### Installation Schritt für Schritt
1. Herunterladen der Installationsdatei aus dem Internet: [Download TomEE (Plume)](https://www.apache.org/dyn/closer.cgi/tomee/tomee-10.0.0-M3/apache-tomee-10.0.0-M3-plume.zip), Downloadlink: `apache-maven-3.9.9-bin.zip](https://dlcdn.apache.org/tomee/tomee-10.0.0-M3/apache-tomee-10.0.0-M3-plume.zip)` klicken