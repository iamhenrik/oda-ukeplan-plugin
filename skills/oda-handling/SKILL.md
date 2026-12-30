---
name: oda-handling
description: >-
  Weekly grocery shopping, first-time setup wizard, and cart management on oda.no
  based on the user's Google Doc database, integrated with Oda's official MCP
  server and the Oda Ukeplan side-pane MCP App. Use when the user asks to set up
  Oda Ukeplan, shop on Oda, open Oda Ukeplan, add dishes or items to the oda.no
  cart, plan weekly groceries, or update their Oda preferences, brands, or dishes.
---

# Oda-handling (Ukeshandel på oda.no)

Denne skill-en styrer både **null-stress førstegangsoppsett** og **ukentlig handling på oda.no** med full kvalitet og minimalt tokenforbruk, integrert med brukerens Google-dokument, Oda MCP og **Oda Ukeplan**-sidepanelet.

## 0. Førstegangsoppsett (automatisk veiviser for nye brukere)

Kjør denne veiviseren automatisk dersom brukeren ber om å sette opp Oda Ukeplan, ELLER dersom brukeren ikke har et konfigurert oppsett ennå:
- Hvis `oda-ukeplan_dashboard` er aktiv: sjekk `get_oda_config` (`configured: false`).
- Hvis `oda-ukeplan_dashboard` **ikke** er aktiv (f.eks. fordi brukeren ikke har Node.js installert): **ingen fare — alt i chatten (Oda MCP + Google Docs + Google Drive) fungerer 100 % uten Node.js!** Sjekk i stedet med `gdrive readonly search --name-contains "Oda Ukeplan & Varedatabase"` om brukeren allerede har laget dokumentet. Hvis ingen treff finnes, kjør veiviseren under.

**Viktig om tone:** Brukere kan være helt uten teknisk bakgrunn. **Ikke** snakk om `.env`, ID-er, Node.js, terminal-kommandoer, JSON eller MCP-teknikaliteter — gjør alt teknisk automatisk i bakgrunnen og hold samtalen enkel, hyggelig og på norsk!

### Steg 0.1 – Sjekk tilkoblinger stille i bakgrunnen
1. Sjekk tilkobling for **Google Docs** (`gdocs`) og **Google Drive** (`gdrive`) via `list_plugin_accounts` (eller ved å teste `gdocs --version` og `gdrive --version`).
   - Hvis **Google Docs** eller **Google Drive**-pluginen ikke er installert ennå, kall `search_marketplace` for dem og vis `<plugin-card>`-kortene så brukeren kan legge dem til med ett klikk, og be dem gi beskjed når de er koblet til.
   - Hvis de er installert men ikke innlogget, be brukeren klikke **Sign in** på kortet og si fra når de er innlogget.
2. Merk også om **Oda MCP**-verktøyene (`oda-ukeplan_oda`) er tilkoblet (Oda-innlogging skjer automatisk via vanlig nettleser-innlogging første gang kurven åpnes, eller via Plugins-menyen).

### Steg 0.2 – Still 3 enkle spørsmål (samlet i én melding)
Spør brukeren kort og hyggelig om:
1. **Husstand & kosthold:** Hvor mange er dere, og er det noen allergier, kostholdsregler (f.eks. vegetar, laktosefri) eller barn/baby?
2. **Ukesbudsjett:** Hva ønsker dere som maks ukesbudsjett på Oda (f.eks. 1 500–2 500 kr)?
3. **Favoritter (valgfritt):** Har dere noen faste favorittmiddager eller merker dere *alltid* vil ha? *(Si gjerne «bruk standardlisten», så lager jeg en god startliste du kan endre når som helst!)*

### Steg 0.3 – Opprett alt automatisk (ingen manuell klipping/liming!)
Når brukeren svarer:
1. Les malen `dist/seed-doc.md` i denne plugin-mappen (relativt til denne `SKILL.md`-filen: `../../dist/seed-doc.md`) og lag en tilpasset Markdown-fil `/tmp/oda-varedatabase-init.md` med brukerens budsjett, kostholdsregler, merker, favorittretter og lunsjliste.
   - Ta **bare** med `## Babyvarer`-seksjonen dersom brukeren oppga at de har baby/bleiebarn.
   - Ta **bare** med `Bakevarer:`-linjen dersom brukeren baker selv.
