---
url: https://simpleasyty.com/de/simple-db/docs/table-properties/
language: de
---

SQL STUDIO & KATALOG

# Tabelleneigenschaften prüfen und ändern

General, Columns, Constraints, Indexes, DDL und Restrictions mit den passenden Rechten verwenden.

## Properties öffnen

Eine Tabelle in SQL Studio öffnen und Properties wählen. Data zeigt Zeilen, Properties Katalog- und Schemadetails. General zeigt Name, Typ, Spaltenzahl, Primärschlüssel, Indexzahl und eigenen Zugriff. Die Beschreibung lässt sich mit Write ändern.

Open as SQL öffnet einen separaten SQL-Tab mit einer SELECT-Abfrage zum Durchsuchen der Relation. Die CREATE-Definition steht dagegen unter DDL.

## Das Columns-Raster lesen

Columns zeigt Column, Type, Nullable, Key, Default und Extra. Länge und Genauigkeit des Typs, YES/NO für NULL sowie Engine-Kennzeichen wie PRI und MUL prüfen. PRI kennzeichnet eine Primärschlüsselspalte; die vollständige Indexdefinition steht unter Indexes. Extra kann auto_increment zeigen. Ein Strich bedeutet, dass für diese Zelle kein Wert gemeldet wurde.

## Spalten hinzufügen, ändern oder löschen

Schemaänderungen erfordern Admin auf der physischen Tabelle. Add column oder das Aktionsmenü der Spalte verwenden. Das Formular unterstützt Name, Typ, passende Länge/Genauigkeit/Skalierung oder ENUM-Werte, Standardwert, NULL-Zulässigkeit und gegebenenfalls Primärschlüssel/Auto-Increment. Kombinationen werden validiert. Drop column verlangt Bestätigung und entfernt die gespeicherten Spaltenwerte; vorher abhängige Abfragen prüfen.

## Constraints und Indizes

Constraints zeigt PRIMARY KEY und UNIQUE schreibgeschützt. Definitionen unter Indexes verwalten. Das Raster zeigt Name, Art und geordnete Spalten. Mit Admin stehen gegebenenfalls Add index, Edit, Drop index und Drop primary key zur Verfügung.

Ein Index kann mehrere Spalten umfassen. Bearbeiten ersetzt ihn durch DROP und danach ADD, ohne Transaktion. Schlägt der Ersatz fehl, vor erneutem Versuch die aktuelle Definition prüfen; der ursprüngliche Index kann bereits entfernt sein.

## DDL, Views und Abfragen

DDL zeigt eine schreibgeschützte SQL-Definition mit Copy DDL. Tabellen-DDL rekonstruiert die Struktur und sichert keine Zeilen. Eine SQL-View zeigt Spalten und, soweit von der Engine geliefert, CREATE VIEW; sie hat keine Bearbeitung der Tabellenspalten und keine Bereiche Constraints oder Indexes.

Eine gespeicherte Abfrage bietet stattdessen General, Result views, Restrictions und SQL preview. SQL-View, gespeicherte Abfrage und Ergebnisansicht sind unterschiedliche Objekte.

## Rechte und wiederverwendbare Darstellung

Read erlaubt Einsicht. Write erlaubt passende Änderungen an Beschreibung und gespeicherten Ergebnisansichten. Admin erlaubt Schemaänderungen und das Bearbeiten von Restrictions. Result views verwaltet Darstellungen, keine SQL-Spaltentypen. App-Zugang und Zugriff auf die Confluence-Seite sind zusätzlich erforderlich.
