Mini web travel backend aplikacija koju sam napravila koristi Node.js i MongoDB bazu podataka.
Baza je smještena online na MongoDB Atlasu. Aplikacija ispunjava većinu zahtjeva navedenih u opisu zadatka.

U repozitoriju se nalaze screenshotovi baze i kolekcija koje sam kreirala. U fajlu app.js, prilikom pokretanja aplikacije, kreirala sam potrebne kolekcije i odmah ubacila admin korisnika u bazu.

Frontend dio nisam stigla razviti u istoj mjeri kao backend, pa sam većinu funkcionalnosti testirala pomoću Postman-a. Ako je potrebno, mogu priložiti screenshotove testiranja.

Najveći problem na koji sam naišla bio je prikaz naziva kategorije na Index stranici. Kada povučem travel podatke, vraća se samo ID kategorije. Pokušala sam napraviti dodatni fetch kako bih na osnovu tog ID-a dohvatila kategoriju. Međutim, funkcija fetch očekuje string, dok je ID u formatu mongoose.Types.ObjectId, i nisam ga uspjela pravilno konvertovati u string. Zbog toga mi to drugo dohvaćanje nije radilo. Pokušavala sam riješiti problem, ali u zadanom periodu nisam uspjela.