# Einleitung modulare Softwareentwicklung

Modulare Softwareentwicklung besitzt Relevanz, da durch die gute Strukturierung eines Softwaresystems, im wesentlichen die Übersicht, Zuverlässigkeit und die Wartbarkeit des Systems erhöht wird. Dies gilt insbesondere für Anwendungen, die sehr langzeitlich betrieben oder für Systeme ab einer bestimmten Größe oder Systeme, die durch mehrere Softwareentwickler, zeitgleich oder nachgelagert, weiterentwickelt werden. Im Prinzip bedeutet Modularisierung die Umsetzung bestimmter Designpattern, die auch ohne den Ansatz der Modularisierung bereits die Softwarequalität erhöhen. 

## Prinzip: Modularisierung

„Modularität (auch Baustein- oder Baukastenprinzip) ist die Aufteilung eines Ganzen in Teile. Diese Teile werden häufig als Module, Komponenten, Bauelemente, Baugruppen oder Bausteine bezeichnet. Bei geeigneter Form und Funktion können diese zusammengefügt werden oder über entsprechende Schnittstellen miteinander interagieren.“

Der Einsatz von Modulen entspricht dem Prinzip der Kapselung; denn:
* Die Schnittstelle eines Moduls enthält/benennt nur die Daten(-bereiche), die das Modul als Eingabe und Ergebnis der Verarbeitung braucht/liefert.
* Die Implementierung enthält den tatsächlichen Programmcode.

## Prinzip: Ziele der Modularisierung

Nachfolgende Zielsetzungen fördern die Modularisierung und beschreiben die Benefits, die dadurch entstehen:
* **Strukturübersicht** viele kleine Programme anstatt einem monolithischen System
* **Abhängigkeiten** sind eindeutig und verlässlich definiert
* **Objektorientierung** durch Kapselung und Geheimnisprinzip
* **Abstraktion** Trennung von Interface und Implementierung
* **Reduzierung** auf das Notwendige
* **Wiederverwertung** von getesteten Programmcode (Modul/Bundle)
* **Vereinfachte Testbarkeit** durch Kapselung und Abstraktion

## Prinzip: Reifegrad einer Modularisierung

OSGi-Community bietet eine Klassifizierung nach Reifegrad einer Modularisierung an:
* Level 1: **AD hoc** Monolithisches System aus Klassen und externen Bibliotheken
* Level 2: **Module** Versionisierte und eindeutige Module, Abhängigkeiten nur unter Modulen
* Level 3: **Modularität** Entkopplung, Änderungen haben keinen Impact auf andere Module
* Level 4: **Lose Kopplung** Abstraktion, Servicekonzept und die Implementierung ist streng von Interface getrennt
* Level 5: **Devolution** Repositorien verwalten die Module und bieten Sichtbarkeit und Verfügbarkeit
* Level 6: **Dynamik** Module können zur Laufzeit hinzugefügt, entfernt oder ersetzt werden.

## Prinzip: Selbstähnlichkeit einer Architektur

Wie die Wiederholungen der Details bei einem Mandelbrot, lässt sich dieses Vorkommen analog in der Softwareentwicklung als selbstähnlich beschreiben. 
Ausgehend von einer abstrakten Sicht auf das System, wiederholen sich Strukturen, Konzepte und Prinzipien weiterführend, je konkreter die Sicht wird.

<img width="450" height="330" alt="Selbstähnlichkeit einer Architektur" src="https://github.com/user-attachments/assets/3a2e53f8-65fa-4089-9e26-a905a6003d34" />

(Quelle: Seite 14, Software Modular bauen, Ulf Fildebrand ISBN: 978-3-86490-019-8)

Häufige sich wiederholende Konzepte und Prinzipen sind:
* Entkopplung
* Einfachheit
* Erweiterbarkeit

Jedes Konzept oder Prinzip fordert in der Modularisierung unterschiedliche technische Design Muster in den verschiedenen Architektur Schichten:

<img width="732" height="719" alt="image" src="https://github.com/user-attachments/assets/1ca96d25-c9f3-44d3-9146-372373c77a4e" />

(Quelle: Seite 293, Software Modular bauen, Ulf Fildebrand ISBN: 978-3-86490-019-8)

Beispiel Entkopplung:
* Das Design-Pattern **Dependency Injection** zieht sich  komplett durch alle Architekturschichten. 
* Das Design-Pattern **Services** findet sich nur in dem Schichten Systemarchitektur und Komponentenarchitektur wieder.




