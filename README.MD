# Prosjekt Server

I dette prosjektet så skulle jeg gjøre en ny installasjon av windows server, og skape ett nettverk som kommuniserer med klient pc, der jeg har ett domene med brukere som er i flere grupper med ulike tilganger.

<!-- Du skal kunne forklare hva SERVER01 skal levere til CLIENT01 og hvilken adresse CLIENT01 skal bruke som DNS. -->

SERVER01 skal opprette et domene, og være en fildeler for client01, og domenekontroller.

Jeg skal melde client01 inn i domenet, og derifra skal client01 ha muligheten til å logge på profiler laget fra server01.

Avdelingene Support og Administrasjon skal ha forskjellige brukere, som jeg kan logge på via client01, og disse skal adminstreres via en GPO.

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

![alt text](image-13.png)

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

### Get-ADDomain

![alt text](getaddoman.PNG)

*Her ser vi informasjon om active directory domenet*


### Get-ADForest
![alt text](Getadforest.PNG)

*Her ser vi informasjon om active directory forest*

### (Get-ADDomain).DNSRoot
![alt text](ad.dns.PNG)

*Gir domenenavnet*

### (Get-ADDomain).DistinguishedName
![alt text](addisting.PNG)

*Her ser vi distinguished name for active directory domenet*

Jeg sjekket også med kommandoene på klienten for å se om denne kunne nå domenet før jeg koblet klienten til domenet.

### Get-ADComputer CLIENT01:

![alt text](<getadcomputer client01.PNG>)

*Her ser vi informasjon om hvordan klienten er ført i domenet*

### Get-ADComputer CLIENT01 -Properties DistinguishedName:

![alt text](getadcompdisting.PNG)

*Viser det samme som over*

# OU og Grupper

Etter at jeg hadde laget domenet så skulle jeg, lage OU struktuer.
Jeg fulgte oppgaven og laget strukturen som så slik ut.

*I tillegg så lagde jeg også en HR avdeling.*

![alt text](<OU Mapper.PNG>)

Videre så laget jeg globale grupper for OU avdelingene.

![alt text](image-2.png)

Forskjellen mellom OU og Grupper er at OUen har brukere i seg, og en gruppe kan ha flere OUer som er medlem.


# Deling av filmappe og domain local group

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


domenebruker → GG → DL → rettighet → delt mappe

Domenebruker er medlem av en OU. OUen er videre en medlem av en global group. Denne global groupen er medlem av en domainlocal group som har Read/write tilgang til den delte mappen.

# Administrasjon med Group Policy
Etter at jeg delte mappen med brukerene så skulle jeg nå lage en group policy.

Jeg startet med å lage en OU felles for alle avdelingene, og jeg linket så videre GPO-en til alle avdelingene.

**Resultatet så slik ut:**

![alt text](<GPO FELLES.PNG>)

Med denne GPO-en skulle jeg endre skjermbilde for alle i domenet, dette skjermbildet skulle vise domenenavnet.

Jeg laget en ny mappe for skjermbilder på server pcen, jeg lagret skjermbildet her, og refererte til adressen på GPO

![alt text](gpo.felless.onettbildeinstilling.PNG)

*Her ser vi GPO, jeg har satt, og adressen til skjermbilde. Som de andre mappene så lagrer jeg mappene på desktop for å gjøre det enklest mulig for meg, imens jeg jobber med prosjektet.*

Når jeg skulle teste på en domenebruker så funket ikke dette, jeg måtte derfor feilsøke, jeg begynte med å se på permissions.

Jeg hadde lagt til read tilgang for everyone på desktop mappen, som denne nye mappen så ut til å arve, men dette gjorde det bare mulig å se mappene ikke innholdet.

Jeg fulgte derfor samme prinsippet som tidligere hvor jeg lagde en domain local group for hver avdeling, jeg lagde en gruppe kalt:
DL-SKJERMBILDE-R 

Denne linket jeg så på hver av avdelingene, som var GG-HR, GG-SUPPORT og GG-Administrasjon.

