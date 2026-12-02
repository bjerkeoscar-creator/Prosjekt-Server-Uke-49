# Prosjekt Server

I dette prosjektet så skulle jeg gjøre en ny installasjon av windows server, og skape ett nettverk som kommuniserer med klient pc, der jeg har ett domene med brukere som er i flere grupper med ulike tilganger.

SERVER01 skal opprette ett domene, og være en fildeler for client01, domenekontroller.

Jeg skal melde client01 inn i domenet, og derifra skal client01 ha muligheten til å logge på profiler laget fra server01.

Avdelingene Support og Administrasjon skal ha forskjellige brukere, som jeg kan logge på via client01.

## Plantegning

### Navn på server:
**SERVER01**

### Server IP:
**192.168.1.10/24**

### Navn på klient:
**client01**
### Domene:
**ONETT.LOCAL**

### DNS: 
**192.168.1.10**

### Gateway:
**192.168.1.1**

# Installering av Windows Server

Jeg startet prosjektet med å lagre de gamle filene fra felles mappen på klient, og innstillingene jeg hadde satt som senere referanse.

Jeg brukte en minnebrikke som installasjonsmedium, og bootet via BIOS på denne, dette satt igang installasjonen av Windows Server 2025

Jeg fulgte installasjonen, og når dette var gjort så endret jeg navnet på LAB-pcen til SERVER01.

Først så lastet jeg ned AD DNS, og videre så lastet jeg ned DNS fra server.

![alt text](<BILDE AV INSTALLASJON AV DNS OG DOMENEKONTROLLER.PNG>)

Under installasjonen var det meste konfigurert allerede, og jeg trykket stort sett på next. Når jeg kom navn på domenet så brukte jeg navnet:

ONETT.LOCAL


## Kontroll av tjenester

Jeg kjørte kommandoene som stod i oppgaven for å kontrollere at tjenestene fungerte som de skulle. 

### Get-Service DNS:
![alt text](GETSERVICEDNS.PNG)

Her ser vi at DNS server kjører.

### nslookup onett.local:
![alt text](NSLOOKUPONETT.PNG)

Her ser vi at **ONETT.LOCAL** er koblet til server IPen

### nslookup server01
![alt text](image-1.png)

Her ser vi navnet på server, domenet og ipen.

Jeg kjørte videre 

Get-ADDomain

Get-ADForest

(Get-ADDomain).DNSRoot

(Get-ADDomain).DistinguishedName

disse funket.

Jeg sjekket også med kommandoene på klienten for å se om denne kunne nå domenet før jeg koblet klienten til domenet.

### Get-ADComputer CLIENT01:

### Get-ADComputer CLIENT01 -Properties DistinguishedName:

# OU og Grupper

Etter at jeg hadde laget domenet så skulle jeg, lage OU struktuer.
Jeg fulgte oppgaven og laget strukturen som så slik ut.

*I tillegg så lagde jeg også en HR avdeling.*

![alt text](<OU Mapper.PNG>)

Videre så laget jeg grupper for OU avdelingene.

![alt text](image-2.png)

# Deling av filmape og domain local group

Når jeg var ferdig med oppsett av OU så skulle jeg dele filmappe, og ved å bruke AGDLP prinsippet dele en filmappe for en avdeling.

*Jeg benyttet meg bare av avdelingene som stod i oppgaven på denne delen.*

Jeg opprettet to domenelokale ressurgrupper:

![alt text](image.png)

Jeg knyttet disse til de globale gruppene GG-Administrasjon og GG-Support.


Slik så AD for Onett når jeg hadde lagt til brukerne og gruppene:

![alt text](<AD HIERARKI.PNG>)

Jeg lagde en mappe kalt "Felles" på skrivebordet til server01

Denne delte jeg med de to domenelokale ressugruppene jeg lagde tidligere:

![alt text](<Fellesmappe og permissions.PNG>)

*Her ser vi at bare admin, administrasjon og support har tilgang til "Felles" mappen*

![alt text](brukersomskalhatilgang.png)

*Bruker fra gruppen administrasjon får tilgang til felles mappen*

![alt text](brukerikketilgang.png)

*Bruker fra HR har ikke fått tilgang til mappen felles , og siden jeg ikke har gitt read tilgang så er heller ikke mappen synlig.*


