# Jakarta Security Einleitung

Security ist heutzutage ein essenzielles Thema in der Anwendungsentwicklung. Dies ist so, weil insbesondere Web-Anwendungen im offenen Internet zugänglich sind oder Firmen ihre Daten und Zugänge vor schadhaften Fremdzugriffen schützen müssen. Über die Jahre haben sich hierbei Prinzipien und Standards etabliert, die in diesem Tutorial eingangs betrachtet werden, um das ganzheitliche Verständnis zum Thema zu fördern. 

## Java Authentication and Authorization Service (JAAS)

Einen Grundstein für die frühe Idee von Java Security legte die Programmierschnittstelle [PAM](https://de.wikipedia.org/wiki/Pluggable_Authentication_Modules) (Pluggable Authentication Modules). In PAM werden die Authentisierungsmodule konfiguriert ohne, dass Softwareteile neu kompiliert werden müssen. Nachdem es in dem ersten Release der Servlet API in 1998 weder wesentliche Security (außer: `HttpServletRequest.getRemoteUser()`) gab, wurde [JAAS](https://de.wikipedia.org/wiki/Java_Authentication_and_Authorization_Service) mit der Java SE (Standard Edition) 1.3.1 als Erweiterung und in Java 1.4 als Teil der Java Platform integriert. Prinzipiell war JAAS eine Java Implentierung von PAM. 


![JAAS1](https://github.com/user-attachments/assets/64e6d463-d45b-4d56-b714-73e88c75e484)


Die JAAS API wurde mit Blick auf den Funktionsumfang von PAM, durch nachfolgende zusätzliche Features erweitert:
* Konzept von User
* Definition von Permissions in Policy-Dateien
  * code location (Wo kommt der Code her - Download)
  * code signers (Wer stellt Code bereit)
* Einführung des Typs `Subject` auf Basis des X.509 Public Keys
* Principal Matching für frühes Rollenkonzept