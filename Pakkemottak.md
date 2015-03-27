Boten har også muligheter for å registrere, liste opp og markere pakker som
hentet.

All håndtering av pakker skjer med kommandoen `pakke` og krever at du er enten
user eller op.

## Ny pakke

Registrer nye innkommende pakker med kommandoen:

```
pakke ny --recipient mottaker --sender avsender --email kontaktepost --enummer E1234 --notes "Eventuelle notater."
OK, package registered with id <xx> and e-mail sent to <email>.
```

Det er bare `recipient`, `sender` og `email` som er obligatoriske. E-nummer og
notater er valgfritt.

Pass på at informasjonen er korrekt fordi denne kommandoen sender ut e-post.

## Liste opp pakker

List opp alle uhentede pakker med kommandoen `pakke uhentede`.

List opp de 10 nyeste pakkene med `pakke siste`.

## Hent pakke

Når en pakke registreres som ny får den tildelt et tall, en id. Denne sendes til
mottaker på epost og mottaker blir spurt om å oppgi den koden. Hent så pakken på
følgende måte:

```
pakke hent --id id --picker "Personen som plukker opp pakken"
OK, pakke med id id registrert som hentet av Personen som plukker opp pakken.
```

Denne kommandoen sender ut en kvitteringsepost til mottaker om at pakken er
hentet.

## Se detaljer om pakken

Bruk kommandoen `pakke show --id id` for å vise informasjon om en pakke. Denne
printer ut en statusmelding:

```
            Recipient:            Benedicte
               Sender:            Benedicte
             E-nummer:                E1234
                Email:            b@brkn.io
                   Id:                   11
                Notes:                     
           Date added:  2015-03-27 10:35:57
               Hentet:                    1
            Hentet av:            Benedicte
           Hentet når:  2015-03-27 10:40:37
        Registrert av: benedebr@chat.uio.no
 Registrert hentet av: benedebr@chat.uio.no
```