2. Opprett Google-dokumentet automatisk:
   ```bash
   gdocs mutate import-md /tmp/oda-varedatabase-init.md --title "Oda Ukeplan & Varedatabase" --auto-fit-tables
   ```
   Hent ut `<NY_DOC_ID>` fra svaret.
3. Opprett Google Drive-mappen for ukens oppskrifter automatisk:
   ```bash
   gdrive mutate mkdir "Oda Ukesmenyer"
   ```
   Hent ut `<NY_FOLDER_ID>` fra svaret.
4. Lagre oppsettet automatisk (kun hvis `oda-ukeplan_dashboard` er aktiv):
   - Hvis `save_oda_config` på `oda-ukeplan_dashboard` er tilgjengelig: kall `save_oda_config({ docId: "<NY_DOC_ID>", driveFolderId: "<NY_FOLDER_ID>" })` og deretter `open_oda_ukeplan` (sidepanelet oppdaterer seg direkte uten omstart!).
   - Hvis `oda-ukeplan_dashboard` **ikke** er tilgjengelig (f.eks. mangler Node.js): **ikke prøv å skrive `.env` med makt og ikke vis feilmelding** — dokumentet (*Oda Ukeplan & Varedatabase*) og mappen (*Oda Ukesmenyer*) finnes nå automatisk i Google Drive ved neste økt!
5. Svar brukeren med:
   - Bekreftelse på at alt er klart 🎉
   - Klikkbar lenke til deres nye Google-dokument **Oda Ukeplan & Varedatabase** (forklar at de kan redigere retter/merker der eller bare be deg endre det i chatten)
   - Klikkbar lenke til mappen **Oda Ukesmenyer** (der alle oppskrifter havner automatisk)
   - Spørsmål om de vil planlegge sin første ukeshandel nå med én gang!

---

## 1. Les alltid kildedokumentet først (én gang)

Finn brukerens `<ODA_GDOC_ID>` og `<ODA_DRIVE_FOLDER_ID>` på enkleste tilgjengelige måte:
1. Hvis `get_oda_config` på `oda-ukeplan_dashboard` er tilgjengelig: kall den. Hvis `configured: false`, kjør **Steg 0** først!
2. Hvis `oda-ukeplan_dashboard` **ikke** er aktiv (f.eks. uten Node.js): søk stille i Google Drive med `gdrive readonly search --name-contains "Oda Ukeplan & Varedatabase"` og `gdrive readonly search --name-contains "Oda Ukesmenyer"`. Hvis dokumentet ikke finnes ennå, kjør **Steg 0** først!

Før du gjør endringer i eller legger til varer i handlekurven på `oda.no`, **MÅ** du alltid lese brukerens Google-dokument **Oda Ukeplan & Varedatabase** (`<ODA_GDOC_ID>`):

```bash
gdocs readonly read <ODA_GDOC_ID>
```

- Hent gjeldende **maksbudsjett**, **kostholdsregler**, **prisstrategi**, **varestrategi**, **merke- og varepreferanser**, **retter**, **lunsjliste** og eventuelle **bakevarer / babyvarer** fra dette dokumentet.
- **Ikke ekko dokumentteksten til MCP under oppstart:** Sidepanelet henter dokumentet direkte i Node når `open_oda_ukeplan` kalles til slutt, så du sparer tokens ved å **ikke** sende `docMarkdown` via `sync_oda_doc_snapshot`.
- Dersom Google Docs ikke er tilgjengelig (f.eks. utløpt innlogging), **stopp** og be brukeren koble til Google Docs på nytt i stedet for å gjette.

## 2. Planlegg og dedupliser hele handlelisten før du handler

Før du legger varer i handlekurven skal hele handlelisten være ferdig sammenslått:

- **Middager:** Bruk brukerens/sidepanelets valgte retter (standard vs. vegetarvariant). Dersom ingen spesifikke retter er valgt, vær kreativ og foreslå nye retter som *ikke* står i rettelisten — bland gjerne inn noen retter fra listen, men aldri bare fra listen.
- **Faste kategorier rett fra Google-dokumentet (ingen Oda-liste kreves):** Ta med **lunsj** (og ev. **bakevarer** / **babyvarer** hvis de finnes i dokumentet) i tråd med brukerens eller sidepanelets valg.
- **Basisvarer (sjekk hjemme først):** Varer som matolje, smør, salt, pepper, tørkede urter/krydder, soyasaus og tørrvarer (ris, pasta, mel) legges bare i kurven dersom brukeren/sidepanelet markerer at det er tomt.
- **Gjenbruk ingredienser & lag én kompakt liste:** Slå sammen råvarer på tvers av middager og lunsj (f.eks. én stor pose gulrøtter eller løk) til en ferdig tabell (`søkeord / vare | antall | billigste eller spesifikt merke/størrelse`).

