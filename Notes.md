## Notizen

Wie können GVI und K10plus-Zentral mit VuFind verwendet werden?

Testweise ist GVI mit Search2 konfiguriert. Das liefert Suchergebnisse in `RecordCollectionFactory::factory` mit `id = "(AT-OBV)AC12159611"`, `recordtype = "GviMarcATOBV"` oder auch `recordtype = "GviMarcDE602"` und `fullrecord = MARCXML`.

In der weiteren Verarbeitung in getSolrRecord wird geschaut, ob es einen Record Driver namens "Search2GviMarcATOBV" (Präfix + record_format oder recordtype) gibt und als Fallback der Record Driver "Search2Default" genommen. Search2Default ist eine Erweiterung von SolrDefault.

Mit
`php public/index.php generate plugin VuFind\\RecordDriver\\Search2GviMarcATOBV` oder noch besser
`php public/index.php generate plugin VuFind\\RecordDriver\\SolrGviMarcDE605 VuFind\\RecordDriver\\SolrDefaultFactory`
lässt sich ein neuer Record Driver erzeugen, aber da es auch weitere Werte für `recordtype` gibt, hilft das nicht wirklich. Deshalb sollte eventuell `record_format` gesetzt werden. Allerdings hat BOSS tatsächlich viele Implementierungen, nämlich SolrGviMarc.php, SolrGviMarcDE101.php, SolrGviMarcDE600.php, SolrGviMarcDE602.php, SolrGviMarcDE604.php, SolrGviMarcDE627.php, SolrGviMarcATOBV.php, SolrGviMarcDE576.php, SolrGviMarcDE601.php, SolrGviMarcDE603.php und SolrGviMarcDE605.php.

## GVI

https://disco.bib.uni-mannheim.de/vufind/GVIRecord/(DE-101)1050368010?sid=21823#details
```
LEADER	00000nam a2200000uc 4500
001 	1050368010
003 	DE-101
005 	20210428164133.0
007 	cr||||||||||||
008 	140428s2014    gw |||||o|||| 00||||ger  
015 			|a 14,O05  |2 dnb 
016 	7 		|2 DE-101  |a 1050368010 
020 			|a 9783639628937  |9 978-3-639-62893-7 
020 			|a 3639628934  |9 3-639-62893-4 
024 	3 		|a 9783639628937 
024 	7 		|2 urn  |a urn:nbn:de:101:1-201404282206 
035 			|a (DE-599)DNB1050368010 
035 			|a (OCoLC)879514695 
040 			|a 1240  |b ger  |c DE-101  |d 9999 
041 			|a ger 
044 			|c XA-DE-SL 
082 	7 	4 	|8 7\p  |a 020  |q DE-101  |2 23sdnb 
100 	1 		|8 1\p  |a Funk, Stephanie  |e Verfasser  |4 aut 
245 	1 	0 	|a VuFind geht neue Wege  |b Die Erstellung des bibliografischen Portals deutschsprachiger Felidae-Romane und Erzählungen vom 18. - 21. Jahrhundert  |c Stephanie Funk 
250 			|a 1. Aufl. 
264 		1 	|a Saarbrücken  |b AV Akademikerverlag  |c 2014 
300 			|a Online-Ressource 
336 			|a Text  |b txt  |2 rdacontent 
337 			|a Computermedien  |b c  |2 rdamedia 
338 			|a Online-Ressource  |b cr  |2 rdacarrier 
500 			|a Lizenzpflichtig. - Vom Verlag als Druckwerk on demand und/oder als E-Book angeboten 
583 	1 		|a Archivierung/Langzeitarchivierung gewährleistet  |5 DE-101  |2 pdager 
650 		7 	|8 2\p  |0 (DE-588)4634625-9  |0 https://d-nb.info/gnd/4634625-9  |0 (DE-101)961462434  |a Portal  |g Internet  |2 gnd 
650 		7 	|8 3\p  |0 (DE-588)4006439-6  |0 https://d-nb.info/gnd/4006439-6  |0 (DE-101)040064395  |a Bibliothek  |2 gnd 
650 		7 	|8 4\p  |0 (DE-588)4423007-2  |0 https://d-nb.info/gnd/4423007-2  |0 (DE-101)948519320  |a Suchmaschine  |2 gnd 
650 		7 	|8 5\p  |0 (DE-588)4145270-7  |0 https://d-nb.info/gnd/4145270-7  |0 (DE-101)041452704  |a Bibliothekskatalog  |2 gnd 
650 		7 	|8 6\p  |0 (DE-588)7721988-0  |0 https://d-nb.info/gnd/7721988-0  |0 (DE-101)1007897066  |a Google Bücher  |2 gnd 
653 			|a (Produktform)Electronic book text 
653 			|a Open Source Software 
653 			|a VuFind 
653 			|a Bibliografisches Portal 
653 			|a features 
653 			|a Katzenbücher 
653 			|a Datenumwandlung 
653 			|a Bibliothekssoftware 
653 			|a Online-Katalog 
653 			|a Bibliothekskatalog 
653 			|a (VLB-WN)1635: Informatik, EDV/Anwendungs-Software 
850 			|a DE-101a  |a DE-101b 
856 	4 	0 	|u https://nbn-resolving.org/urn:nbn:de:101:1-201404282206  |x Resolving-System 
856 		0 	|u https://d-nb.info/1050368010/34  |x Langzeitarchivierung Nationalbibliothek 
856 	4 		|u https://www.akademikerverlag.de  |x Verlag 
883 	1 		|8 1\p  |a npi  |d 20200611  |q DE-101  |u https://d-nb.info/provenance/plan#npi 
883 	0 		|8 2\p  |a aepgnd  |c 0,032  |d 20160523  |q DE-101  |u https://d-nb.info/provenance/plan#aepgnd 
883 	0 		|8 3\p  |a aepgnd  |c 0,010  |d 20160523  |q DE-101  |u https://d-nb.info/provenance/plan#aepgnd 
883 	0 		|8 4\p  |a aepgnd  |c 0,004  |d 20160523  |q DE-101  |u https://d-nb.info/provenance/plan#aepgnd 
883 	0 		|8 5\p  |a aepgnd  |c 0,004  |d 20160523  |q DE-101  |u https://d-nb.info/provenance/plan#aepgnd 
883 	0 		|8 6\p  |a aepgnd  |c 0,004  |d 20160523  |q DE-101  |u https://d-nb.info/provenance/plan#aepgnd 
883 	0 		|8 7\p  |a aepsg  |c 1,000  |d 20140429  |q DE-101  |u https://d-nb.info/provenance/plan#aepsg 
925 	r 		|a ro  |a ra 
925 	p 		|a pd 
927 			|a 92864512
```

