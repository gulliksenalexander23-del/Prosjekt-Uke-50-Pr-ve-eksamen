## Sjekkpunkt A

SERVER01 har forventet IP adressen 

![alt text](<SERVER01 har forventet IP adresse-1.PNG>)

CLIENT01 har funnet dommenet

![alt text](<A-NETT nslookup på client-pc-1-1.png>)

logget på en domenebruker (emma.hansen) på client01 PC-en og vist GPO-en fra forrie uke som forsatt gjelder.

![alt text](<whoami og gpresult R via emma.hansen-1.png>)

gruppebasert tiltilgang funger forsatt via (emma.hansen)

![alt text](<tilgang til filmappen via emma.hansen-1.png>)

## Sjekkpunkt B

![alt text](<ER-diagram i dbdiagram 01-1.png>)

![alt text](<øvre syntaxt er-diram-1.png>)
![alt text](<nedre syntaxt for er-diagram-1.png>)

### Forklaring av datamodellen

Modellen består av tre entiteter: Kunde, Ansatt og Supportsak, og har to relasjoner mellom dem.

### Hvilken relasjon er viktigst i modellen, og hvorfor?
Den viktigste relasjonen er mellom Kunde og Supportsak.

Dette er fordi en supportsak må være knyttet til en kunde. Ved hjelp av kunde_id kan vi se hvilken kunde som har opprettet en supportsak. Dette gjør det enklere å holde oversikt over hvilke saker hver kunde har meldt inn. 

### Hvilke felt er personopplysninger?
Følgende felt inneholder personopplysninger:

navn i Kunde – identifiserer kunden.

epost i Kunde – kan brukes til å identifisere og kontakte kunden.

telefon i Kunde – personens telefonnummer.

navn i Ansatt – identifiserer den ansatte.

epost i Ansatt – kan brukes til å identifisere og kontakte den ansatte.

kunde_id og ansatt_id kan også regnes som personopplysninger dersom de kan knyttes til bestemte personer.

### Hvilken opplysning ville du bevisst ikke laget?
Jeg ville bevisst unngått å lagre fødselsnummer i modellen.

Grunnen er at fødselsnummer er en sensitiv og beskyttelsesverdig personopplysning. Det er ikke nødvendig for å håndtere supportsaker, og derfor bør vi ikke samle inn mer personinformasjon enn det vi trenger.

Konklusjon: Modellen gjør det mulig å koble kunder og ansatte til supportsaker, samtidig som vi bør begrense lagringen av personopplysninger til det som er nødvendig.

## Skjekkpunkt C
 Startet med å instalere iis på SERVER01. Detter laget jeg enkel index.html fil for å kunne publiser den på nettsiden.

![alt text](<test localhost nettside.PNG>)
![alt text](<test på klient pc for nettside .png>)

## Sjekkpunkt D Bygge Database fra ditt egenet ER-diagram
```sql
CREATE DATABASE FjordTekDB; 
GO 
USE FjordTekDB; 
GO F5 
```
det er for å kunne starte opp en ny database i ssms.

jeg begynnte med og ekporte er-diagrammet til en sql fil som deretter til ssms.
```sql
CREATE TABLE [Kunde] (
  [kunde_id] int PRIMARY KEY IDENTITY(1, 1),
  [navn] varchar(100) NOT NULL,
  [epost] varchar(150),
  [telefon] varchar(20)
)
GO

CREATE TABLE [Ansatt] (
  [ansatt_id] int PRIMARY KEY IDENTITY(1, 1),
  [navn] varchar(100) NOT NULL,
  [avdeling] varchar(100),
  [epost] varchar(150)
)
GO

CREATE TABLE [Supportsak] (
  [sak_id] int PRIMARY KEY IDENTITY(1, 1),
  [tittel] varchar(150) NOT NULL,
  [beskrivelse] text,
  [status] varchar(30) NOT NULL,
  [opprettelsesdato] datetime NOT NULL,
  [kunde_id] int NOT NULL,
  [ansatt_id] int NOT NULL
)
GO

ALTER TABLE [Supportsak] ADD FOREIGN KEY ([kunde_id]) REFERENCES [Kunde] ([kunde_id])
GO

ALTER TABLE [Supportsak] ADD FOREIGN KEY ([ansatt_id]) REFERENCES [Ansatt] ([ansatt_id])
GO

```
brukte INSERT INTRO for å legge inn nye rader i tabllen. Deretter kunder med navn,epost og telefon som blir fylt ut i kolonnene. VALUES inneholder informasjonen som legges inn. SELECT henter ut dataen, * tar med alle kolonnene og FROM forteller hvliken tabell dataene skal hentes fra.

