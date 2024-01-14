Wenn Projekt langlebig oder sehr komplex werden, dann möchte man früher oder später einzelne Bibliotheken updaten oder möglicherweise entfernen, da sie vom Hersteller vielleicht nicht mehr weiterentwickelt werden. In diesen Fällen muss man die Abhängigkeiten der JARs prüfen, da einige auch möglicherweise erst zur Laufzeit eingebunden werden. 

### Allgemeine Hinweise und Tips
Projekte, die mit Maven arbeiten, können dies einfach über maven abbilden. Wenn ein Projekt aber ohne maven arbeitet, dann bringt das JDK selbst ein Utility Tool mit, mit dem man diese Abhängigkeiten auswerten kann. Der Einsatz dieses Utility Tools wird nachfolgend beschrieben.




