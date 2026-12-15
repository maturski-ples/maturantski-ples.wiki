# Specifikacija

Must je obvezno, Should naredimo, če bo čas.

## Prijava dijaka (Must)

- QR koda odpre obrazec
- polja: ime, priimek, email, razred (seznam), število oseb (1-4), prehrana, alergije, opombe
- prehrana: brez posebnosti, vegetarijansko, vegansko, brez glutena, brez laktoze
- alergije in opombe niso obvezne
- preverimo obvezna polja, email in število oseb
- z enim emailom je možna samo ena prijava
- po oddaji se pokaže potrditev s podatki

## Administracija (Must)

- prijava z uporabniškim imenom in geslom (geslo je shranjeno kot hash)
- seznam prijav, filter po razredu, iskanje po imenu ali emailu
- statistika: število prijav in oseb, osebe po razredih, prehrana
- izvoz v CSV

## Administracija (Should)

- urejanje in brisanje prijave
- rok prijave in največje število oseb, potem se obrazec zapre

## Ostalo

- zagon z `docker compose up`
- testi v GitHub Actions
- stran dela na telefonu in računalniku
- gesla niso v repozitoriju (`.env`)

## Česa ne delamo

- potrdila po emailu
- plačevanje
- QR vstopnice
- razpored po mizah
- mobilna aplikacija
- povezava z eAsistentom
