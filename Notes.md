## Notizen

Wie können GVI und K10plus-Zentral mit VuFind verwendet werden?

Testweise ist GVI mit Search2 konfiguriert. Das liefert Suchergebnisse in RecordCollectionFactory::factory mit id = "(AT-OBV)AC12159611", recordtype = "GviMarcATOBV" und fullrecord = MARCXML.

In der weiteren Verarbeitung in getSolrRecord wird geschaut, ob es einen Record Driver namens "Search2GviMarcATOBV" (Präfix + record_format oder recordtype) gibt und als Fallback der Record Driver "Search2Default" genommen. Search2Default ist eine Erweiterung von SolrDefault.

