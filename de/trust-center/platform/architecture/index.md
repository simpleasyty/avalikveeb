---
url: https://simpleasyty.com/de/trust-center/platform/architecture/
language: de
---

PLATTFORM

# Architektur

Simpleasyty entwickelt Forge-Apps für Atlassian Cloud. Ziel ist ein kleines, plattformnatives Design mit einem einfachen Kundenerlebnis und verständlichem Vertrauensmodell.

## Auf Atlassian Forge aufgebaut

Die Architektur folgt einem kurzen, bewussten Pfad: Atlassian bildet die Anwendungsgrenze, es wird nur das für die Funktion Erforderliche verarbeitet und das Ergebnis kehrt auf die Confluence-Seite zurück, auf der die Arbeit bereits stattfindet.

Unsere Anwendungen laufen auf Atlassian Forge und bleiben nahe an der Atlassian-Plattform. Für den Kernproduktpfad vermeiden wir nach Möglichkeit separate Anwendungsinfrastruktur.

KUNDENDATENFLUSS

## Datenfluss

### Daten gelangen aus Atlassian oder vom Benutzer in die App

Daten stammen aus Atlassian oder werden vom Kunden im normalen App-Gebrauch bereitgestellt. Der Workflow beginnt in den Systemen und Seiten, die Kunden bereits verwalten.

### Verarbeitung innerhalb Atlassians

Die Kernverarbeitung findet innerhalb der Atlassian-Umgebung statt, damit der Datenpfad klein und vorhersehbar bleibt. Enterprise-Prüfer bewerten eine klare Plattformgrenze für den Kernpfad.

### Das Ergebnis kehrt zu Confluence zurück

Das Ergebnis wird in Confluence angezeigt, auf der Seite, auf der Teams bereits zusammenarbeiten. Confluence bleibt der vertraute Ort für die Arbeit.

ENTERPRISE-PRÜFUNG

## Warum diese Architektur wichtig ist

Diese praktischen Ergebnisse machen die Grenze des Kernprodukts für Enterprise-Teams leichter verständlich und prüfbar.

### Einfachheit

Eine kleinere Architektur ist für IT-Teams leichter zu verstehen, zu prüfen und langfristig zu unterstützen. Weniger bewegliche Teile machen die beteiligten Plattformfunktionen klarer.

### Privacy by Design

Kundendaten bleiben für den Kernproduktpfad innerhalb Atlassians. Dadurch wird unnötige Exposition reduziert und nur verarbeitet, was die Funktion benötigt.

### Plattformausrichtung

Das Produkt arbeitet mit der Plattform, die Kunden bereits vertrauen und verwalten. Bestehende Identitäts-, Berechtigungs- und Confluence-Workflows bleiben zentral.

### Klares Vertrauensmodell

Die Architektur erklärt ohne Implementierungsdetails, wo Daten verarbeitet werden. Beschaffung und Sicherheit können die relevante Produktgrenze schnell nachvollziehen.

WEITERE VERTRAUENSINFORMATIONEN

## Weiterführende Informationen

Lesen Sie weitere Informationen zu Sicherheit, Architektur und der Enterprise-Prüfung.

[**Sicherheit** Schutz von Kundendaten und Umgang mit Vorfällen prüfen.](https://simpleasyty.com/de/trust-center/security/)[**Enterprise-FAQ** Antworten für Beschaffung und technische Prüfung lesen.](https://simpleasyty.com/de/trust-center/enterprise/faq/)

Diese Übersetzung dient der Information. Bei Abweichungen gilt die englische Fassung.
