---
url: https://simpleasyty.com/de/simple-db/docs/sql-parameters/
language: de
---

ABFRAGEN ERSTELLEN

# Benannte SQL-Parameter verwenden

Ergänzen Sie gespeicherte Abfragen um benannte Werte und binden Sie diese in Studio oder einem Confluence-Makro.

## Benannte Parameter schreiben

Verwenden Sie in SQL einen Doppelpunkt gefolgt von einem Namen, zum Beispiel :status oder :owner_id. Simple DB erkennt die Namen und fragt beim Ausführen nach Werten.

## Werte in Studio angeben

Geben Sie vor der Ausführung im Parameterbereich für jeden Parameter einen Wert ein. Die Werte werden für diese Ausführung gebunden; im gespeicherten SQL bleiben die benannten Platzhalter erhalten.

## Werte in einem Makro binden

Wenn eine gespeicherte oder benutzerdefinierte Abfrage als Makroquelle dient, konfigurieren Sie einen Parameter als fest, damit sein Wert im Makro gespeichert wird, oder machen Sie ihn sichtbar, damit Seitenleser:innen einen Wert eingeben können. Inline-Wertmakros zeigen Leser:innen keine Parameter.

## Datentypen beachten

Parameterwerte werden für die Ausführung gesammelt und bei Bedarf umgewandelt. Verwenden Sie einen Wert, der zum Speichertyp der zugrunde liegenden Spalte passt, und testen Sie die Abfrage in Studio vor der Veröffentlichung.

## Werte mit Fixed, Context oder Expose binden

Fixed speichert einen vom Autor vorgegebenen Wert. Context übernimmt einen verfügbaren Wert aus dem aktuellen Confluence-Kontext: page.id, page.title, space.id, space.key oder user.accountId. Expose lässt angemeldete Leser einen Wert über das Makroformular eingeben; konfigurieren Sie bei Verfügbarkeit Felddarstellung, Reihenfolge, Layout und das Leeren nach dem Absenden. Fehlt ein erforderlicher Kontextwert, wird die Ausführung verhindert, statt einen unpassenden Wert einzusetzen. Das Inline-Makro bietet Fixed und Context ohne Expose. Anonymes Lesen unterstützt nur feste Parameter.