![alt text](gruppermeddl.PNG)

*Slik så gruppe OU-en ut*

Jeg delte så mappen onett skjermbilde mappen fra desktop med "DL-SKJERMBILDE-R"

Når dette var gjort så sjekket jeg om det nå funket, jeg logget på en domene bruker og dette ble resultatet:

![alt text](DomeneBakgrunnSattMedGpo.png)

*Bakgrunnsbildet jeg hadde satt som en GPO, ble brukt som skjermbilde på brukerne i domenet.*

Videre så jeg på domenets passord og kontolåsepolicy, admin kontoen jeg brukte hadde ikke mulighet til å trykke edit på "default domain policy", jeg fant ut at jeg måtte gjøre admin kontoen på server01 medlem av gruppen "Group Policy Creator Owners", dette ga meg muligheten til å endre Default domain policy


![alt text](passordogkontolåsepolicy.PNG)

*Jeg var fornøyd med innstillingene som var valgt, men her kunne jeg se reglene for passordene, og påloggingsforsøkene*

![alt text](<medlemskap domainadmins.PNG>)

*Her ser vi medlemene av Domain Admins, jeg la til admin kontoen som server01 bruker under feilsøkingen av default domain policy edit*


# Logging

Nå skulle jeg overvåke innloggingshendelser med event viewer.

Jeg logget inn på en konto på domenet:

![alt text](<LOGON SUCCESS.PNG>)

*Her ser vi at brukeren Aksel Haug logget seg på klokka 13:33*

![alt text](<LOGOFF SUCESS.PNG>)

*Her ser vi samme bruker når han logget ut klokka 13:36*
## Sikkerhetskontroll
**Kontroller medlemskap i priviligerte grupper:**

![alt text](image-14.png)

*Her ser vi at admin og administrator har medlemskap i den priligerte gruppen Domain Admins*

**Kontroll av unødvendige eller gamle testkontoer:**

Har ingen unødvendige eller gamle testkontoer.

**Kontroll av Passord-/kontoåsepolicy:**

![alt text](image-3.png)

Kontroller firewall profil:

![alt text](firewallprofil.PNG)

At vanlige brukere ikke er lokale administrator på client01:

![alt text](LOKALadminikke.png)

*Som vi ser på bildet så er ikke lokalbruker medlem av Administrator gruppe*

## Kontrollert Feil
Jeg forsøkte å gjøre en kontrollert feil
Det første jeg gjorde var å endre DNS på klient pcen, slik som DNS-en er nå så har klient pc-en disse dns konfigurasjonene:

![alt text](image-4.png)

*Her har jeg server01 sin ipv4 adresse som preferred, og ruteren sin gateway som alternative*

Planen var å endre DNS først på alternative, og så alternative for å se hva som skjer, når jeg så prøver å kommunisere med server01.

Det første jeg gjorde var å fjerne alternative DNS, og ha den blank.

Jeg laget videre ett tekst dokument i den delte filmappen for å se om dette ble vist på klient pcen, det gjorde det så server01, og klient kommuniserte med hverandre, min hypotese er at alternativ DNS er en redundans, i tilfelle det er problemer med å nå server DNS.

For å se hva som skjer når klient ikke kan nå primary DNS, så byttet jeg tilbake til samme alternative IP som på bildet, men fjernet preferred.

Med bare gateway som DNS, så la jeg merke til at jeg fortsatt har internett. Jeg hadde også tilgang til server01 filmappe.

Min hypotese er at ideelt sett så bør DNS være server sin ipv4 fordi dette gir en mer direkte forindelse, hvis DNS er ruteren sin gateway så er det mulig at det blir en tregere forbindelse, da forbindelsen må gå gjennom flere steg for å nå så server, det virker ikke som dette har noe å si for min kontakt med labpc derimot.

Siden begge av disse testene fungerte, så prøvde jeg nå å endre DNS til 192.168.1.100 
dette er IPen til klienten.

