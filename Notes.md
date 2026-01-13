## Notizen

Wie können GVI und K10plus-Zentral mit VuFind verwendet werden?

Testweise ist GVI mit Search2 konfiguriert. Das liefert Suchergebnisse in `RecordCollectionFactory::factory` mit `id = "(AT-OBV)AC12159611"`, `recordtype = "GviMarcATOBV"` oder auch `recordtype = "GviMarcDE602"` und `fullrecord = MARCXML`.

In der weiteren Verarbeitung in getSolrRecord wird geschaut, ob es einen Record Driver namens "Search2GviMarcATOBV" (Präfix + record_format oder recordtype) gibt und als Fallback der Record Driver "Search2Default" genommen. Search2Default ist eine Erweiterung von SolrDefault.

Mit `php public/index.php generate plugin VuFind\\RecordDriver\\Search2GviMarcATOBV` lässt sich ein neuer Record Driver erzeugen, aber da es auch weitere Werte für `recordtype` gibt, hilft das nicht wirklich. Deshalb muss irgendwie `record_format` gesetzt werden.