## 3. Handle direkte via Oda MCP (`https://oda.com/mcp`) — anbefalt

Dersom **Oda MCP**-verktøyene er tilgjengelige i økten, bruk dem i stedet for nettleseren (mye raskere, billigere i tokens og 100 % strukturert data):

1. **Sjekk eksisterende handlekurv først (`get_cart`):**
   - Les ut hva som allerede ligger i handlekurven, `total_breakdown` (delsum, rabatter, pant, emballasje, levering) og ev. valgt leveringsvindu. Ikke legg til duplikater av varer som allerede ligger der, med mindre mengden skal økes.
2. **Batch-søk og finn riktige produkter (`product_search`, ev. `similar_and_related_products`):**
   - `product_search` støtter opptil **10 søkestrenger i `queries` per kall** (`size` opptil 20, standard 5) — bruk batching for maksimal fart og lavt tokenforbruk!
   - Velg **billigste alternativ** på lager (*R*, *Prima Lavpris*, *Vår Laveste Pris*, *2. sortering*) som standard.
   - Dersom en vare står under **Merke- og varepreferanser** i Google-dokumentet, velg det spesifikke merket og pakningsstørrelsen.
   - Bruk `similar_and_related_products` hvis en vare er utsolgt eller trenger en billigere erstatning.
3. **Legg alle varer i kurven i batch (`manipulate_cart`):**
   - Send alle nye varer samlet i én (eller få) `manipulate_cart`-`operations`-lister.
   - **Viktig:** `quantity` i `manipulate_cart` er alltid en **relativ endring (delta)**, ikke en absolutt målmengde — bruk derfor `get_cart` først for å unngå dobbeltlegging.
   - `manipulate_cart` returnerer oppdatert handlekurv inkludert `url`-feltet direkte.
4. **Kontroller budsjett og levering (`total_breakdown` + `get_delivery_slots`):**
   - Kontroller oppdatert totalpris inkl. gebyrer/pant/emballasje/levering mot ukesbudsjettet, og sjekk gjerne billigste/beste leveringsvindu via `get_delivery_slots` (ikke book tid uten at brukeren ber om det).
   - Del `url`-feltet fra `get_cart` / `manipulate_cart` (eller `https://oda.no/no/cart/`) som en klikkbar lenke slik at brukeren kan sjekke og betale manuelt.

*(Nyttige ekstra MCP-verktøy: `get_orders` / `get_order` for ekte kjøpshistorikk, `likely_to_buy` / `unique_for_you` for faste favoritter, `order_tracking` for aktive leveranser, `recipe_search` / `get_liked_recipes` for inspirasjon, og `get_product_lists` / `create_product_list` hvis brukeren vil lagre lister på oda.no.)*

## 3b. Fallback: `browser` (`Model: "flash"`) hvis Oda MCP ikke er tilkoblet

Hvis Oda MCP mangler eller ikke er innlogget (OAuth), bruk `invoke_subagent` med `TypeName: "browser"` og `Model: "flash"`. Send hele varelisten og disse reglene:

1. Åpne `https://oda.no/no/cart/`. Hvis brukeren må logge inn først, **stopp umiddelbart** og be brukeren logge inn manuelt (gjenoppta samme `browser`-subagent etterpå). Les ut eksisterende kurv for å unngå duplikater.
2. Jobb i **batch-steg på 8–12 varer** om gangen. Velg billigste alternativ eller spesifikt merke fra Google-dokumentet. Klikk `+` direkte på søkeresultatkort når navn/vekt/pris er tydelig; åpne kun `/no/products/...` ved tvetydighet.
3. Gå til `https://oda.no/no/cart/` til slutt, kontroller totalsummen mot budsjettet, og **la fanen stå åpen** (ikke avslutt `browser`-subagenten).

## 4. Viktig sikkerhetsregel – aldri gjennomfør kjøp

