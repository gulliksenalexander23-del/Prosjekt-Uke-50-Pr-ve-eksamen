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