Jeg testet først internett, dette funket ikke, videre så testet jeg server kontakt, dette funket heller ikke.
Jeg tenkte at dette ikke ville fungere siden klienten ikke er en DNS server, som server01. Som vil si at det ikke er noen dns oppslag som blir gjort, når jeg bruker klienten sin IP.

Løsningen er derfor å benytte seg av server IP, og beholde ruteren sin gateway som en fallback.

Etter at jeg byttet tilbake til den gamle DNSen så fikk jeg ikke tilgang til den delte filmappen, jeg løste dette ved å logge meg inn og ut, da jeg hadde mistanke om at noe i denne forbindelsen trengte en reset.

Når jeg så logget meg på igjen fikk jeg tilbake tilgangen til den filmappen.

**Løsningen var da:**

1. bytte tilbake til gammel DNS konfigurasjon(serverip, ruter gateway)
2. Logge ut og inn (Sikkert mulig, å resete uten å gjøre dette)



# Kontrollert restart helsesjekk

Nå skulle jeg restarte server miløet, jeg gjorde en helsesjekk.

## Status før restart

### DNS:

![alt text](image-5.png)

*DNS fungerer*

### Domenepålogging og GPO:

![alt text](loggerinn.png)

*Domenepålogging fungerte, og GPOen fungerte ved at den satte bakgunnsbildet på kontoen i domenet.*

### Filressurs:

![alt text](image-6.png)

*Jeg lagde et dokument på filmappen fra server, og kan se og åpne filen fra klient så denne tjenesten fungerte.*

## Status etter restart

### Server IP:

![alt text](serveripconf.PNG)

*Server IP er den samme som ble satt tidligere*

### DNS tjeneste:

![alt text](DNSSERVICE.PNG)

*DNS tjeneste kjører*

### Active Directory tjeneste:

![alt text](ADHEALTHCHECK.PNG)

*Active directory tjenesten kjører som forventet*

### DNS oppslag fra klient:

![alt text](image-7.png)

*Fra klient så får jeg ett oppslag*

### domenepålogging og GPO resultat:
![alt text](<gpresult domenepålogging.png>)
*Her ser vi at GPOen som ble satt før oppstart fungerer, jeg kan også bekrefte visuelt at bakgrunnsbildet har blitt endret*

### filressurs

![alt text](image-8.png)

*Jeg får tilgang til filene delt i felles mappen på både klient og server.*


# Konklusjon og sluttkontroll
Alt i alt så har målet med server blitt fullført som vi ser nedenfor.

## Server01 har stabil nettverkskonfigurasjon.

![alt text](nettverkkonfigurasjon.PNG)

*Nettverkskonfigurasjonen, er stabil.
ServerIP er statisk.*


## AD DS og DNS fungerer.

[Som sett på status etter restart så fungerer dette.](#active-directory-tjeneste)

## Client01 er domenemedlem og kan finne domenet via DNS.

![alt text](image-9.png)
*Domenemedlem*

![alt text](image-12.png)

*Domenet via DNS*

## OU-er, brukere og globle grupper er ryddig organisert.

![alt text](ryddigorganisertougrupper.PNG)

*Det er oversiktig å orientere seg rundt OU-ene, og de globale gruppene er lette å koble til riktig OU*

## Filtilgang styres gjennom GG og DL grupper

Dette ser vi underveis i oppgaven som [her](#deling-av-filmappe-og-domain-local-group)

## Positiv og negativ tilgangstest er gjennomført

Jeg har testet felles mappen, på en konto som har tilgang og ikke tilgang.

## Minst en GPO er verifisert på client01

[Jeg har fått verifisert GPO, underveis i oppgaven.](#domenepålogging-og-gpo-resultat)

## En enkel sikkerhets- og loggkontroll er gjennomført.

[Sikkerhetskontroll](#sikkerhetskontroll), [Loggkontroll](#logging)

## Feil feilsøkt systematisk

Jeg har testet ulike innstillinger på klienten sine DNS innstillinger, i oppgaven på delen om [Kontrollert Feil](#kontrollert-feil).

## Miljøet fungerer etter restart.

[Miljøet er testet etter restart](#status-etter-restart)