- **Legg kun varer i handlekurven.**
- **Aldri** klikk gjennom til betaling, bekreft bestilling eller gjennomfør kjøp uten eksplisitt manuell godkjenning fra brukeren.

## 5. Lag ukens oppskrifter (Google Docs + valgfri HTML) & oppdater sidepanelet

Etter gjennomført ukeshandel lager du oppskriftsoversikten for rettene som faktisk ble handlet inn:

- **Google-dokument (OBLIGATORISK — for mobil/Docs-appen):**
  - Hver eneste gang en ukesmeny blir lagt til i handlekurven på `oda.no`, **MÅ** du opprette et nytt Google-dokument for ukens oppskrifter (`Oda Ukesmeny & Oppskrifter — Uke WW, YYYY`).
  - Skriv en kompakt Markdown-fil (f.eks. `/tmp/oda-uke-WW.md`) og opprett dokumentet via `gdocs mutate import-md /tmp/oda-uke-WW.md --title "Oda Ukesmeny & Oppskrifter — Uke WW, YYYY" --auto-fit-tables` med rekkefølge etter holdbarhet, ingredienser, fremgangsmåte og lunsj/rester.
  - Flytt deretter det nye dokumentet inn i Google Drive-mappen **Oda Ukesmenyer** (`<ODA_DRIVE_FOLDER_ID>`) via `gdrive mutate mv <DOC_ID> <ODA_DRIVE_FOLDER_ID>` (hvis `ODA_DRIVE_FOLDER_ID` er satt i `.env`).
  - Husk å ta med lenken til det nye dokumentet både i oppsummeringen og i `runSummary.recipeDocUrl`.
- **Lokal HTML-fil (kun hvis `ODA_WORKSPACE_DIR` er satt i `.env`):**
  - Hvis `ODA_WORKSPACE_DIR` er satt og `<ODA_WORKSPACE_DIR>/oppskrifter/_template.html` finnes: les kun den kompakte malen `_template.html` (den lenker inn delt `recipe.css` og `recipe.js` — **ikke** kopier inn inline `<style>`/`<script>` og **ikke** les eldre `YYYY-uke-WW.html`-filer). Lagre ukens fil som `<ODA_WORKSPACE_DIR>/oppskrifter/YYYY-uke-WW.html` og legg til en lenke øverst i `oppskrifter/index.html`.
  - Hvis `ODA_WORKSPACE_DIR` **ikke** er satt, hopp over lokal HTML-fil (Google-dokumentet er nok!).
- **Oppdater Oda Ukeplan-sidepanelet (kun hvis `oda-ukeplan_dashboard` er aktiv — utelat `docMarkdown`):**
  - Hvis `open_oda_ukeplan` er tilgjengelig: kall den med **kun** `runSummary` (`weekLabel`, `totalKr`, `budgetKr`, `dishes`, `swapsOrNotes`, `cartUrl`, `deliverySlot`, `recipeDocUrl`, og ev. `recipeHtmlPath` hvis lokal HTML ble laget) — utelat `docMarkdown` slik at serveren leser Google Docs direkte uten ekstra tokenbruk.
  - Hvis `oda-ukeplan_dashboard` **ikke** er tilgjengelig (f.eks. uten Node.js): hopp stille over dette steget uten å nevne feil.

Gi deretter brukeren en kort oppsummering over:
- Hvilke retter/kategorier det er handlet inn til
- Eventuelle varer som var utsolgt eller krevde erstatning
- Oppdatert totalsum i handlekurven opp mot ukesbudsjettet (inkl. ev. leveringsgebyr)
- Klikkbar lenke til Oda-handlekurven (`url` fra `get_cart` / `manipulate_cart`, eller `https://oda.no/no/cart/`) — eller bekreftelse på at nettleseren står åpen hvis fallback ble brukt
- Lenke til det nye Google-dokumentet (og ev. lokal oppskrifts-HTML hvis den ble laget)

## 6. Oppdatere preferanser eller retter

Dersom brukeren ber om å legge til nye faste retter, endre budsjett eller legge til en ny merkevarepreferanse, oppdater Google-dokumentet `<ODA_GDOC_ID>` med `gdocs` (f.eks. `gdocs mutate sed` eller `gdocs mutate append`), og kall `sync_oda_doc_snapshot` uten `docMarkdown` dersom `oda-ukeplan_dashboard` er tilgjengelig.
