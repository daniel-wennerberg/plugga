# Plugga

Flashcards för alla ämnen i grundskolan åk 7–9 (och religionskunskap åk 6), kopplade till läroplanen Lgr22.
Frågorna ligger i samma SQLite-databas som läroplanen (`laroplan/laroplan.db`) och administreras i ett webbgränssnitt.

Fristående från kemiappen *Kolets kemi* (eget repo `kolets-kemi`). Inga filer, ingen databas och ingen localStorage-nyckel delas (`plugga-v1` här, `kolets-kemi-v1` där).

## Två sätt att använda appen

| | Adress | Innehåll |
|---|---|---|
| **Online** (GitHub Pages) | https://daniel-wennerberg.github.io/plugga/ | flashcards och läroplan, ingen admin. Uppdateras när man bygger om och pushar. |
| **Lokalt** | http://localhost:8090/ och http://localhost:8090/admin | allt, inklusive admin för att skriva och ändra frågor |

```sh
cd ~/claude/leon/plugga
python3 server.py                 # lokalt, med admin
python3 server.py --bygg-sida     # bygg om docs/ från databasen
git add -A && git commit -m "Nya frågor" && git push   # publicera
```

Lokalt fungerar flashcards även från mobil/surfplatta på samma nätverk: `http://<datorns-ip>:8090/`. Ändringar (skapa, ändra, ta bort, importera) tillåts bara från datorn där servern körs.

Markeringar (röd/gul/grön), ignorerade kort och bästa förhör sparas i webbläsarens localStorage, separat per webbläsare och adress.

## Funktioner (samma som i Kolets kemi)

- **Start** – sammanställning per ämne och tema med staplar, provområdets beskrivning, förhör på röda/gula kort per tema, ämne eller allt.
- **Flashcards** – filter på nivå, samling, tema och färg; pluppar under kortet (en per kort, klicka för att hoppa); ignorera kort; inställningar (visa ignorerade, blanda, rensa färger, ta tillbaka ignorerade). Tangenter: mellanslag, ← →, 1 2 3, 0, I.
- **Förenklade eller utförliga svar** – frågor kan ha ett kort svar (`svar_kort`) utöver det vanliga. Välj *Svar: Förenklade/Utförliga* i flashcards eller förhör (förenklade är förvalt); på varje kort kan man också visa den andra varianten. Valet syns bara i ämnen där minst en fråga har ett förenklat svar (just nu Historia). Fältet *Förenklat svar* finns i admin.
- **Läs mer** – frågor kan kopplas till avsnitt ur läsmaterialet (t.ex. lärarens häfte). Knappen *Läs mer* (tangent L) på kortets baksida och i förhöret öppnar avsnitten, med *Visa allt material* för hela materialet. Kopplingen görs i admin (frågeeditorn) och materialet läggs in med import (fältet `material`). Fliken **Läs mer** visar allt material för ämnet, grupperat efter `grupp`, med innehållsförteckning och *Förhör på frågorna* per avsnitt. Texten får innehålla tabeller (`<table>`), t.ex. jämförelserna i `seed/religion-ak6-jamforelser.json`.
- **Förhör** – välj ämne, teman, nivå och vilka kort; visa svaret och bedöm dig själv, bedömningen blir kortets färg.
- **Tidslinje** (`tidslinje.html`, länk i menyn och under Historia) – revolutionernas tidslinje med fri panorering och zoom: fyra fält (upplysningen & idéer, amerikanska, franska, industriella), pratbubblor (stora = viktiga händelser, små = mindre), personer med porträtt, perioder som staplar och viktiga årtal markerade. Händelserna ligger i `ITEMS` i filen. Bilderna kommer från Wikimedia Commons (`web/img/tl/`, källor och licenser i `credits.json`, visas under *Bildkällor*).
- **Dela** – resultatlänk (visar färger, röda/gula frågor och bläddringsbara kort för mottagaren) och flyttlänk med QR-kod för att fortsätta på en annan enhet (ersätt eller slå ihop).
  Länken kodar färgerna per ämne utifrån frågornas id i databasen. Bygg om och pusha sidan när frågor lagts till, annars känner den publicerade sidan inte igen dem.

## Innehåll