https://fernleihe.boss.bsz-bw.de/Record/(DE-627)82029375X?sid=77078867#details:
```
LEADER	00000cam a2200000 c 4500
001 	82029375X
003 	DE-627
005     20220719112405.0
007     tu
008 	150316s2014    gw |||||      00| ||ger c
020 			|a 9783639628937 
035 			|a (DE-627)82029375X 
035 			|a (DE-599)GBV82029375X 
035 			|a (OCoLC)951441251 
040 			|a DE-627  |b ger  |c DE-627  |e rakwb 
041 			|a ger 
044 			|c XA-DE 
100 	1 		|a Funk, Stephanie  |4 aut 
245 	1 	0 	|a VuFind geht neue Wege  |b die Erstellung des bibliografischen Portals deutschsprachiger Felidae-Romane und Erzählungen vom 18. - 21. Jahrhundert  |c Stephanie Funk 
264 		1 	|a Saarbrücken  |b AV Akademikerverl.  |c 2014 
300 			|a 160 S.  |b Ill., graph. Darst. 
336 			|a Text  |b txt  |2 rdacontent 
337 			|a ohne Hilfsmittel zu benutzen  |b n  |2 rdamedia 
338 			|a Band  |b nc  |2 rdacarrier 
490 	0 		|a Reihe Formalwissenschaften 
500 			|a Literaturverz. S. 109 - 113 
924 	0 		|a 1530737397  |b DE-841  |9 841  |c GBV  |d d  |g 2015 A 342  |g 2015 A 342  |h ZHB Dir  |h Dir 
951 			|a BO  
```

## Links

* https://vufind.org/wiki/configuration:gvi
* https://vufind.org/wiki/configuration:k10plus-zentral
* https://www.tub.tuhh.de/tubfind-blog/page/6/
* https://wiki.k10plus.de/spaces/K10PLUS/pages/589135897/MARC-Export+f%C3%BCr+K10plus-Zentral
* https://zeitschriftendatenbank.de/fileadmin/user_upload/ZDB/pdf/arbeitshilfen/ZDB_Bearbeiterkennzeichen.pdf
* https://github.com/gbv/k10plus-items/blob/main/kxp-libraries.tsv
