# Einführung und Ziele 

## Aufgabenstellung

Das Projekt [sqs-project-weather-check](https://github.com/Daumel/sqs-project-weather-check) entstand im Rahmen des Moduls "Software-Qualitätssicherung" der Technischen Hochschule Rosenheim. Die Aufgabe bestand darin, eine Anwendung in .NET, Java oder TypeScript zu entwickeln und die Qualität mit State-of-the-Art Maßnahmen sicherzustellen.

Bei der für das Projekt gewählten Anwendung handelt es sich um eine mit TypeScript entwickelte Wetter-App namens _Weather Check_. Ihre Hauptfunktionalität ist es, die aktuelle Temperatur für einen von dem Benutzer ausgewählten Ort abzurufen. Doch _Weather Check_ bietet mehr als das. Es verfügt über eine Reihe von API-Endpunkten, die eine programmatische Interaktion mit den bereitgestellten Daten ermöglichen. Diese Endpunkte bieten folgende Funktionen:
* Abruf von Orten anhand eines Suchbegriffes
* Abruf von Wetterdaten anhand des Längen- und Breitengrads
* Abruf von Wetter-Checks
* Hinzufügen von Wetter-Checks
* Löschen von Wetter-Checks anhand des Ortnamens

Unter einem Wetter-Check ist in diesem Kontext ein Datenbankeintrag zu verstehen. Er repräsentiert eine in der Anwendung stattgefundene Wetterabfrage und enthält u.a. den Namen des Orts und die zum Zeitpunkt der Abfrage gemessene Temperatur.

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

![Kontextdiagramm](https://github.com/Daumel/sqs-project-weather-check/assets/44206289/b7d5db85-3f62-4f65-b433-1814301b015b)

# Lösungsstrategie

## React und Next.js
Es wurde entschieden, das JavaScript-Framework React in Kombination mit dem darauf aufbauenden Framework Next.js zu verwenden. Die Wahl von React wurde aufgrund bereits gesammelter Erfahrungen mit diesem Framework getroffen. Next.js wurde als ergänzendes Framework ausgewählt, da es zusätzliche Features bietet, welche die Entwicklung von Webanwendungen vereinfachen. Ein Beispiel für solche Features sind Serverless-Funktionen, mit denen API-Endpunkte leicht umgesetzt werden können. Next.js bietet darüber hinaus eine nahtlose Integration mit dem Hosting-Service Vercel, was das Deployment erleichtert.

## Continuous Deployment
Im Rahmen der Deployment-Strategie wurde die Entscheidung getroffen, dass bei jedem Push auf den Main-Branch direkt ein Deployment erfolgt. Diese Wahl stützt sich auf zwei Faktoren. Erstens bietet der Workflow, der durch einen Pull-Request ausgelöst wird, eine gründliche Überprüfung der Codequalität. Zusammen mit einem Code-Review durch einen anderen Entwickler ist es sehr wahrscheinlich, dass keine ernsthaften Probleme übersehen werden. Zweitens bietet Vercel eine einfache Möglichkeit für einen sofortigen Rollback. Im Falle unvorhergesehener Fehler oder Probleme nach dem Deployment, kann mit nur einem Klick auf die vorherige Version zurückgegriffen werden.

## Serverless-Datenbank
Für die Datenbanklösung wurde eine Serverless-Variante gewählt. Eine Serverless-Datenbank bietet den Vorteil, dass keine eigene Einrichtung eines Datenbankservers erforderlich ist und der Entwicklungsprozess dadurch an Effizienz gewinnt. Als Anbieter wurde "Planetscale" ausgewählt, da dieser eine kostenlose Nutzung ermöglicht.

## Qualitätsmaßnahmen

Dieser Abschnitt veranschaulicht, anhand welcher Maßnahmen die oben genannten Qualitätsziele sichergestellt werden sollen.

### Funktionalität

| Maßnahme | Erläuterung |
| ------------- | ------------- |
| Unit-Tests | Unit-Tests sichern die Funktionalität der Software, indem sie einzelne Komponenten isoliert prüfen. Für die Durchführung der Unit-Tests wird das Framework Jest verwendet. Der Mock Service Worker wird für die Simulation der API-Aufrufe eingesetzt. |
| Integrationstests | Integrationstests ermöglichen es, das Zusammenspiel verschiedener Komponenten zu überprüfen. Jest wird hier ebenfalls als Framework verwendet, um eine einheitliche Testumgebung für Unit- und Integrationstests zu schaffen. |
| End-to-End-Tests | End-to-End-Tests kommen zum Einsatz, um den reibungslosen Ablauf von Workflows sicherzustellen. Für diese Tests wird das Framework Cypress in Verbindung mit Cucumber verwendet. |
| Testen mit Produktionsdaten | Die in der CI-Pipeline durchgeführten Integrations- und End-to-End-Tests verwenden Produktionsdaten, um die Testszenarien möglichst realitätsnah zu gestalten. Potenzielle Probleme, die nur in der Produktionsumgebung auftreten, können dadurch frühzeitig erkannt werden. |
| Coverage-Vorgabe | Eine Coverage-Vorgabe stellt sicher, dass eine ausreichende Menge des Codes überprüft wird. Zur Berechnung der Coverage werden die mit Jest durchgeführten Unit- und Integrationstests herangezogen. |
| Deployment-Preview | Wenn ein Pull-Request gestellt wird, dann erzeugt Vercel ein Deployment-Preview und verlinkt dieses als Kommentar im Pull-Request. Mit einem Deployment-Preview kann überprüft werden, ob die vorgenommenen Änderungen auch in der Deployment-Umgebung funktionieren. |

### Wartbarkeit

| Maßnahme | Erläuterung |
| ------------- | ------------- |
| Statische Codeanalyse: Code-Smells und Bug-Patterns | Code-Smells und Bug-Patterns führen u.a. zu einer höheren Komplexität und folglich zu einer geringeren Verständlichkeit des Quellcodes. Es werden deshalb die Tools SonarQube und ESLint eingesetzt, um Code-Smells und Bug-Patterns frühzeitig zu identifizieren und zu beheben. Von ESLint erkannte Probleme werden dabei in SonarQube angezeigt und im Quality Gate der CI-Pipeline mitberücksichtigt. |
| Statische Codeanalyse: Formatierung | Eine ungeeignete Formatierung erschwert die Lesbarkeit des Quellcodes. Aus diesem Grund wird das Tool Prettier verwendet, um eine konsistente und gut lesbare Formatierung zu gewährleisten. |
| Architekturtests | Architekturvorgaben sollen die langfristige Wartbarkeit der Software sicherstellen. Das Tool Dependency Cruiser wird dazu verwendet, um die aktuelle Softwarestruktur mit den Architekturvorgaben abzugleichen und bei Abweichungen Alarm zu schlagen.|
| Git Hooks | Mithilfe von Husky und lint-staged werden beim Installieren der Abhängigkeiten Git Hooks eingerichtet. Durch die Git Hooks werden vor jedem Commit automatisch Auto-Fix-Operationen von Prettier und ESLint ausgeführt, um Formatierungsfehler sowie Code-Smells und Bug-Patterns frühzeitig zu beheben. |
| Logging | Logging ermöglicht es Entwicklern, Fehler nachzuverfolgen und zu analysieren. Durch die Verwendung von pino als Logger werden wichtige Informationen protokolliert, um die Fehlerdiagnose und -behebung zu erleichtern. |

### Sicherheit

| Maßnahme | Erläuterung |
| ------------- | ------------- |
| Statische Codeanalyse: Abhängigkeiten | In Projekten werden oft Module von Drittanbietern genutzt, die Schwachstellen aufweisen können. Um die Sicherheit von diesen Modulen sicherzustellen, wird Dependabot eingesetzt. Dieses Tool prüft regelmäßig alle Projektabhängigkeiten und erstellt bei der Entdeckung unsicherer Module automatisch einen Pull-Request. |
| Penetrationstests | Penetrationstests decken Sicherheitslücken in der Software auf, die von potenziellen Angreifern ausgenutzt werden könnten. Das Tool ZED Attack Proxy wird im Projekt verwendet, um Sicherheitslücken in der Produktionsumgebung zu identifizieren und als GitHub-Issue zu hinterlegen. |

### Performance

| Maßnahme | Erläuterung |
| ------------- | ------------- |
| Stresstests | Stresstests ermöglichen die Überprüfung der Reaktionszeit der Anwendung unter erhöhter Last. Aufgrund der Nutzung einer eingeschränkten Version der OpenWeather API wird bewusst auf einen Stresstest gegen diese API verzichtet. Stattdessen wird ein Stresstest gegen die Planetscale-Datenbank durchgeführt. Hierbei kommt das Tool k6 zum Einsatz, um die Lastszenarien zu simulieren und die Performance der Anwendung zu analysieren. |

# Bausteinsicht

## Komponentendiagramm

Das nachfolgende Diagramm zeigt die Unterteilung der Anwendung in ihre einzelnen Komponenten auf:

![Komponentendiagramm vpd](https://github.com/Daumel/sqs-project-weather-check/assets/44206289/9bc6c678-0b12-4af0-a583-b441ceed6d32)

## API-Endpunkte des Backends

In der nachfolgenden Tabelle wird beschrieben, wie die API-Endpunkte des Backends angesprochen werden können. Konkrete Beispiele für API-Aufrufe sind in dem Repository unter [__tests__/sample_calls](https://github.com/Daumel/sqs-project-weather-check/tree/main/__tests__/sample_calls) zu finden.

| Zweck | Request-Methode | URL | Query-Parameter | Body |
| ------------- | ------------- | ------------- | ------------- | ------------- |
| Wetterdaten anhand des Längen- und Breitengrads abrufen | GET | /api/api-forecast | name: Ortsname <br /> lat: Breitengrad <br /> lon: Längengrad | - |
| Städte anhand eines Suchbegriffes abrufen | GET | /api/api-search-options | term: Suchbegriff | - |
| In der Datenbank gespeicherte Wetter-Checks abrufen | GET | /api/weather-checks | - | - |
| Wetter-Checks anhand des Ortnamens in der Datenbank löschen | DELETE | /api/weather-checks | name: Ortsname | - |
| Wetter-Check in der Datenbank speichern | POST | /api/weather-check | - | name: Ortsname <br /> temp: Temperatur |

## Abhängigkeitsgraph

Der nachfolgende Abhängigkeitsgraph stellt die Beziehungen zwischen den Modulen detailliert dar:

![dependency-graph](https://github.com/Daumel/sqs-project-weather-check/assets/44206289/078a382c-0219-4b27-9b23-1de4b09d995d)

# Architekturentscheidungen

## Ordnerstruktur
Für die Strukturierung des Next.js-Projekts wurde die Ordnerstruktur gewählt, die auch im Abhängigkeitsgraphen dargestellt ist. Der Aufbau, bestehend aus den Hauptordnern _components_, _pages_ und _styles_, folgt den Best Practices von Next.js und ist in vielen öffentlich einsehbaren Repositories zu finden. Ein solches Beispiel ist [briOS](https://github.com/brianlovin/briOS).

Der _components_-Ordner enthält die Frontend-React-Komponenten der Anwendung. Diese Komponenten sind die Bausteine der UI und können beliebige Elemente umfassen, von einzelnen Bedienelementen bis hin zu komplexen Modulen. Im _pages/api_-Ordner sind die Backend-Handler von Next.js für die API-Routen untergebracht. Hier befinden sich Funktionen, die API-Anfragen bearbeiten und entsprechende Antworten liefern. Der _styles_-Ordner enthält schließlich alle CSS-Dateien, die zur Darstellung der UI verwendet werden.

## Eigenständiger Job zum Erstellen eines Datenbank-Branches
Der Job 'check-code-quality' führt Integrations- und End-to-End-Tests aus. Bevor diese durchgeführt werden können, muss ein Datenbank-Branch erstellt werden. Hierfür wurde der Job 'create-database-branch' definiert, der eine Vorbedingung des 'check-code-quality' Jobs ist:

![Workflow](https://github.com/Daumel/sqs-project-weather-check/assets/44206289/8f64aa94-7e11-487c-a436-c27f3433adc5)

Die Entscheidung für dieses Vorgehen beruht auf der möglichen Wiederverwendbarkeit des 'create-database-branch' Jobs. Ein mögliches Szenario könnte sein, dass Entwickler über den Trigger `workflow_dispatch` auf Knopfdruck einen Datenbank-Branch für ihre User-Story erstellen. Dies würde den in der README beschriebenen manuellen Prozess zur Erstellung eines Datenbank-Branches weitestgehend ersetzen und die Effizienz des Entwicklungsprozesses erhöhen.

Damit der 'check-code-quality' Job auf den erstellten Connection String zugreifen kann, schreibt der 'create-database-branch' Job diesen in den Output. Da die Datenbank auf einer Kopie der Produktionsdatenbank basiert und potenziell sensible Informationen enthält, stellt dies ein Sicherheitsrisiko dar. Der Connection String wird deshalb durch den 'create-database-branch' Job mit GPG verschlüsselt und erst im 'check-code-quality' Job wieder entschlüsselt.

# Qualitätsszenarien

In diesem Abschnitt werden die Qualitätsziele anhand von Qualitätsszenarien konkretisiert und verdeutlicht.

| Qualitätsziel | Qualitätsszenario | Beschreibung |
| ------------- | ------------- | ------------- |
| Querschnitt | Erfolgreicher Check-Code-Quality Job | Der nächtlich ausgeführte [Check-Code-Quality Job](https://github.com/Daumel/sqs-project-weather-check/actions/workflows/check-code-quality.yml) läuft erfolgreich durch. |
| Querschnitt | Erfolgreicher Check-Deployment Job | Der nächtlich ausgeführte [Check-Deployment Job](https://github.com/Daumel/sqs-project-weather-check/actions/workflows/check-deployment.yml) läuft erfolgreich durch. |
| Funktionalität  | Korrektes Verhalten | Die Anwendung verhält sich entsprechend der mit Gherkin definierten [Anwenderszenarien](https://github.com/Daumel/sqs-project-weather-check/blob/main/__tests__/e2e/features/weatherCheck.feature).|
| Funktionalität | Coverage | Die Line-Coverage der von Jest durchgeführten Unit- und Integrationstests beträgt mindestens 80%. |
| Wartbarkeit | Verständliche Architekturdokumentation | Ein Entwickler möchte die Vorschläge für Städte alphabetisch sortiert anzeigen lassen. Mithilfe des Komponentendiagramms kann er innerhalb weniger Minuten erkennen, in welcher Datei er die erforderlichen Anpassungen vornehmen muss. |
| Wartbarkeit | Verständliche Architekturdokumentation | Ein Entwickler möchte die API-Endpunkte der Anwendung anpassen. Mithilfe des Komponentendiagramms kann er innerhalb weniger Minuten erkennen, in welchen Dateien er die erforderlichen Anpassungen vornehmen muss. |
| Wartbarkeit | Verständliche Logs | Ein Benutzer beschwert sich, dass bei der Eingabe eines Suchbegriffs keine Städte erscheinen. Anhand der Analyse der Logs kann ein Entwickler schnell erkennen, ob dies durch fehlerhafte Anfragen gegen die OpenWeather API verursacht wird. |
| Sicherheit | Keine offenen Pull-Requests von Dependabot | Alle von Dependabot gestellten Pull-Requests werden innerhalb von 10 Werktagen einer Überprüfung unterzogen und bei fehlenden Vetos gemergt. Hinweis: Um die Features des Projekts zu demonstrieren, bleibt ein von Dependabot gestellter Pull-Request offen. |
| Sicherheit | Keine offenen Issues von ZAP | Ein von dem ZED Attack Proxy erstelltes Issue wird innerhalb von 10 Werktagen einer Überprüfung unterzogen und bei bei fehlenden Vetos behoben. Hinweis: Um die Features des Projekts zu demonstrieren, bleibt das von ZAP erstellte Issue offen. |
| Performance | Antwortzeit | Das System bearbeitet selbst bei hoher Last eine Datenbankabfrage innerhalb einer dreiviertel Sekunde. |