| Ämne | Fil i `seed/` | Frågor |
|---|---|---|
| Kemi – Kolets kemi | `kemi-kolets-kemi.json` | 189 (80 instuderingsfrågor + 109 ur Stella KEMI 7–9 s. 100–141) |
| Historia – Prov: Revolutioner förändrar världen | `historia-revolutioner.json` | 74 (amerikanska, franska och industriella revolutionen, analysmodell, KEPS, jämförelser) |
| Historia – Historia - Revolution (Bok) | `historia-revolutioner-bok.json` | 49 (samma frågor som provområdet med svar ur läroboken SOL NOVA Historia s. 20–62; industriella revolutionen saknas i bokutdraget) |
| Religionskunskap åk 6 – Prov: Världsreligionerna (häftet) | `religion-ak6.json` | 71 (64 ur lärarens häfte (även som läsmaterial, 23 avsnitt) om kristendom, judendom, islam, hinduism och buddhism, foton i `ämnen/religion/åk6/`; 7 extra om läroplanen åk 4–6) |

Läs in en fil: `python3 server.py --import seed/<fil>.json` (dubbletter hoppas över).

Nivåerna E/C/A är satta efter frågans formulering och **inte granskade** – filtrera på ”Ej granskade” i admin och bocka i *Granskad* när en fråga är kontrollerad.

## Admin

- **Frågor** – lista med sökning och filter (nivå, tema, samling, granskad, läroplanspunkt, dold). Klicka på en fråga för att redigera. Markera flera för att ändra nivå, tema, samling, koppling eller granskning på en gång. `⌘/Ctrl + Enter` sparar.
- **Läroplan & täckning** – ämnets mål, centralt innehåll åk 7–9 med antal frågor per nivå (orange = saknar frågor) och betygskriterierna för E, C och A. Härifrån kan man skriva en ny fråga kopplad direkt till en punkt.
- **Teman & samlingar** – teman är avsnitt inom ämnet (t.ex. *Alkoholer*), samlingar är var frågorna kommer ifrån (t.ex. ett läromedel eller ett prov). Byt namn, ändra ordning, ta bort.
- **Import/export** – JSON-fil per ämne, för säkerhetskopia eller för att dela frågor.

### Nivåer

| Nivå | Betygskriterium (Lgr22) | Typ av fråga |
|---|---|---|
| **E** | grundläggande kunskaper | fakta, begrepp, enkla beskrivningar |
| **C** | goda kunskaper | förklara samband, ”varför”, ”hur fungerar” |
| **A** | mycket goda kunskaper | resonera, jämföra, dra slutsatser, konsekvenser |

### Textformat i frågor och svar

`**fetstil**`, radbrytningar, kemiska formler i klamrar (`{H2O}` → H₂O) och enkel HTML (`<strong>`, `<sub>`, `<ul>`). Allt annat filtreras bort när det visas.

## Databas

`laroplan/laroplan.db` – se `laroplan/README.md`. Tabeller som appen lägger till (läroplanstabellerna byggs om av `laroplan/bygg.py` utan att röra dessa):

| Tabell | Innehåll |
|---|---|
| `fraga` | fråga, svar, `svar_kort` (förenklat svar, valfritt), `niva` (E/C/A), tema, samling, källa, granskad, aktiv (visas i flashcards) |
| `fraga_ci` | koppling fråga ↔ `centralt_innehall.nyckel`, plus texten vid kopplingen så att ändringar från Skolverket upptäcks |
| `tema`, `samling` | per ämne |
| `material`, `fraga_material` | läsmaterial per ämne (rubrik, text, källa, grupp) och koppling fråga ↔ avsnitt, visas under *Läs mer* |

Religionskunskap åk 6 är ett eget ämne med koden `GRGRREL01AK6` (centralt innehåll åk 4–6, betygskriterier åk 6). Det läggs in av `EXTRA` i `laroplan/bygg.py`, och `amne.ci_arskurs`/`kr_arskurs` styr vilken årskurs appen visar.

Frågor kopplas till ämnen via `amne_kod` (t.ex. `GRGRKEM01`) och till läroplanen via den stabila nyckeln `amne_kod:variant:årskurs:ordning`.

## API (lokalt)

`GET /api/amnen` · `GET /api/amne/<kod>` · `GET /api/fragor?amne=<kod>&niva=E,C&tema=<id>&samling=<id>&ci=<nyckel>&q=<sök>` · `GET /api/export?amne=<kod>`
`POST/PUT/DELETE /api/fragor[/<id>]` · `POST /api/fragor/bulk` · `POST/PUT/DELETE /api/teman`, `/api/samlingar`, `/api/material` · `POST /api/import`
(skrivningar kräver headern `X-Plugga: 1` och anrop från samma dator)

Den statiska sidan i `docs/` läser samma data som färdiga filer: `data/amnen.json`, `data/amne/<kod>.json`, `data/fragor/<kod>.json`.
