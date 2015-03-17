Houston-boten har en database som brukes for registrering av antall besøkende på
KOH samt noen verktøy relatert til denne.

For hver dag skal du sende en privat melding til boten. Sjekk hvem det er som
til stadighet poster i førstelinjerommet hvis du er usikker på brukernavn.

Husk at du må legge til boten i kontaktlisten din for at den skal svare deg.

## Registrering av antall besøkende

For å registrere hvor mange som har vært innom i dag sender du følgende i
meldingen.

```
kohbesok register antallbesøkende
```

Der du erstatter ``antallbesøkende'' en integer som er hvor mange som har vært
innom. Hvis ting ble registrert riktig vil du få tilbake meldingen:

```
OK, registered antallbesøkende for dato.
```

Hvis du ikke får noen beskjed tilbake, fjern boten fra vennelista di og legg den
til på nytt.

Det er også mulig å registrere for andre datoer enn i dag. Da legger du til
`--date` argumentet:

```
kohbesok register antall --date YYYY-mm-dd
```

Du skal da få ut en lignende OK-beskjed som over hvis alt gikk bra.

## Få data tilsendt som csv

Hvis du oppgir en periode av datoer og en epostadresse kan du få tilsendt
KOH-besøkende-datane som en mellomromsseparert fil. Skriv følgende beskjed til
boten:

```
exportkoh YYYY-mm-dd YYYY-mm-dd minepost@epost.com
```

Første argument er fra-dato, andre er til-dato og tredje er eposten du vil ha
det tilsendt til.

## Endre på innlegg

*Dette er kun for ops, du må få tilgang til disse kommandoene.*

Du kan redigere innlegg ved å skrive:

```
kohbesok edit nytt-tall --date YYYY-mm-dd
```

Det du da oppgir som nytt tall vil være det som lagres og du skal få en beskjed:

```
OK, updated data for YYYY-mm-dd. Changed gammelt-tall to nytt-tall.
```

**Merk at hvis du ikke oppgir `--date` til en dato vil dagens dato bli tatt
automatisk.**

## Se på de siste tallene

Du kan liste opp besøkstallene for de siste 10 dagene med kommandoen:

```
listkoh
```
