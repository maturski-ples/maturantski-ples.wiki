# Arhitektura

Aplikacija je v Flasku (Python 3.12) in uporablja PostgreSQL 16. Strani so Jinja predloge z Bootstrapom 5, za QR kodo uporabimo knjižnico `qrcode`.

V `docker-compose.yml` so tri storitve: `web` (port 5000), `db` in `adminer` (port 8080) za pregled baze. Podatki baze so v volumnu `pgdata`.

## Strani

| Pot | Opis |
| --- | --- |
| `/` | domača stran |
| `/prijava` | obrazec |
| `/prijava/uspeh` | potrditev |
| `/qr` | QR koda za tiskanje (admin) |
| `/admin/login`, `/admin/logout` | prijava in odjava admina |
| `/admin` | seznam prijav |
| `/admin/statistika` | statistika |
| `/admin/izvoz.csv` | izvoz |
| `/admin/prijava/<id>/uredi` | urejanje |
| `/admin/prijava/<id>/izbrisi` | brisanje |
| `/admin/nastavitve` | rok in največje število oseb |
| `/health` | ali baza dela |

## Podatkovni model (osnutek)

<img width="366" height="372" alt="ER_Maturantski" src="https://github.com/user-attachments/assets/312656c4-8879-44bc-96ae-22e1098a8ed3" />

**prijava**

| Polje | Tip |
| --- | --- |
| id | integer, primarni ključ |
| ime | text |
| priimek | text |
| email | text, unikaten |
| razred | text |
| st_oseb | integer, 1-11 |
| st_vegetarijansko | integer, privzeto 0 |
| st_vegansko | integer, privzeto 0 |
| st_brez_glutena | integer, privzeto 0 |
| st_brez_laktoze | integer, privzeto 0 |
| alergije | text, ni obvezno |
| opombe | text, ni obvezno |
| ustvarjeno | timestamp |

Običajnih menijev ne shranjujemo, to je st_oseb minus posebni obroki.

**admin**: id, uporabnisko_ime (unikatno), geslo_hash

**nastavitve**: id, rok_prijave, max_oseb
