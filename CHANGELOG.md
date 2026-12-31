# PigeonLoft — What's New / Opdateringsoversigt

A visitor-friendly overview of what each **PigeonLoft** update changes, in **English** and **Dansk** (newest first).

En oversigt over hvad hver opdatering af **PigeonLoft** ændrer, på **engelsk** og **dansk** (nyeste først).

> **Quick links / Hurtige links:** [Download latest Windows installer](https://github.com/Joerndm/PigeonLoft-releases/releases/latest/download/PigeonLoft-Setup.exe) · [All Releases](https://github.com/Joerndm/PigeonLoft-releases/releases) · [Install Guide / Installationsvejledning](README.md)

> *Note / Bemærk:* Public Windows installers (`PigeonLoft-Setup.exe`) are published starting from **`v1.6.6`**. Earlier versions (`v1.4.0`–`v1.6.5`) are listed below as historical milestones so you can see how the app evolved.

---

## At a Glance / Overblik

| Version | Date / Dato | Overview (English) | Overblik (Dansk) | Download / Details |
| --- | --- | --- | --- | --- |
| [**v1.7.5**](#v1-7-5) *(Latest / Nyeste)* | 2026-12-31 | Choose vaccination form ring sort order (last 4 digits, full ID, birth year, or domestic clubs & countries) and shorten foreign rings to DdB 9-digit CCC-YY-SSSS format | Valgfri sortering på vaccinationsskemaet (sidste 4 cifre, fuldt ringnummer, fødselsår eller land og klub) samt forkortelse af udenlandske ringnumre til DdB-format (CCC-ÅÅ-SSSS) | [Installer & notes](https://github.com/Joerndm/PigeonLoft-releases/releases/tag/v1.7.5) |
| [**v1.7.4**](#v1-7-4) | 2026-12-29 | Protect domestic club rings from foreign prefix renames, add 1-click club/country mismatch cleanup in Data Health, and update Danish club registry to 224 codes from the 2026 overview | Beskytter danske klubringe mod udenlandsk omdøbning, tilføjer 1-kliks oprydning af klub-/land-uoverensstemmelse i Datakvalitetstjek og opdaterer dansk foreningsliste til 224 koder fra 2026-oversigten | [Installer & notes](https://github.com/Joerndm/PigeonLoft-releases/releases/tag/v1.7.4) |
| [**v1.7.3**](#v1-7-3) | 2026-12-27 | Complete 195-club Danish ring registry (active & closed clubs), official 2026 § 33.1 country code standard (901–920), and interactive Country & Club Codes manager in Settings | Komplet dansk foreningsregister med 195 klubber (aktive og nedlagte), officiel 2026-standard for landekoder (§ 33.1, 901–920) og interaktiv styring af lande- og klubkoder i Indstillinger | [Installer & notes](https://github.com/Joerndm/PigeonLoft-releases/releases/tag/v1.7.3) |
| [**v1.7.2**](#v1-7-2) | 2026-12-25 | Card-based Single & Multiple registration, reordered Settings, filtered Data Health KPIs & auto-fix, foreign ring prefix standardization, Gen-1 parent pedigree photos & foreign country badges | Kortbaseret Enkelt-/Flere-registrering, ny rækkefølge i Indstillinger, filtrerede tal i Datakvalitetstjek, standardisering af udenlandske ringe, forældrefotos i 1. gen. & landekode på stamtavler | [Installer & notes](https://github.com/Joerndm/PigeonLoft-releases/releases/tag/v1.7.2) |
| [**v1.7.1**](#v1-7-1) | 2026-12-22 | Customizable Pedigree settings (race/health columns, generations & photo placement), full-width Siblings & connected Offspring tree, and race result edit/delete fixes | Tilpasning af stamtavler i Indstillinger (løbs-/sundhedsdata, generationer & fotoplacering), fuldbredde Søskende & forbundet Afkomstræ samt rettelser til resultatredigering | [Installer & notes](https://github.com/Joerndm/PigeonLoft-releases/releases/tag/v1.7.1) |
| [**v1.7.0**](#v1-7-0) | 2026-12-22 | Offline pedigree OCR scanner (PDF & photos), non-freezing Data Health with inline editing, unallocated pigeons default to In pedigree & tavlet plumage colours | Offline stamtavle-OCR (PDF & billeder), datakvalitetstjek uden frys med direkte redigering, duer uden dueslag som I stamtavle & tavlet-farver | [Installer & notes](https://github.com/Joerndm/PigeonLoft-releases/releases/tag/v1.7.0) |
| [**v1.6.7**](#v1-6-7) | 2026-12-21 | Country auto-suggest (club-first), tags dropdown, duplicate pigeon merge/delete & translations polish | Automatisk landeforslag (forening først), mærke-menu, flet/slet dubletduer & sproglig gennemgang | [Installer & notes](https://github.com/Joerndm/PigeonLoft-releases/releases/tag/v1.6.7) |
| [**v1.6.6**](#v1-6-6) | 2026-12-18 | Public Windows releases repository, SHA-256 verified in-app updater & optional startup update check | Offentlig download-side, SHA-256-verificeret opdatering inde i appen & valgfrit opstartstjek | [Installer & notes](https://github.com/Joerndm/PigeonLoft-releases/releases/tag/v1.6.6) |
| [**v1.6.5**](#v1-6-5) *(Earlier milestone)* | 2026-12-18 | Pedigree line-breeding shading, clickable ancestors, PNG/B&W export, .pigeon.zip sharing, custom tags, offline calculators & printing polish | Indavlsmarkering og klikbare aner i stamtavle, PNG/S&H-eksport, .pigeon.zip-deling, mærker, offline beregnere & bedre udskrift | [Details](#v1-6-5) |
| [**v1.5.0**](#v1-5-0) *(Earlier milestone)* | 2026-12-07 | Breeding & clutch lifecycle tracker, Nest Box Cards PDF, multi-select bulk actions & Offline Loft Data Health Check | Avls- og kuldoversigt, Redekasse-kort PDF, massehandlinger & offline datakvalitetstjek | [Details](#v1-5-0) |
| [**v1.4.0**](#v1-4-0) *(Earlier milestone)* | 2026-12-06 | Offline SQLite storage, native offline map & charts, Ctrl+K search, exact Wright COI, Best Breeders & Season Report PDF | Hurtig offline SQLite-database, offline kort & grafer, Ctrl+K-søgning, præcis COI %, Avlsduer & Sæsonrapport PDF | [Details](#v1-4-0) |

---

<a id="v1-7-5"></a>

## v1.7.5 — 2026-12-31

📦 [**Download v1.7.5 (`PigeonLoft-Setup.exe`)**](https://github.com/Joerndm/PigeonLoft-releases/releases/tag/v1.7.5)

### English
- **Foreign ring shortening for Danish vaccination forms (DdB format):** A new checkbox in **Create vaccination list** (enabled by default when Denmark is selected as your union country, and off by default for other countries) formats foreign ring numbers into the 9-digit DdB union format `CCC-YY-SSSS` — keeping the 3-digit country code, 2-digit birth year, and only the last 4 digits of the serial number (for example `918-07-6732063` → `918-07-2063` and `BEL-20-6032099` → `901-20-2099`). Domestic club rings are never altered, and stored ring numbers in your loft database remain completely untouched.
- **Selectable ring sorting on vaccination lists:** Choose how pigeons are sorted directly inside **Create vaccination list** (with instant live preview updates) and when reprinting from **Historical vaccination lists**: **Last 4 digits (DdB standard)** *(default — sorts strictly by the last 4 serial digits regardless of club/country prefix or year, including long foreign rings)*, **Full ring ID**, **Birth year (oldest first)**, **Birth year (newest first)**, or **Country and club (domestic clubs first)** *(lists all domestic clubs first in ascending numerical club order, followed by foreign countries in ascending numerical country-code order)*.
- **Remembered preferences & consistent reprints:** Your chosen sort order and foreign-ring shortening toggle are remembered automatically for future vaccination lists and stored on each vaccination event so PDF reprints match your preferred format.

### Dansk
- **Forkortelse af udenlandske ringnumre på danske vaccinationsskemaer (DdB-format):** En ny afkrydsningsboks i **Opret vaccinationsliste** (slået til som standard, når Danmark er valgt som landsforbund, og slået fra som standard for øvrige lande) formaterer udenlandske ringnumre til DdB's 9-cifrede format `CCC-ÅÅ-SSSS` — med 3-cifret landekode, 2-cifret årgang og kun de sidste 4 cifre af løbenummeret (for eksempel `918-07-6732063` → `918-07-2063` og `BEL-20-6032099` → `901-20-2099`). Danske klubringe ændres aldrig, og de gemte ringnumre i dit dueslag forbliver helt uændrede.
- **Valgfri sortering af ringnumre på vaccinationslister:** Vælg rækkefølgen direkte i **Opret vaccinationsliste** (med øjeblikkelig forhåndsvisning) samt ved genudskrivning under **Historiske vaccinationslister**: **Sidste 4 cifre (DdB-standard)** *(standard — sorterer udelukkende efter de sidste 4 cifre af løbenummeret uanset forenings-/landekode og årgang, også for lange udenlandske ringnumre)*, **Fuldt ringnummer**, **Fødselsår (ældste først)**, **Fødselsår (nyeste først)** eller **Land og klub (egne klubber først)** *(viser først alle egne klubber i stigende numerisk foreningsorden og derefter udenlandske lande i stigende numerisk landekodeorden)*.
- **Huskede indstillinger og ensartet genudskrivning:** Din valgte sortering og indstilling for forkortelse gemmes automatisk til kommende vaccinationslister og på den enkelte vaccinationsbegivenhed, så genudskrivning af PDF giver samme format.

<a id="v1-7-4"></a>

## v1.7.4 — 2026-12-29

📦 [**Download v1.7.4 (`PigeonLoft-Setup.exe`)**](https://github.com/Joerndm/PigeonLoft-releases/releases/tag/v1.7.4)

### English
- **Protect domestic club rings in Check Loft Data Quality:** Numeric ring prefixes belonging to your union country's club registry (including closed, special, and custom-added clubs such as `250` Sekretariatet and `033` Køge) are now unconditionally protected from **Foreign ring prefix** rename suggestions — even when existing records still carry an older stored foreign country code.
- **New Club ID / country mismatch check & 1-click fix:** Check Loft Data Quality now detects domestic club rings whose stored country is foreign. Records affected by legacy numeric code overlaps (such as `250` or `033` previously saved as France, `100` as Bulgaria, or `008`/`039`/`041`) can be safely fixed in one click back to your union country without touching the ring number. Double-clicking any mismatch opens an inline editor where you can either reset the country (default), intentionally keep the bird as foreign and standardize its ring ID, or pick another country.
- **Updated 2026 Danish club list (224 codes):** Incorporates the updated 2026 DdB overview with **69 active clubs** (adding `015` Bornholm, `026` Fladstrand, `140` Løgumkloster, `157` Top, Hejnsvig, `196` Vrå, and `247` Burgundia to **Settings → Club**) and **155 closed/historical & special codes** (adding 28 historical clubs including `001`, `008`, `039`, `041`, and `248`) for accurate ring recognition and management in **Country & club codes**.

### Dansk
- **Beskyttelse af danske klubringe i Datakvalitetstjek:** Numeriske ringpræfikser, der tilhører dit landsforbunds foreningsregister (inkl. nedlagte, særlige og brugerdefinerede klubber som `250` Sekretariatet og `033` Køge), foreslås aldrig længere omdøbt under **Udenlandsk ring-præfiks** — heller ikke, hvis eksisterende duer stadig har en ældre udenlandsk landekode gemt.
- **Ny tjekkategori for Klub-ID / land-uoverensstemmelse med 1-kliks rettelse:** Datakvalitetstjek finder nu danske klubringe, hvor duens gemte land står som udenlandsk. Duer ramt af tidligere landekode-overlap (f.eks. `250` eller `033` gemt som Frankrig, `100` som Bulgarien eller `008`/`039`/`041`) kan rettes sikkert med 1 klik tilbage til Danmark uden at ændre ringnummeret. Dobbeltklik åbner en direkte redigering, hvor du kan rette landet (standard), bevidst beholde duen som udenlandsk og standardisere ringnummeret, eller vælge et andet land.
- **Opdateret dansk foreningsliste for 2026 (224 koder):** Opdateret efter 2026-oversigten over danske brevdueforeninger med **69 aktive foreninger** (nu inkl. `015` Bornholm, `026` Fladstrand, `140` Løgumkloster, `157` Top, Hejnsvig, `196` Vrå og `247` Burgundia under **Indstillinger → Klub**) og **155 nedlagte/historiske samt særlige koder** (med 28 yderligere nedlagte foreninger, bl.a. `001`, `008`, `039`, `041` og `248`) til sikker ringgenkendelse og redigering under **Lande- og klubkoder**.

<a id="v1-7-3"></a>

## v1.7.3 — 2026-12-27

📦 [**Download v1.7.3 (`PigeonLoft-Setup.exe`)**](https://github.com/Joerndm/PigeonLoft-releases/releases/tag/v1.7.3)

### English
- **Complete Danish club ring registry (195 codes):** All historical and closed Danish clubs (such as `033` Køge, `032` Odin, `040` Freja, `044` Korsør, `048` Grenen, `203` Sydvestfyn, and `250` Sekretariatet) are now recognized alongside the 63 active clubs so Danish birds are never misclassified as foreign. Closed clubs are used for ring-ID recognition and shown inside the new manager dialog while keeping your **Settings → Club** dropdown focused on active clubs only.
- **Official 2026 Danish country code standard (§ 33.1):** Foreign 3-digit ring prefixes now follow the official `901`–`920` standard (`901` B, `903` GB, `904` F, `905` NL, `906` I, `907` LU, `908` NO, `909` PL, `910` PT, `913` CH, `914` ES, `915` SE, `916` HU, `918` D, `919` A, `920` other countries) while continuing to recognize legacy ISO-3166 numeric codes and ring aliases without truncating full serial numbers.
- **Interactive Country & Club Codes manager:** A new button under **Settings → General → Club** opens a two-tab window where you can inspect, search, filter, add, edit (including renaming existing ID numbers), remove, and reset both **Club codes** and **Country codes** directly in the app — saved locally in your loft database with no code edits required.

### Dansk
- **Komplet dansk foreningsregister (195 koder):** Alle historiske og nedlagte danske foreninger (f.eks. `033` Køge, `032` Odin, `040` Freja, `044` Korsør, `048` Grenen, `203` Sydvestfyn og `250` Sekretariatet) genkendes nu sammen med de 63 aktive foreninger, så danske duer ikke fejlagtigt registreres som udenlandske. Nedlagte foreninger bruges til ring-ID-genkendelse og vises i det nye administrationsvindue, mens dropdown-listen under **Indstillinger → Klub** fortsat kun viser aktive foreninger.
- **Officiel dansk 2026-standard for landekoder (§ 33.1):** Udenlandske 3-cifrede ringpræfikser følger nu den officielle `901`–`920`-standard (`901` B, `903` GB, `904` F, `905` NL, `906` I, `907` LU, `908` NO, `909` PL, `910` PT, `913` CH, `914` ES, `915` SE, `916` HU, `918` D, `919` A, `920` øvrige lande). Ældre ISO-3166-talkoder og ringaliaser genkendes fortsat, og fulde løbenumre bevares uden afkortning.
- **Interaktiv styring af lande- og klubkoder:** En ny knap under **Indstillinger → Generelt → Klub** åbner et vindue med to faner, hvor du kan gennemse, søge i, filtrere, tilføje, redigere (inkl. ændring af eksisterende ID-numre), fjerne og nulstille både **Klubkoder** og **Landekoder** direkte i appen — gemt lokalt i din dueslagsdatabase uden ændringer i kildekoden.

<a id="v1-7-2"></a>

## v1.7.2 — 2026-12-25

📦 [**Download v1.7.2 (`PigeonLoft-Setup.exe`)**](https://github.com/Joerndm/PigeonLoft-releases/releases/tag/v1.7.2)

### English
- **Card-based Single & Multiple Registration:** The Single and Multiple registration tabs now use clickable pigeon cards matching the Pedigree Registration style. Click any card to open the full pigeon editor dialog (ring number, country, parents, plumage, tags, photos, and documents), while saving stays right on the registration page (**Save pigeon** / **Save all**). Multiple registration displays 5 cards in a 2-column grid with add/remove controls and duplicate ring checks.
- **Reordered Settings sections:** Settings sections now follow a clearer top-to-bottom flow: **General → Profile Picture → Pedigree → Units → Weather → Brevduen.dk / Federation → Data**.
- **Filtered KPIs & scoped auto-fix in Check Loft Data Quality:** The **Errors**, **Warnings**, **Info**, and **Auto-fixable** counters now update dynamically to match the active severity, category, and auto-fixable filters (with a tooltip showing filtered vs. total counts). **Auto-fix all safe** now applies only to the currently visible filtered rows when a filter is active.
- **Foreign ring prefix standardization:** Check Loft Data Quality detects foreign pigeons whose ring ID does not use the canonical 3-digit numeric prefix (using `901` for Belgium, `905` for the Netherlands, and ISO-3166 numeric codes for other countries) while protecting birds from your own union country and Danish club prefixes. Non-colliding birds can be fixed in one click, and collisions can be resolved inline or opened directly in the duplicate merge dialog.
- **1st-generation parent photos on printed pedigrees:** A new **Settings → Pedigree** option (plus live toggle in the PDF/image export dialog) optionally places Sire and Dam photos inside their 1st-generation pedigree boxes on exported and printed pedigrees, keeping the on-screen Profile pedigree clean.
- **Foreign country code badges `(NL)` / `(BE)` on pedigrees:** A new **Settings → Pedigree** checkbox (and live export toggle) displays the 2-letter ISO country code in parentheses after the ring ID for pigeons from countries other than your selected union country — shown on both the on-screen Profile pedigree and PDF/image exports.

### Dansk
- **Kortbaseret enkelt- og flereregistrering:** Fanerne til enkelt- og flereregistrering (**Enkel** og **Flere duer**) bruger nu klikbare duekort i samme stil som stamtavleregistreringen. Klik på et kort for at åbne det fulde redigeringsvindue (ringnummer, land, forældre, farve, mærker, fotos og dokumenter), mens selve lagringen bliver på siden (**Gem due** / **Gem alle**). Under **Flere duer** vises 5 kort i et 2-kolonners gitter med tilføj-/fjern-knapper og dubletkontrol.
- **Ny rækkefølge i Indstillinger:** Sektionerne i Indstillinger følger nu en mere overskuelig rækkefølge oppefra og ned: **Generelt → Profilbillede → Stamtavle → Enheder → Vejr → Brevduen.dk / Landsforbund → Data**.
- **Filtrerede tællere og afgrænset auto-rettelse i Datakvalitetstjek:** Kortene **Fejl**, **Advarsler**, **Info** og **Kan auto-rettes** opdateres nu live ud fra dine aktive filtre for alvorlighed, kategori og auto-rettelse (med værktøjstip, der viser filtreret antal af det samlede). **Auto-ret alle sikre** retter nu kun de viste, filtrerede rækker, når et filter er aktivt.
- **Standardisering af udenlandske ringpræfikser:** Datakvalitetstjek finder udenlandske duer, hvis ringnummer mangler den korrekte 3-cifrede landekode (`901` for Belgien, `905` for Holland og ISO-3166-talkoder for øvrige lande), mens duer fra dit eget landsforbund og danske foreningsnumre altid beskyttes. Uden konflikter kan ringen rettes med 1 klik; ved sammenfald kan du rette direkte i dialogen eller åbne fletning af dubletter.
- **Forældrefotos i 1. generation på udskrevne stamtavler:** En ny indstilling under **Indstillinger → Stamtavle** (samt afkrydsning i PDF-/billedeksporten) kan vise billeder af far og mor inde i deres stamtavlebokse i 1. generation på udskrifter samt i PDF og billeder, uden at ændre profilens skærmvisning.
- **Udenlandsk landekode `(NL)` / `(BE)` på stamtavler:** En ny indstilling under **Indstillinger → Stamtavle** (og i eksportvinduet) viser ISO-landekoden (2 bogstaver) i parentes efter ringnummeret for duer fra andre lande end dit valgte landsforbund — både på profilens stamtavle og på PDF-/billedeksport.

<a id="v1-7-1"></a>

## v1.7.1 — 2026-12-22

📦 [**Download v1.7.1 (`PigeonLoft-Setup.exe`)**](https://github.com/Joerndm/PigeonLoft-releases/releases/tag/v1.7.1)

### English
- **New Settings → Pedigree section:** Choose exactly which race columns (date, station, distance, speed, category, own/club/section/national placements, points, prize %, details) and which health event categories (such as vaccinations only vs. injuries, illness, vet visits, or notes) appear in printed pedigrees, and set a standardized default starting generation count (capped at known ancestors so empty columns are never added).
- **Pedigree photo placement & standalone photo page:** Enable a small thumbnail photo directly underneath the pigeon inside the root pedigree box (shifting the text upward so text and photo are centered together without a duplicate header photo) and/or include a standalone full-page portrait sheet for the pigeon's photo by default or per PDF export.
- **Full-width Siblings & connected Offspring tree:** Removed the redundant left bird table on the Siblings and Offspring pages so the graphical tree uses 100% width with clickable bird cards. Redesigned the Offspring view as a connected right-to-left tree with orthogonal lines showing which offspring produced the next generation, plus generation depth and status overlay toggles (also in PDF/print).
- **Race result edit & delete reliability fixes:** Added editable participant/field-size inputs (`Own`, `Club`, `Section`, `National`) directly in the single race result editor, ensured edits and deletions synchronize immediately across the Pigeon, Season, Ace, and Best Breeders views, added rollback protection with a clear warning if saving fails, and fixed column sorting alignment.

### Dansk
- **Ny Indstillinger → Stamtavle-sektion:** Vælg præcis hvilke kapflyvningsdata (dato, slipstation, distance, hastighed, kategori, egne-/klub-/sektions-/landsplaceringer, point, præmie-% og detaljer) samt hvilke sundhedskategorier (fx kun vaccinationer eller også skader, sygdom, dyrlæge og noter) der skal med på udskrevne stamtavler, og indstil et fast standardantal generationer (begrænset til kendte aner, så der ikke tilføjes tomme kolonner).
- **Foto i stamtavleboks & separat fotoside:** Slå et lille billede til direkte under duen inde i selve stamtavleboksen (teksten rykkes op, så oplysninger og foto centreres samlet uden dobbelt billede i toppen) og/eller vælg en separat helside med duens billede som standard eller ved PDF-eksport.
- **Fuldbredde Søskende & sammenhængende Afkomstræ:** Fjernede den overflødige venstretabel på Søskende- og Afkomssiderne, så det grafiske træ fylder hele bredden med klikbare duekort. Afkom vises nu som et sammenhængende træ fra højre mod venstre med forbindelseslinjer, så man tydeligt ser, hvilket afkom der har avlet næste generation — inkl. generationsvælger og statusfarver (også ved udskrift/PDF).
- **Rettelser til redigering og sletning af kapflyvningsresultater:** Tilføjede felter til deltagerantal (Egne, Klub, Sektion, Land) direkte i *Redigér resultat*, sikrede, at ændringer og sletninger opdaterer både Due-, Sæson-, Es- og Avlsduer-visningerne med det samme, tilføjede sikker tilbagerulning med fejlbesked, hvis lagring fejler, samt rettede kolonnesortering.

<a id="v1-7-0"></a>

## v1.7.0 — 2026-12-22

📦 [**Download v1.7.0 (`PigeonLoft-Setup.exe`)**](https://github.com/Joerndm/PigeonLoft-releases/releases/tag/v1.7.0)

### English
- **Offline Pedigree OCR & Photo/PDF Scanner:** Under Pedigree Registration, you can now scan digital PDFs, scanned/photographed PDFs, and pedigree images (`.jpg`, `.png`, `.bmp`, `.webp`, `.tif`) completely offline. PigeonLoft maps up to 4 ancestor generations (31 slots) with ring numbers, countries, birth years, genders, plumage colours, and breeders into an editable review table, and pre-selects attaching the pedigree file as a document on the pigeon.
- **Non-Freezing Loft Data Quality Check with live progress:** Scanning large lofts, creating automatic safety backups, applying safe 1-click fixes, and merging duplicates now run in the background with a live progress bar so Windows never appears frozen, with all issue descriptions translated across all 6 languages.
- **Inline issue editing directly inside Check Loft Data Quality:** Double-click any finding — or use the explicit **Edit / fix selected…**, **Merge / delete duplicate…**, and **Open in profile / tab** buttons — to fix wrong parent genders, create or link missing parents, set missing genders, resolve pedigree cycles, repair invalid pairs, or fix race placements without leaving the dialog (including **Save & Next** to step through issues quickly).
- **Unallocated pigeons default to *In pedigree*:** Pigeons without a loft section assigned (such as historical ancestors imported from external programs, backups, or scanned pedigrees) now default to **In pedigree** instead of **Active**, keeping your active loft overview clean while preserving explicit manual status choices. Previously imported lofts can convert existing unallocated active birds in one click via the new *Active without loft* check in Check Loft Data Quality.
- **Updated plumage colour naming (`ternet` → `tavlet`):** Standard plumage colour options now use *tavlet* terminology (`Blåtavlet`, `Mørktavlet`, `Rødtavlet`, `Tavlet`, `Lystavlet`, `Tavlet broget`, `Tavlet hvidslag`, `Mørktavlet hvidslag`), with safe 1-click conversion for legacy `"ternet"` records in Check Loft Data Quality.

### Dansk
- **Offline stamtavle-OCR (PDF & billeder):** Under stamtavleregistrering kan du nu indlæse både digitale PDF'er, indscannede/fotograferede PDF'er og billeder af stamtavler (`.jpg`, `.png`, `.bmp`, `.webp`, `.tif`) helt offline. PigeonLoft aflæser op til 4 anegenerationer (31 felter) med ringnumre, land, årgang, køn, fjerfarve og opdrætter i en redigerbar oversigt og vedhæfter som standard stamtavlefilen som dokument på hovedduen.
- **Datakvalitetstjek uden frys med statuslinje:** Scanning af store dueslag, oprettelse af automatisk sikkerhedskopi, sikker 1-kliks rettelse og fletning af dubletter kører nu i baggrunden med en tydelig fremdriftslinje, så Windows ikke ser ud til at fryse, og alle problembeskrivelser vises på det valgte sprog.
- **Direkte redigering i Datakvalitetstjek:** Dobbeltklik på et fund — eller brug knapperne **Redigér / ret valgt…**, **Flet / slet dublet…** og **Åbn i profil / fane** — for at rette forkert forældrekøn, oprette eller vælge manglende forældre, angive manglende køn, fjerne stamtavle-sløjfer, rette ugyldige par eller korrigere kapflyvningsplaceringer direkte i vinduet (inkl. **Gem og næste** til hurtig gennemgang).
- **Duer uden dueslag får automatisk status *I stamtavle*:** Duer, som ikke er tildelt et dueslag (fx historiske aner importeret fra andre programmer, sikkerhedskopier eller indscannede stamtavler), får nu automatisk status **I stamtavle** i stedet for **Aktiv**, mens manuelle statusvalg altid bevares. Allerede importerede dueslag kan nemt opdateres med 1 klik via det nye tjek *Aktiv uden dueslag* i Datakvalitetstjek.
- **Opdaterede fjerfarvenavne (`ternet` → `tavlet`):** Standardlisten for fjerfarver bruger nu *tavlet* (`Blåtavlet`, `Mørktavlet`, `Rødtavlet`, `Tavlet`, `Lystavlet`, `Tavlet broget`, `Tavlet hvidslag`, `Mørktavlet hvidslag`), og ældre `"ternet"`-farver kan opdateres sikkert med 1 klik i Datakvalitetstjek.

<a id="v1-6-7"></a>

## v1.6.7 — 2026-12-21

📦 [**Download v1.6.7 (`PigeonLoft-Setup.exe`)**](https://github.com/Joerndm/PigeonLoft-releases/releases/tag/v1.6.7)

### English
- **Country field with smart auto-suggest:** Added a dedicated Country field across single, multi, pedigree, and squeaker registration as well as Profile and pedigree slot editing. Country codes are auto-suggested from the ring prefix while preserving manual edits, with club-first lookup for your membership country and an updated Danish club list.
- **Tags dropdown picker:** Added a quick dropdown menu (`▾`) for selecting existing custom tags when editing a pigeon profile or pedigree slot.
- **Duplicate pigeon detection, merge & delete:** The offline Data Health Check now detects likely duplicate rings (such as letter vs. numeric federation prefixes with the same year and serial) and opens a guided merge/delete dialog that safely combines pedigrees, pairs, race results, training, health records, comments, photos, and documents after creating an automatic backup.
- **Translations & UI polish:** Synchronized and refined text across all 6 supported languages (Danish, English, German, Dutch, Swedish, and Norwegian), fixed Danish wording typos, and removed outdated help notes.

### Dansk
- **Landefelt med automatisk forslag:** Nyt landefelt ved enkelt-, fler-, stamtavle- og ungeregistrering samt på profilen og i stamtavle-editoren. Landet foreslås automatisk ud fra ringpræfikset (med foreningsnumre tjekket først for dit medlemsland og en opdateret dansk foreningsliste), mens manuelle rettelser bevares.
- **Rullemenu til mærker:** Ny hurtigvalg-menu (`▾`) til at vælge eksisterende mærker/tags på profilsiden og i stamtavle-editoren.
- **Find, flet eller slet dubletduer:** Det indbyggede datakvalitetstjek opdager nu sandsynlige dubletter (fx bogstav- vs. talpræfiks med samme årgang og løbenummer) og åbner en ny dialog, hvor du efter automatisk sikkerhedskopi kan flette stamtavler, par, resultater, træning, helbred, noter, billeder og dokumenter eller slette dubletter.
- **Gennemgang af oversættelser og tekster:** Alle 6 sprog (dansk, engelsk, tysk, hollandsk, svensk og norsk) er synkroniseret, danske stavefejl er rettet, og hjælpetekster er opdateret.

<a id="v1-6-6"></a>

## v1.6.6 — 2026-12-18

📦 [**Download v1.6.6 (`PigeonLoft-Setup.exe`)**](https://github.com/Joerndm/PigeonLoft-releases/releases/tag/v1.6.6)

### English
- **Built-in verified Windows updater:** Check for new versions under **Settings → Data → Check for updates** and download & launch the official Windows installer directly from inside PigeonLoft, with mandatory automatic SHA-256 checksum verification before installation starts.
- **Optional update check on startup:** Added an opt-in **Automatically check for updates on startup** toggle in Settings (disabled by default and always skipped in Offline Mode).
- **Public Windows download hub:** Official installers (`PigeonLoft-Setup.exe`) and SHA-256 checksums are now published cleanly on the public `PigeonLoft-releases` page alongside step-by-step English and Danish install guides.

### Dansk
- **Indbygget sikker opdatering:** Søg efter nye versioner under **Indstillinger → Data → Søg efter opdateringer**, og hent og start det officielle Windows-installationsprogram direkte inde fra PigeonLoft — inkl. automatisk kontrol af SHA-256-tjeksum, før opdateringen køres.
- **Valgfrit opdateringstjek ved opstart:** Nyt tilvalg **Søg automatisk efter opdateringer ved opstart** i Indstillinger (slået fra som standard og springes altid over i offlinetilstand).
- **Offentlig Windows-downloadside:** Officielle installationsfiler (`PigeonLoft-Setup.exe`) og SHA-256-tjeksummer udgives nu samlet på den offentlige `PigeonLoft-releases`-side med dansk og engelsk installationsvejledning.

<a id="v1-6-5"></a>

## v1.6.5 — 2026-12-18 *(Earlier milestone / Tidligere milepæl)*

*Included in [`v1.7.5`](https://github.com/Joerndm/PigeonLoft-releases/releases/latest) — earlier pre-public milestone.*

### English
- **Line-breeding shading & clickable pedigrees:** Repeated ancestors in a pedigree are automatically highlighted with soft pastel colours, count badges (`[×2]`), and a compact legend. Clicking any ancestor opens its profile directly, and clicking an empty slot opens the pedigree editor.
- **PNG/JPG export, "For Sale" banner & B&W ink-saver mode:** Save crisp 200 DPI pedigree images for easy sharing, add an optional *For Sale* banner with price/contact info, switch to Black & White ink-saver printing, or print directly from the Pedigree and Siblings dialogs.
- **Shareable `.pigeon.zip` exchange bundles:** Export a single pigeon together with its ancestry, photos, documents, race results, and comments as a portable `.pigeon.zip` file — and import into another loft with automatic backup and conflict review.
- **Custom pigeon tags:** Add custom tags/labels on profiles, apply them in bulk via Bulk Actions, filter by tag on Årgang and Slagliste, and find tagged birds instantly with `Ctrl+K`.
- **Offline Calculators Hub & PDF pedigree import:** Added 4 offline calculators (**Velocity**, **Expected Arrival ETA**, **Breeding Calendar**, and **Water / Dosage Helper**) plus an offline **Import PDF / text** assistant on Pedigree Registration.
- **Media, comments & plumage polish:** Unified per-pigeon `documents/<ring-id>/` storage (showing photos inside the Documents dialog), preserved multi-line comment formatting when printing, added inline edit/save (`✎` / `💾`) comment buttons, added `In pedigree` and `Unknown` statuses, added colour-coded status badges on the Siblings view, and standardized plumage colour suggestions with 1-click cleanup.

### Dansk
- **Indavlsmarkering og klikbare aner i stamtavlen:** Gentagne aner fremhæves automatisk med afdæmpede pastelfarver, tællermærker (`[×2]`) og en kompakt signaturforklaring. Klik på en due i stamtavlen for at åbne dens profil, eller på et tomt felt for at redigere stamtavlen.
- **PNG/JPG-eksport, "Til salg"-banner & sort/hvid blæksparer:** Gem skarpe stamtavlebilleder i 200 DPI til nem deling, tilføj valgfrit *"Til salg"*-banner med pris/kontakt, vælg sort/hvid blæksparer-udskrift, eller udskriv direkte fra Stamtavle og Søskende.
- **Delbare `.pigeon.zip`-pakker:** Eksportér en enkelt due inkl. stamtavle, billeder, dokumenter, resultater og noter som en samlet `.pigeon.zip`-fil — og importér sikkert i et andet dueslag med automatisk sikkerhedskopi og konfliktvindue.
- **Brugerdefinerede mærker (tags):** Tilføj egne mærker på profilen, tildel eller fjern dem samlet via massehandlinger, filtrér på mærker på Årgang og Slagliste, og søg på dem med `Ctrl+K`.
- **Offline beregnere & PDF-stamtavleimport:** Fire indbyggede offline beregnere (**Hastighed**, **Forventet ankomst**, **Avlskalender** og **Vand-/doseringshjælper**) samt en offline **Importér PDF / tekst**-assistent på stamtavleregistreringen.
- **Medier, noter & fjerfarver:** Samlet mappe pr. due (`documents/<ring-id>/`) med billedvisning i dokumentvinduet, bevarede linjeskift ved udskrift af noter, pen/gem-ikoner (`✎` / `💾`) ved redigering af noter, nye statusser (`I stamtavle` og `Ukendt`), farvekodet status på søskendevisningen samt standardiserede fjerfarver med 1-kliks oprydning.

<a id="v1-5-0"></a>

## v1.5.0 — 2026-12-07 *(Earlier milestone / Tidligere milepæl)*

*Included in [`v1.7.5`](https://github.com/Joerndm/PigeonLoft-releases/releases/latest) — earlier pre-public milestone.*

### English
- **Breeding & clutch lifecycle tracker:** Organize breeding pairs by season and nest box number, auto-detect pairs from youngsters, log rounds (*Eggs laid today*, *Hatched today*), configure Hatch / Ringing / Weaning day offsets in Settings (defaults `18 / 7 / 26`), automatically add calendar reminders, and register squeakers in 1 click with parents pre-filled.
- **4-up A6 Nest Box Cards PDF:** Generate printable A4 sheets with 4 crisp A6 nest box cards (including cut guides, nest box number, cock/hen details, exact Wright COI %, 4-round breeding log, and notes lines).
- **Multi-select Bulk Actions:** Select multiple birds (`Ctrl`-click / `Shift`-click / `Ctrl+A`) on **Årgang** and **Slagliste** to move loft sections, log a shared health event, archive/restore, or export/print selected birds in one step.
- **Offline Loft Data Health Check:** Scan your loft database offline for pedigree cycles, parent sex mismatches, missing birth years/genders, duplicate rings, broken photo/document links, invalid pairs, and inconsistent race placements — with double-click navigation and safe 1-click auto-fixes backed by an automatic snapshot ZIP.

### Dansk
- **Avls- og kuldoversigt:** Organisér avlspar efter sæson og redekasse-nr., find automatisk par ud fra registrerede unger, registrér kuld (*Æg lagt i dag*, *Klækket i dag*), tilpas dage til klækning/ringmærkning/fravænning i Indstillinger (standard `18 / 7 / 26`), opret automatiske påmindelser i kalenderen, og registrér unger med 1 klik og forudfyldte forældre.
- **Redekasse-kort PDF (4× A6 pr. side):** Udskriv skarpe A4-ark med 4 A6-redekassekort inkl. klippelinjer, redekassenummer, han/hun-oplysninger, præcis Wright-indavlsprocent (COI %), 4 kuldrækker og notelinjer.
- **Massehandlinger med flervalg:** Markér flere duer ad gangen (`Ctrl`-klik / `Shift`-klik / `Ctrl+A`) på **Årgang** og **Slagliste** for at flytte dueslag, oprette en fælles helbredshændelse, arkivere/gendanne eller eksportere/udskrive de valgte duer.
- **Offline datakvalitetstjek:** Gennemgå databasen helt offline for stamtavle-sløjfer, forkert forældrekøn, manglende årgang/køn, dublet-ringnumre, manglende billed-/dokumentfiler, ugyldige par og ulogiske placeringer — med dobbeltklik direkte til duen og sikker 1-kliks rettelse efter automatisk sikkerhedskopi.

<a id="v1-4-0"></a>

## v1.4.0 — 2026-12-06 *(Earlier milestone / Tidligere milepæl)*

*Included in [`v1.7.5`](https://github.com/Joerndm/PigeonLoft-releases/releases/latest) — earlier pre-public milestone.*

### English
- **Fast local SQLite storage & Offline Mode:** Upgraded loft storage to local SQLite WAL (`pigeon_loft.db`) with automatic pre-migration backup from JSON, instant `Ctrl+K` full-text search across the entire loft, background snapshot backups, and a dedicated **Offline Mode** toggle guaranteeing zero network calls.
- **Native offline map & trend charts:** Replaced heavy browser dependencies with a fast native slippy tile map (multiple map layers + offline region tile caching) and native speed/bell-curve/range charts, reducing Windows package size and startup time.
- **Pedigree polish & exact Wright COI:** Added orthogonal connector lines (`─┤` / `├─`) across all pedigree views and PDFs, exact recursive Wright inbreeding calculation (COI %), and an offline **Suggest best mates** finder.
- **Best Breeders & Season Report PDF:** Added the offline **Best Breeders** progeny analytics tab under Results plus a multi-section A4 **Season Report PDF** (KPIs, Top 15 Ace, Top 10 Best Breeders, race calendar, and active breeding pairs).
- **DdB vaccination certificates & Windows installer:** Refined the multi-page DdB Paramyxovirus vaccination certificate PDF layout and introduced the per-user Windows installer (`PigeonLoft-Setup.exe`).

### Dansk
- **Hurtig lokal SQLite-database & offlinetilstand:** Opgraderet lagring til lokal SQLite (`pigeon_loft.db`) med automatisk sikkerhedskopi ved skift fra JSON, lynhurtig `Ctrl+K`-søgning på tværs af hele dueslaget, sikkerhedskopiering i baggrunden og en tydelig **Offlinetilstand**, der garanterer nul netværkskald.
- **Indbygget offline kort & grafer:** Udskiftede tunge browserkomponenter med et hurtigt indbygget kort (flere kortlag + lokal lagring af kortfelter til offline brug) og indbyggede hastigheds-/tendensgrafer for markant hurtigere opstart.
- **Skarpere stamtavler & præcis Wright-COI:** Tilføjede rene forbindelseslinjer (`─┤` / `├─`) på skærm og PDF-stamtavler, nøjagtig rekursiv indavlsberegning (Wright COI %) samt en offline **Foreslå bedste parringer**-funktion.
- **Avlsduer & Sæsonrapport PDF:** Ny offline **Avlsduer**-fane med afkomsstatistik under Kapflyvninger samt en samlet **Sæsonrapport PDF** (nøgletal, Top 15 Es-duer, Top 10 Avlsduer, kapflyvningskalender og aktive avlspar).
- **DdB-vaccinationsattester & Windows-installationsprogram:** Forbedret layout på flersidede DdB Paramyxovirus-vaccinationsattester samt nyt Windows-installationsprogram (`PigeonLoft-Setup.exe`) uden krav om administratorrettigheder.