![alt text](<sql kunde test data.PNG>)
![alt text](<sql kunde test select leser data.PNG>)

Her legger jeg inn fire ansatte med navn, avdeling og e-postadresse.
![alt text](<sql ansatt test data.PNG>)
![alt text](<sql ansatt test select leser data.PNG>)

USE [FjordTekDB] velger databasen som SQL-koden skal kjøres i.
 GO markerer slutten på en SQL-batch og forteller SQL Server at kommandoene skal utføres.
INSERT INTO [dbo].[Supportsak] brukes for å sette inn nye rader i tabellen Supportsak.
 Kolonnenavnene i parentes angir hvilke kolonner som skal fylles med data.

VALUES angir hvilke verdier som skal settes inn i de ulike kolonnene.
Hvert sett med parenteser under VALUES representerer én ny supportsak.
Komma brukes til å skille mellom verdiene og de ulike supportsakene.
Tekstverdier skrives innenfor enkle anførselstegn, mens tallverdier skrives uten anførselstegn.

 SELECT * FROM [dbo].[Supportsak] henter alle kolonnene og radene fra Supportsak-tabellen.
Resultatet viser at fire supportsaker er lagt inn med forskjellige titler, beskrivelser, statuser, datoer, kunde-ID-er og ansatt-ID-er.

![alt text](<sql supportsak test data 1.PNG>)
![alt text](<sql supportsak test data 2.PNG>)
![alt text](<sql supportsak test select leser data.PNG>)

 INNER JOIN henter informasjon fra tre forskjellige tabeller og sette informasjonen sammen i én resultat-tabell. I stedet for å hente informasjon om supportsaker, kunder og ansatte hver for seg, bruker vi INNER JOIN til å koble dem sammen slik at vi får en samlet oversikt. Dette gjør det enklere å se hvilken kunde som har meldt inn en supportsak, hva problemet gjelder, hvilken status saken har, og hvilken ansatt som er knyttet til saken

![alt text](<steg 4 relasjon i er-diagram.PNG>)

### Hvilke tabller som kobles sammen?

SupportSak (s) inneholder informasjon om supportsaker.

Kunde (k)  inneholder informasjon om kundene.

Ansatt (a)  inneholder informasjon om ansatte.

### Hvilken primærnøkkel som brukes? 
SupportSak: sak_id

Kunde: kunde_id

Ansatt: ansatt_id

### Hvilken fremmednøkkel som brukes?
tabell: SupportSak - fremmednøkkel: kunde_id kobles til Kunde.kunde_id

tabell: SupportSak - fremmednøkkel: ansatt_id kobles til Ansatt.ansatt_id

### Hvorfor disse feltene kan kobles sammen?
Disse feltene kan kobles sammen fordi de har en relasjon mellom tabellene, gjennom primærnøkler (PK) og fremmednøkler (FK).

### Hvorfor kan de kobles sammen?
```sql
INNER JOIN Kunde k ON s.kunde_id = k.kunde_id

INNER JOIN Ansatt a ON s.ansatt_id = a.ansatt_id

```
### Første join
```sql
s.kunde_id = k.kunde_id
```
kunde_id fra tabellen SupportSak

kunde_id fra tabellen Kunde

De har samme ID, og derfor vet databasen hvilken kunde som eier supportsaken.

### Andre join
```sql
s.ansatt_id = a.ansatt_id
```
ansatt_id fra tabellen SupportSak

ansatt_id fra tabellen Ansatt

Da finner databasen hvilken ansatt som er knyttet til supportsaken.

### Hvordan henger de sammen?
![alt text](<hvordan de henger sammen .png>)

PK (Primary Key) = primærnøkkel, en unik ID i tabellen.

FK (Foreign Key) = fremmednøkkel, en ID som peker til en annen tabell.
