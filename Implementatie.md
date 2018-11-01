## Implementatie

### Het project clonen
Maak een folder aan waar je dit project in wil zetten bijvoorbeeld in `Documents/Avans/`.

Je kan het project clone op deze manier: 

    git clone git@github.com:Pegagus-IT/VAT.git

> Heb je nog geen git? [Hier](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git) kan je zien hoe je git installeert.

### MySQL Installeren
Voor deze applicatie hebben we [MySQL database versie 5.7.23](https://dev.mysql.com/downloads/mysql/5.7.html) gebruikt je kan het downloaden via [deze](https://dev.mysql.com/downloads/mysql/5.7.html) link.

### SQL opzetten
Ben ervan verzekerd dat je al een applicatie op je computer hebt staan waarmee je MYSQL kan runnen, bijvoorbeeld [MAMP](https://www.mamp.info/en/) of [XAMPP](https://www.apachefriends.org/index.html).

Zorg er ook voor dat je een data base management application hebt een voorbeeld hiervan is [Sequel Pro](https://www.sequelpro.com/) 
> Het volgende voorbeeld word getoont in [Sequel Pro](https://www.sequelpro.com/)

1. Start Sequel Pro op.
2. Connect naar de database met de door jou ingestelde gegevens. Niks ingesteld? standaard is de login: root en het wachtwoord: root.
3. Maak een nieuw database aan doormiddel van rechtboven op het dropdown menu te drukken en dan "Add Database" of via het commando alt+shift+a, maak de naam van de database "**vat**".
4. Importeer de shapes tabel via het menu: file -> import ( Of via het commando command+shift+i ) en selecteer dan [dit](https://github.com/Pegagus-IT/VAT/blob/master/docs/vat.sql) sql bestand. Dit bestand staat in de docs folder in het gecloonde project. 
5. Maak een nieuwe gebruiker aan in de database "**vat**" met gebruikersnaam "vat" en wachtwoord "$u_7h~M3dTc#*q2x4_L;oqJkc7wyx^/n"
> Zorg er altijd voor dat je de MYSQL server aan hebt staan voor opslaan of inladen!