## Notizen

Wie können GVI und K10plus-Zentral mit VuFind verwendet werden?

Testweise ist GVI mit Search2 konfiguriert. Das liefert Suchergebnisse in `RecordCollectionFactory::factory` mit `id = "(AT-OBV)AC12159611"`, `recordtype = "GviMarcATOBV"` oder auch `recordtype = "GviMarcDE602"` und `fullrecord = MARCXML`.

In der weiteren Verarbeitung in getSolrRecord wird geschaut, ob es einen Record Driver namens "Search2GviMarcATOBV" (Präfix + record_format oder recordtype) gibt und als Fallback der Record Driver "Search2Default" genommen. Search2Default ist eine Erweiterung von SolrDefault.

Mit
`php public/index.php generate plugin VuFind\\RecordDriver\\Search2GviMarcATOBV` oder noch besser
`php public/index.php generate plugin VuFind\\RecordDriver\\SolrGviMarcDE605 VuFind\\RecordDriver\\SolrDefaultFactory`
lässt sich ein neuer Record Driver erzeugen, aber da es auch weitere Werte für `recordtype` gibt, hilft das nicht wirklich. Deshalb sollte eventuell `record_format` gesetzt werden. Allerdings hat BOSS tatsächlich viele Implementierungen, nämlich SolrGviMarc.php, SolrGviMarcDE101.php, SolrGviMarcDE600.php, SolrGviMarcDE602.php, SolrGviMarcDE604.php, SolrGviMarcDE627.php, SolrGviMarcATOBV.php, SolrGviMarcDE576.php, SolrGviMarcDE601.php, SolrGviMarcDE603.php und SolrGviMarcDE605.php.

## Links

* https://vufind.org/wiki/configuration:gvi
* https://vufind.org/wiki/configuration:k10plus-zentral
* https://www.tub.tuhh.de/tubfind-blog/page/6/
* https://wiki.k10plus.de/spaces/K10PLUS/pages/589135897/MARC-Export+f%C3%BCr+K10plus-Zentral
* https://zeitschriftendatenbank.de/fileadmin/user_upload/ZDB/pdf/arbeitshilfen/ZDB_Bearbeiterkennzeichen.pdf
* https://github.com/gbv/k10plus-items/blob/main/kxp-libraries.tsv
