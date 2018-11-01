## Productverantwoording

### Inhoud
* [Development Tools](https://github.com/Pegagus-IT/VAT/wiki/Productverantwoording/#development-tools)
* [Beheersysteem](https://github.com/Pegagus-IT/VAT/wiki/Productverantwoording/#beheersysteem)
* [Opzetten ontwikkel omgeving](https://github.com/Pegagus-IT/VAT/wiki/Productverantwoording/#opzetten-ontwikkel-omgeving)
* [Opzetten productie omgeving](https://github.com/Pegagus-IT/VAT/wiki/Productverantwoording/#opzetten-productie-omgeving)
* [Testrapport](https://github.com/Pegagus-IT/VAT/wiki/Productverantwoording/#testrapport)

### Development Tools
Tijdens de development van deze applicatie hebben wij de keuze gemaakt om gebruik te maken van de volgende tools:
* [IntelliJ IDEA](https://www.jetbrains.com/idea/)
* [Github Desktop](https://desktop.github.com/)
* [Sequel Pro](https://www.sequelpro.com/)
* [Brew MySQL](https://gist.github.com/operatino/392614486ce4421063b9dece4dfe6c21)

### Beheersysteem
Als beheersysteem word deze github gebruikt, in deze github kan je alles vinden over de applicatie en ook alles goed bijhouden. Onder het kopje "[Code](https://github.com/Pegagus-IT/VAT)" in github kan je zoals het zelf al vermeld de code vinden van deze applicatie. 

Via hier kan je de code ook weer clone naar je eigen werkomgeving meer informatie hierover kan je vinden bij [implementatie](https://github.com/Pegagus-IT/VAT/wiki/Implementatie).
> Een kleine simpele uitleg nodig over github bekijk dan [deze](https://guides.github.com/activities/hello-world/) pagina.

### Opzetten ontwikkel omgeving
De ontwikkeling van deze applicatie heeft zich helemaal voorgedaan in [IntelliJ IDEA](https://www.jetbrains.com/idea/), de keuze hiervoor is omdat IntelliJ veel handige tools heeft om het developer sneller en makkelijker te maken voor je. Dit kan dus uiteindelijk veel tijd schelen.

De ontwikkel omgeving in IntelliJ is helemaal opgezet. Voor SQL op te zetten verwijzen we je door naar [implementatie](https://github.com/Pegagus-IT/VAT/wiki/Implementatie#sql-opzetten).

Voor een handige video hoe je snel en makkelijk te werk kan gaan binnen IntelliJ klik dan [hier](https://github.com/Pegagus-IT/VAT/wiki/Video).

### Opzetten productie omgeving
De productie omgeving is het eindresultaat van de VAT applicatie.

**De oplevering van dit product bevat:**
* [Het applicatie bestand](https://github.com/Pegasus-IT/VAT/blob/master/docs/VAT-1.0-SNAPSHOT.jar?raw=true) ( VAT-1.0-SNAPSHOT.jar )
* [De SQL](https://github.com/Pegagus-IT/VAT/blob/master/docs/vat.sql) ( De MySQL import )

**De oplevering van dit product bevat niet:**
* Een installatie van java 8
* Extra bestanden voor het inladen van vormen

**Benodigdheden voor het product:**
* [Minimaal java 8](https://www.java.com/nl/download/)
* [MySQL database versie 5.7.23](https://dev.mysql.com/downloads/mysql/5.7.html)

Voor het inrichten van MySQL kan word je doorverwezen naar [implementatie](https://github.com/Pegagus-IT/VAT/wiki/Implementatie#mysql-installeren).

**Wat word er geleverd bij de applicatie**

Door Avans is duidelijk aangeven wat ze minimaal verwachten voor een goede applicatie. 

De verwachting waren als volgt:
Minimaal 5 vormen met deze 3 vormen er al in: 
* Bol
* Blok
* Cilinder

Onze toevoeging hierop is:
* Kegel
* Kubus
* Piramide

Je kan alle vormen en berekeningen bekijken op de [vormen](https://github.com/Pegagus-IT/VAT/wiki/Vormen) pagina. Uiteindelijk kan je dus ook van deze vormen een analyse doen en de inhoud berekenen.

We hebben het ook mogelijk gemaakt om aangemaakte vormen te gaan bewerken naar andere maten, je kan uiteindelijk ook de aangemaakt vormen verwijderen als dat nodig is.

Het is ook mogelijk om vormen in te laden en op te slaan via:
* Tekst
* Object
* SQL

Als je nog meer dieper in wil gaan op hoe de applicatie werkt kan je de [Use Case Diagram](https://github.com/Pegagus-IT/VAT/wiki/Usecasediagram) en de [Use Case Scenario's](https://github.com/Pegagus-IT/VAT/blob/master/docs/Use%20Case%20Scenarios%20-%20VAT.pdf) erbij pakken. Als je nog meer informatie wil over een ander onderdeel kan je dit terug vinden in de sidebar.

### Testrapport
Je kan het testrapport vinden in de docs folder ( of klik [hier](https://rawcdn.githack.com/Pegasus-IT/VAT/37b50ea38f57783183810f8a1baf9ec97e088c56/docs/Test%20Results%20-%20All_in_VAT_test.html), het testrapport is een html bestand dus je moet het project gecloont hebben om het goed in te zien of je moet de html code over kopiëren. 