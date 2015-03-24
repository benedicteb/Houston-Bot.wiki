# Brukeradministrasjon

For å registere KOH-data og bestille kopier per epost typisk ting veldig
relatert til Houston, så må du være registrert som en bruker av boten.

Boten har to typer brukere:

1. ops - De kan administrere boten og gjøre alt.
2. brukere - De kan registrere data og bestille kopier. I hovedsak legge til
   data men ikke endre på den.
3. En superbruker - når boten startes blir det spurt etter en superbruker. Dette
   er da den eneste brukeren som kan legge inn den første op'en hvis databasen
   er tom - boten startes fra scratch. Senere vil denne brukeren ha alle
   rettigheter.

Resten av dette dokumentet beskriver hvordan de som er satt som op kan
administrere brukere.

Alle brukeradministrasjon gjøres gjennom kommandoen `useradmin`.

## List opp brukere

List opp alle ops og brukere med

```
useradmin list
```

## Legg til brukere

Legg til en bruker med

```
useradmin user --jid brukernavn@domene.no
```

F.eks for bruker `olanordmann`

```
useradmin user --jid olanordmann@chat.uio.no
OK, made olanordmann@chat.uio.no a user.
```

## Legge til ops

På samme måte som for brukere

```
useradmin op --jid olanordmann@chat.uio.no
OK, made olanordmann@chat.uio.no an op.
```
