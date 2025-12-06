# Einleitung modulare Softwareentwicklung

Modulare Softwareentwicklung besitzt Relevanz, da durch die gute Strukturierung eines Softwaresystems, im wesentlichen die Übersicht, Zuverlässigkeit und die Wartbarkeit des Systems erhöht wird. Dies gilt insbesondere für Anwendungen, die sehr langzeitlich betrieben oder für Systeme ab einer bestimmten Größe oder Systeme die durch mehrere Softwareentwickler, zeitgleich oder nachgelagert, weiterentwickelt werden. Im Prinzip bedeutet Modularisierung die Umsetzung bestimmter Designpattern, die auch ohne den Ansatz der Modularisierung bereits die Softwarequalität erhöhen. 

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