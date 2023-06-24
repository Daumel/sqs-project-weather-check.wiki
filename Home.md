# Einführung und Ziele 

## Aufgabenstellung

Das Projekt [sqs-project-weather-check](https://github.com/Daumel/sqs-project-weather-check) entstand im Rahmen des Moduls "Software-Qualitätssicherung" der Technischen Hochschule Rosenheim. Die Aufgabe bestand darin, eine Anwendung in .NET, Java oder TypeScript zu entwickeln und die Qualität mit State-of-the-Art Maßnahmen sicherzustellen.

Bei der für das Projekt gewählten Anwendung handelt es sich um eine mit TypeScript entwickelte Wetter-App namens _Weather Check_. Ihre Hauptfunktionalität ist es, die aktuelle Temperatur für eine von dem Benutzer ausgewählte Stadt abzurufen. Doch _Weather Check_ bietet mehr als das. Es verfügt über eine Reihe von API-Endpunkten, die eine programmatische Interaktion mit den bereitgestellten Daten ermöglichen. Diese Endpunkte bieten folgende Funktionen:
* Abruf von Städten anhand eines Suchbegriffes
* Abruf von Wetterdaten anhand des Längen- und Breitengrads
* Abruf von Wetter-Checks
* Hinzufügen von Wetter-Checks
* Löschen von Wetter-Checks anhand des Stadtnamens

Unter einem Wetter-Check ist in diesem Kontext ein Datenbankeintrag zu verstehen. Er repräsentiert eine in der Anwendung stattgefundene Wetterabfrage und enthält u.a. den Namen der Stadt und die zum Zeitpunkt der Abfrage gemessene Temperatur.

## Qualitätsziele

Die Auswahl der Qualitätsziele orientiert sich an dem Qualitätsmodell der ISO/IEC 25010. In der folgenden Tabelle werden die Qualitätsziele aufgeführt, die bei der Absicherung von _Weather Check_ besonders im Fokus standen:

| Qualitätsziel | Erläuterung und Motivation |
| ------------- | ------------- |
| Funktionalität | Die Anwendung muss alle erwarteten Funktionen zuverlässig ausführen und sich korrekt verhalten. Ein funktional korrektes Verhalten ist das Fundament jeder Anwendung und entscheidend für die Nutzerzufriedenheit. |
| Wartbarkeit  | Die Anwendung muss so strukturiert und dokumentiert sein, dass sie leicht gewartet und erweitert werden kann. Der Code sollte klar und verständlich geschrieben sein, die Architektur sollte logisch und nachvollziehbar gestaltet sein. Dies ermöglicht nicht nur schnelle Anpassungen und Fehlerbehebungen, sondern erleichtert auch die Einbindung neuer Entwickler.|
| Sicherheit | Die Anwendung muss widerstandsfähig gegen potenzielle Angriffe sein. Sicherheitslücken könnten den Ruf der Anwendung schädigen, daher ist Sicherheit ein zentraler Aspekt der Entwicklung.|
| Performance  | Die Anwendung muss eine schnelle Reaktionszeit aufweisen. Lange Ladezeiten oder Verzögerungen können zu Benutzerfrustration führen und die allgemeine Zufriedenheit mit der Anwendung beeinträchtigen. |

# Kontextabgrenzung

Das nachfolgende Kontextdiagramm veranschaulicht, wie _Weather Check_ in seine Umgebung eingebettet ist:

![Kontextdiagramm vpd](https://github.com/Daumel/sqs-project-weather-check/assets/44206289/6c639238-410c-4aa9-b666-9fcaba24b58e)

# Lösungsstrategie

Die folgenden Unterkapitel veranschaulichen, anhand welcher Maßnahmen die oben genannten Qualitätsziele sichergestellt werden sollen:

## Funktionalität

| Maßnahme | Erläuterung |
| ------------- | ------------- |
| Unit-Tests | Unit-Tests sichern die Funktionalität der Software, indem sie einzelne Komponenten isoliert prüfen. Für die Durchführung der Unit-Tests wird das Framework Jest verwendet. Der Mock Service Worker wird für die Simulation der API-Aufrufe eingesetzt. |
| Integrationstests | Integrationstests ermöglichen es, das Zusammenspiel verschiedener Komponenten zu überprüfen. Jest wird hier ebenfalls als Framework verwendet, um eine einheitliche Testumgebung für Unit- und Integrationstests zu schaffen. |
| End-to-End-Tests | End-to-End-Tests kommen zum Einsatz, um den reibungslosen Ablauf von Workflows sicherzustellen. Für diese Tests wird das Framework Cypress in Verbindung mit Cucumber verwendet. |
| Testen mit Produktionsdaten | Die in der CI-Pipeline durchgeführten Integrations- und End-to-End-Tests verwenden Produktionsdaten, um die Testszenarien möglichst realitätsnah zu gestalten. Potenzielle Probleme, die nur in der Produktionsumgebung auftreten, können dadurch frühzeitig erkannt werden. |
| 80%-Line-Coverage | Die 80%-Line-Coverage Vorgabe stellt sicher, dass eine ausreichende Menge des Codes überprüft wird. Zur Berechnung der Coverage werden die mit Jest durchgeführten Unit- und Integrationstests herangezogen. |
| Deployment-Preview | Wenn ein Pull-Request gestellt wird, wird mithilfe der Plattform "Vercel" ein Deployment-Preview erzeugt. Dies ermöglicht es den Entwicklern, vor dem Merge zu überprüfen, ob die vorgenommenen Änderungen in der Deployment-Umgebung funktionieren. |

## Wartbarkeit

| Maßnahme | Erläuterung |
| ------------- | ------------- |
| Statische Codeanalyse: Code-Smells und Bug-Patterns | Code-Smells und Bug-Patterns führen u.a. zu einer höheren Komplexität und folglich zu einer geringeren Verständlichkeit des Quellcodes. Es werden deshalb die Tools SonarQube und ESLint eingesetzt, um Code-Smells und Bug-Patterns frühzeitig zu identifizieren und zu beheben. |
| Statische Codeanalyse: Formatierung | Eine ungeeignete Formatierung erschwert die Lesbarkeit des Quellcodes. Aus diesem Grund wird das Tool Prettier verwendet, um eine konsistente und gut lesbare Formatierung zu gewährleisten. |
| Architekturtests | Architekturvorgaben sollen die langfristige Wartbarkeit der Software sicherstellen. Das Tool Dependency Cruiser wird dazu verwendet, um die aktuelle Softwarestruktur mit den Architekturvorgaben abzugleichen und bei Abweichungen Alarm zu schlagen.|
| Git Hooks | Mithilfe von Husky und lint-staged werden beim Installieren der Abhängigkeiten Git Hooks eingerichtet. Durch die Git Hooks werden vor jedem Commit automatisch Auto-Fix-Operationen von Prettier und ESLint ausgeführt, um Formatierungsfehler sowie Code-Smells und Bug-Patterns frühzeitig zu beheben. |
| Logging | Logging ermöglicht es Entwicklern, Fehler nachzuverfolgen und zu analysieren. Durch die Verwendung von pino als Logger werden wichtige Informationen protokolliert, um die Fehlerdiagnose und -behebung zu erleichtern. |

## Sicherheit

| Maßnahme | Erläuterung |
| ------------- | ------------- |
| Statische Codeanalyse: Abhängigkeiten | In Projekten werden oftmals Module von Drittanbietern genutzt, die Schwachstellen aufweisen können. Um die Sicherheit von diesen Modulen sicherzustellen, wird das Tool Snyk eingesetzt. Es führt zum einen bei einem Pull-Request eine Überprüfung der hinzugefügten Abhängigkeiten durch. Zum anderen überprüft es täglich die Abhängigkeiten der gesamten Codebasis und stellt bei Bedarf einen Pull-Request. |
| Penetrationstests | Penetrationstests decken Sicherheitslücken in der Software auf, die von potenziellen Angreifern ausgenutzt werden könnten. Das Tool ZED Attack Proxy wird im Projekt verwendet, um Sicherheitslücken in der Produktionsumgebung zu identifizieren und als GitHub-Issue zu hinterlegen. |

## Performance

| Maßnahme | Erläuterung |
| ------------- | ------------- |
| Stresstests | Stresstests ermöglichen die Überprüfung der Reaktionszeit der Anwendung unter erhöhter Last. Aufgrund der Nutzung einer eingeschränkten Version der OpenWeather API wird bewusst auf einen Stresstest gegen diese API verzichtet. Stattdessen wird ein Stresstest gegen die Planetscale-Datenbank durchgeführt. Hierbei kommt das Tool k6 zum Einsatz, um die Lastszenarien zu simulieren und die Performance der Anwendung zu analysieren. |

# Bausteinsicht

## Komponentendiagramm

Das nachfolgende Diagramm zeigt die Unterteilung der Anwendung in ihre einzelnen Komponenten auf:

![Komponentendiagramm vpd](https://github.com/Daumel/sqs-project-weather-check/assets/44206289/e97d4000-5574-47bf-abbf-6482e990345c)

## API-Endpunkte des Backends

In der nachfolgenden Tabelle wird beschrieben, wie die API-Endpunkte des Backends angesprochen werden können. Konkrete Beispiele für API-Aufrufe sind in dem Repository unter [__tests__/sample_calls](https://github.com/Daumel/sqs-project-weather-check/tree/main/__tests__) zu finden.

| Zweck | Request-Methode | URL | Query-Parameter | Body |
| ------------- | ------------- | ------------- | ------------- | ------------- |
| Wetterdaten anhand des Längen- und Breitengrads abrufen | GET | /api/api-forecast | name: Stadtname <br /> lat: Breitengrad <br /> lon: Längengrad | - |
| Städte anhand eines Suchbegriffes abrufen | GET | /api/api-search-options | term: Suchbegriff | - |
| In der Datenbank gespeicherte Wetter-Checks abrufen | GET | /api/weather-checks | - | - |
| Wetter-Checks anhand des Stadtnamens in der Datenbank löschen | DELETE | /api/weather-checks | name: Stadtname | - |
| Wetter-Check in der Datenbank speichern | POST | /api/weather-check | - | name: Stadtname <br /> temp: Temperatur |

# Querschnittliche Konzepte

<div class="formalpara-title">

**Inhalt**

</div>

Dieser Abschnitt beschreibt übergreifende, prinzipielle Regelungen und
Lösungsansätze, die an mehreren Stellen (=*querschnittlich*) relevant
sind.

Solche Konzepte betreffen oft mehrere Bausteine. Dazu können vielerlei
Themen gehören, beispielsweise:

-   Modelle, insbesondere fachliche Modelle

-   Architektur- oder Entwurfsmuster

-   Regeln für den konkreten Einsatz von Technologien

-   prinzipielle — meist technische — Festlegungen übergreifender Art

-   Implementierungsregeln

<div class="formalpara-title">

**Motivation**

</div>

Konzepte bilden die Grundlage für *konzeptionelle Integrität*
(Konsistenz, Homogenität) der Architektur und damit eine wesentliche
Grundlage für die innere Qualität Ihrer Systeme.

Manche dieser Themen lassen sich nur schwer als Baustein in der
Architektur unterbringen (z.B. das Thema „Sicherheit“).

<div class="formalpara-title">

**Form**

</div>

Kann vielfältig sein:

-   Konzeptpapiere mit beliebiger Gliederung,

-   übergreifende Modelle/Szenarien mit Notationen, die Sie auch in den
    Architektursichten nutzen,

-   beispielhafte Implementierung speziell für technische Konzepte,

-   Verweise auf „übliche“ Nutzung von Standard-Frameworks
    (beispielsweise die Nutzung von Hibernate als Object/Relational
    Mapper).

<div class="formalpara-title">

**Struktur**

</div>

Eine mögliche (nicht aber notwendige!) Untergliederung dieses
Abschnittes könnte wie folgt aussehen (wobei die Zuordnung von Themen zu
den Gruppen nicht immer eindeutig ist):

-   Fachliche Konzepte

-   User Experience (UX)

-   Sicherheitskonzepte (Safety und Security)

-   Architektur- und Entwurfsmuster

-   Unter-der-Haube

-   Entwicklungskonzepte

-   Betriebskonzepte

![Possible topics for crosscutting
concepts](images/08-Crosscutting-Concepts-Structure-DE.png)

Siehe [Querschnittliche Konzepte](https://docs.arc42.org/section-8/) in
der online-Dokumentation (auf Englisch).

## *\<Konzept 1>*

*\<Erklärung>*

## *\<Konzept 2>*

*\<Erklärung>*

…

## *\<Konzept n>*

*\<Erklärung>*

# Architekturentscheidungen

<div class="formalpara-title">

**Inhalt**

</div>

Wichtige, teure, große oder riskante Architektur- oder
Entwurfsentscheidungen inklusive der jeweiligen Begründungen. Mit
"Entscheidungen" meinen wir hier die Auswahl einer von mehreren
Alternativen unter vorgegebenen Kriterien.

Wägen Sie ab, inwiefern Sie Entscheidungen hier zentral beschreiben,
oder wo eine lokale Beschreibung (z.B. in der Whitebox-Sicht von
Bausteinen) sinnvoller ist. Vermeiden Sie Redundanz. Verweisen Sie evtl.
auf Abschnitt 4, wo schon grundlegende strategische Entscheidungen
beschrieben wurden.

<div class="formalpara-title">

**Motivation**

</div>

Stakeholder des Systems sollten wichtige Entscheidungen verstehen und
nachvollziehen können.

<div class="formalpara-title">

**Form**

</div>

Verschiedene Möglichkeiten:

-   ADR ([Documenting Architecture
    Decisions](https://cognitect.com/blog/2011/11/15/documenting-architecture-decisions))
    für jede wichtige Entscheidung

-   Liste oder Tabelle, nach Wichtigkeit und Tragweite der
    Entscheidungen geordnet

-   ausführlicher in Form einzelner Unterkapitel je Entscheidung

Siehe [Architekturentscheidungen](https://docs.arc42.org/section-9/) in
der arc42 Dokumentation (auf Englisch!). Dort finden Sie Links und
Beispiele zum Thema ADR.

# Qualitätsanforderungen

<div class="formalpara-title">

**Inhalt**

</div>

Dieser Abschnitt enthält möglichst alle Qualitätsanforderungen als
Qualitätsbaum mit Szenarien. Die wichtigsten davon haben Sie bereits in
Abschnitt 1.2 (Qualitätsziele) hervorgehoben.

Nehmen Sie hier auch Qualitätsanforderungen geringerer Priorität auf,
deren Nichteinhaltung oder -erreichung geringe Risiken birgt.

<div class="formalpara-title">

**Motivation**

</div>

Weil Qualitätsanforderungen die Architekturentscheidungen oft maßgeblich
beeinflussen, sollten Sie die für Ihre Stakeholder relevanten
Qualitätsanforderungen kennen, möglichst konkret und operationalisiert.

<div class="formalpara-title">

**Weiterführende Informationen**

</div>

Siehe [Qualitätsanforderungen](https://docs.arc42.org/section-10/) in
der online-Dokumentation (auf Englisch!).

## Qualitätsbaum

<div class="formalpara-title">

**Inhalt**

</div>

Der Qualitätsbaum (à la ATAM) mit Qualitätsszenarien an den Blättern.

<div class="formalpara-title">

**Motivation**

</div>

Die mit Prioritäten versehene Baumstruktur gibt Überblick über
die — oftmals zahlreichen — Qualitätsanforderungen.

-   Baumartige Verfeinerung des Begriffes „Qualität“, mit „Qualität“
    oder „Nützlichkeit“ als Wurzel.

-   Mindmap mit Qualitätsoberbegriffen als Hauptzweige

In jedem Fall sollten Sie hier Verweise auf die Qualitätsszenarien des
folgenden Abschnittes aufnehmen.

## Qualitätsszenarien

<div class="formalpara-title">

**Inhalt**

</div>

Konkretisierung der (in der Praxis oftmals vagen oder impliziten)
Qualitätsanforderungen durch (Qualitäts-)Szenarien.

Diese Szenarien beschreiben, was beim Eintreffen eines Stimulus auf ein
System in bestimmten Situationen geschieht.

Wesentlich sind zwei Arten von Szenarien:

-   Nutzungsszenarien (auch bekannt als Anwendungs- oder
    Anwendungsfallszenarien) beschreiben, wie das System zur Laufzeit
    auf einen bestimmten Auslöser reagieren soll. Hierunter fallen auch
    Szenarien zur Beschreibung von Effizienz oder Performance. Beispiel:
    Das System beantwortet eine Benutzeranfrage innerhalb einer Sekunde.

-   Änderungsszenarien beschreiben eine Modifikation des Systems oder
    seiner unmittelbaren Umgebung. Beispiel: Eine zusätzliche
    Funktionalität wird implementiert oder die Anforderung an ein
    Qualitätsmerkmal ändert sich.

<div class="formalpara-title">

**Motivation**

</div>

Szenarien operationalisieren Qualitätsanforderungen und machen deren
Erfüllung mess- oder entscheidbar.

Insbesondere wenn Sie die Qualität Ihrer Architektur mit Methoden wie
ATAM überprüfen wollen, bedürfen die in Abschnitt 1.2 genannten
Qualitätsziele einer weiteren Präzisierung bis auf die Ebene von
diskutierbaren und nachprüfbaren Szenarien.

<div class="formalpara-title">

**Form**

</div>

Entweder tabellarisch oder als Freitext.

# Risiken und technische Schulden

<div class="formalpara-title">

**Inhalt**

</div>

Eine nach Prioritäten geordnete Liste der erkannten Architekturrisiken
und/oder technischen Schulden.

> Risikomanagement ist Projektmanagement für Erwachsene.
>
> —  Tim Lister Atlantic Systems Guild

Unter diesem Motto sollten Sie Architekturrisiken und/oder technische
Schulden gezielt ermitteln, bewerten und Ihren Management-Stakeholdern
(z.B. Projektleitung, Product-Owner) transparent machen.

<div class="formalpara-title">

**Form**

</div>

Liste oder Tabelle von Risiken und/oder technischen Schulden, eventuell
mit vorgeschlagenen Maßnahmen zur Risikovermeidung, Risikominimierung
oder dem Abbau der technischen Schulden.

Siehe [Risiken und technische
Schulden](https://docs.arc42.org/section-11/) in der
online-Dokumentation (auf Englisch!).

# Glossar

<div class="formalpara-title">

**Inhalt**

</div>

Die wesentlichen fachlichen und technischen Begriffe, die Stakeholder im
Zusammenhang mit dem System verwenden.

Nutzen Sie das Glossar ebenfalls als Übersetzungsreferenz, falls Sie in
mehrsprachigen Teams arbeiten.

<div class="formalpara-title">

**Motivation**

</div>

Sie sollten relevante Begriffe klar definieren, so dass alle Beteiligten

-   diese Begriffe identisch verstehen, und

-   vermeiden, mehrere Begriffe für die gleiche Sache zu haben.

Zweispaltige Tabelle mit \<Begriff> und \<Definition>.

Eventuell weitere Spalten mit Übersetzungen, falls notwendig.

Siehe [Glossar](https://docs.arc42.org/section-12/) in der
online-Dokumentation (auf Englisch!).

| Begriff        | Definition        |
|----------------|-------------------|
| *\<Begriff-1>* | *\<Definition-1>* |
| *\<Begriff-2*  | *\<Definition-2>* |
