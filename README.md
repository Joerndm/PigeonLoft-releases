# PigeonLoft — Windows Downloads & Install Guide

**PigeonLoft** is an offline-first Windows desktop app for managing racing pigeons (pedigrees, breeding clutches, health and vaccination records, race results, offline maps, and calculators).

> **Choose your language / Vælg sprog:** [English installation guide](#english-installation-guide) · [Dansk installationsvejledning](#dansk-installationsvejledning) · [What's New / Opdateringer](CHANGELOG.md)

> **Quick download:** [**Download the latest PigeonLoft-Setup.exe**](https://github.com/Joerndm/PigeonLoft-releases/releases/latest/download/PigeonLoft-Setup.exe) *(Windows 64-bit)*  
> Or browse the [Releases page](https://github.com/Joerndm/PigeonLoft-releases/releases/latest) to see the version number, release date, and checksum.

---

## English Installation Guide

**Requirements:** A 64-bit Windows PC (Windows 10 or Windows 11).  
**Good to know:** You do **not** need an administrator password, and installing or updating takes about 1 minute. If you are updating from an older version, **all of your pigeons, pedigrees, photos, and results stay safe**.

<!-- RECENT_UPDATES_EN_START -->
### What's New (Recent Updates)

| Version | Date | Summary | Download / Details |
| --- | --- | --- | --- |
| **v1.7.5** *(Latest)* | 2026-12-31 | Choose vaccination form ring sort order (last 4 digits, full ID, birth year, or domestic clubs & countries) and shorten foreign rings to DdB 9-digit CCC-YY-SSSS format | [Release notes & installer](https://github.com/Joerndm/PigeonLoft-releases/releases/tag/v1.7.5) |
| **v1.7.4** | 2026-12-29 | Protect domestic club rings from foreign prefix renames, add 1-click club/country mismatch cleanup in Data Health, and update Danish club registry to 224 codes from the 2026 overview | [Release notes & installer](https://github.com/Joerndm/PigeonLoft-releases/releases/tag/v1.7.4) |
| **v1.7.3** | 2026-12-27 | Complete 195-club Danish ring registry (active & closed clubs), official 2026 § 33.1 country code standard (901–920), and interactive Country & Club Codes manager in Settings | [Release notes & installer](https://github.com/Joerndm/PigeonLoft-releases/releases/tag/v1.7.3) |
| **v1.7.2** | 2026-12-25 | Card-based Single & Multiple registration, reordered Settings, filtered Data Health KPIs & auto-fix, foreign ring prefix standardization, Gen-1 parent pedigree photos & foreign country badges | [Release notes & installer](https://github.com/Joerndm/PigeonLoft-releases/releases/tag/v1.7.2) |
| **v1.7.1** | 2026-12-22 | Customizable Pedigree settings (race/health columns, generations & photo placement), full-width Siblings & connected Offspring tree, and race result edit/delete fixes | [Release notes & installer](https://github.com/Joerndm/PigeonLoft-releases/releases/tag/v1.7.1) |

See the full English & Danish update history in [**CHANGELOG.md**](CHANGELOG.md).
<!-- RECENT_UPDATES_EN_END -->

### Step 1: Download the installer

Click this link to start downloading the latest installer:

- [**Download PigeonLoft-Setup.exe**](https://github.com/Joerndm/PigeonLoft-releases/releases/latest/download/PigeonLoft-Setup.exe)

*(If you opened the [Releases page](https://github.com/Joerndm/PigeonLoft-releases/releases/latest) instead, scroll down to **Assets** and click **`PigeonLoft-Setup.exe`**. You can ignore `.sha256` and `Source code`.)*

Wait a few seconds for the download (~47 MB) to finish. Your browser may briefly show a warning saying the file *"isn't commonly downloaded"* — see [My browser warned about or blocked the download](#faq-english) below if that happens.

### Step 2: Open the downloaded file

1. Click **`PigeonLoft-Setup.exe`** in your browser's Downloads pop-up (usually in the top-right corner of Edge or Chrome).
2. *Can't see it?* Press **`Ctrl` + `J`** in your browser to open your Downloads list, **or** open **File Explorer** → **Downloads** and double-click **`PigeonLoft-Setup.exe`** *(it may simply show as **`PigeonLoft-Setup`** if Windows hides file extensions)*.

### Step 3: Allow the Windows security warning

> [!IMPORTANT]
> **This warning is expected** when you download PigeonLoft directly from this official page (`github.com/Joerndm/PigeonLoft-releases`). **Never** turn off Windows Defender or your antivirus, and **only** click through this warning if you downloaded the file yourself from the link above.

Because PigeonLoft is a small, independent app without a paid Microsoft code-signing certificate, Windows does not automatically recognize the publisher (especially right after a new release). You will likely see a **large red or blue warning window** saying **"Windows protected your PC"** (and **"Unknown publisher"**).

At first, the only obvious button is **Don't run** — the continue button is hidden until you expand the details:

1. **Do not** click **Don't run**.
2. Click the small link **`More info`** *(or **`Show more details`**)* near the text.
3. Check that the **App** name says **`PigeonLoft-Setup.exe`**.
4. A new button called **`Run anyway`** will now appear next to **Don't run** — click **`Run anyway`**.

```text
+----------------------------------------------------+
|  Windows protected your PC                         |
|                                                    |
|  Microsoft Defender SmartScreen prevented an       |
|  unrecognized app from starting...                 |
|                                                    |
|  More info   <-- 1. Click here first!              |
|                                                    |
|  (After clicking "More info":)                     |
|  App:       PigeonLoft-Setup.exe                   |
|  Publisher: Unknown publisher                      |
|                                                    |
|          [ Run anyway ]      [ Don't run ]         |
|                ^                                   |
|     2. Then click this button                      |
+----------------------------------------------------+
```

### Step 4: Click through the setup wizard

A normal Windows installer window will now open. *(If you are upgrading an existing installation, the installer will automatically skip a couple of these questions.)*

1. **Who to install for** *(if asked)*: click **`Install for me only (recommended)`**. *(No administrator password needed.)*
2. **Language** *(if asked)*: choose your preferred language (**Dansk**, **English**, or **Deutsch**) and click **`OK`**.
3. **Install folder** *(if asked)*: leave the default folder as it is and click **`Next`**.
4. **Start Menu folder** *(if asked)*: leave it as **`PigeonLoft`** and click **`Next`**.
5. **Desktop shortcut**: tick **`Create a desktop shortcut`** if you would like a PigeonLoft icon on your desktop, then click **`Next`**.
6. **Install**: click **`Install`** and wait a few seconds for the progress bar to finish.
7. **Finish**: leave **`Launch PigeonLoft`** checked and click **`Finish`**. PigeonLoft will open automatically!

> [!TIP]
> **How to open PigeonLoft later:** Double-click the **PigeonLoft** icon on your desktop (if you created one), or press the **Windows key** on your keyboard, type **`PigeonLoft`**, and click it. Once installed, you can safely delete `PigeonLoft-Setup.exe` from your **Downloads** folder.

### Updating PigeonLoft later

All of your loft data is preserved automatically on every update.

- **If you have `v1.6.6` or newer:** Open PigeonLoft → **Settings** → **Data (import / export)** → click **Check for updates** → click **Download and install update**. *(You can also tick **Automatically check for updates on startup**.)* When the new installer opens, you may see the same Windows warning — simply repeat [Step 3](#step-3-allow-the-windows-security-warning).
- **If you have `v1.6.5` or older:** Follow Steps 1–4 above **once** to install `v1.6.6` (or newer) on top of your current version. After that, the built-in update checker will work automatically.

<a id="faq-english"></a>

### Common questions & troubleshooting

<details>
<summary><strong>My browser (Edge or Chrome) warned about or blocked the download</strong></summary>

Because the installer is not code-signed, browsers may ask you to confirm the download:

- **Microsoft Edge:** Hover over the blocked download → click **`⋯`** (*More actions*) → **`Keep`** → click **`Show more`** → **`Keep anyway`**.
- **Google Chrome:** Open the Downloads icon (top-right) → click **`Keep`** or **`Download unverified file`**.

Only do this when downloading directly from `github.com/Joerndm/PigeonLoft-releases`.

</details>

<details>
<summary><strong>I clicked the warning, but there is no "Run anyway" button</strong></summary>

On some work/school-managed PCs, or Windows 11 PCs with **Smart App Control** locked in strict enforcement mode, Windows hides the **Run anyway** button for unsigned installers. Do not disable your PC's security settings unless you understand the trade-offs — if you run into this, please leave a message in the [Issues tab](https://github.com/Joerndm/PigeonLoft-releases/issues) with your Windows version and the exact message shown.

</details>

<details>
<summary><strong>Where is my pigeon data saved, and how do I uninstall?</strong></summary>

- **Program files:** `%LOCALAPPDATA%\Programs\PigeonLoft` (if installed for you only).
- **Your loft data (pigeons, photos, backups):** `%APPDATA%\PigeonLoft`. You can also open it inside PigeonLoft via **Settings → Data → Open data folder**.
- **Uninstalling:** Open Windows **Settings → Apps → Installed apps**, find **PigeonLoft**, and click **Uninstall**. Your loft data in `%APPDATA%\PigeonLoft` is **never** deleted when uninstalling.

</details>

<details>
<summary><strong>Optional (advanced): Verify the SHA-256 checksum</strong></summary>

If you want to verify that your downloaded `PigeonLoft-Setup.exe` matches the official file exactly, download `PigeonLoft-Setup.exe.sha256` from the [Releases page](https://github.com/Joerndm/PigeonLoft-releases/releases/latest) into the same folder, open PowerShell in that folder, and run:

```powershell
(Get-FileHash .\PigeonLoft-Setup.exe -Algorithm SHA256).Hash.ToLower()
Get-Content .\PigeonLoft-Setup.exe.sha256
```

Both 64-character hashes must match identically. *(The built-in updater in `v1.6.6`+ checks this automatically before running the installer.)*

</details>

---

## Dansk installationsvejledning

**Krav:** En 64-bit Windows-computer (Windows 10 eller Windows 11).  
**Godt at vide:** Du behøver **ikke** administrator-kodeord, og installationen tager ca. 1 minut. Hvis du opdaterer fra en ældre version, **bliver alle dine duer, stamtavler, billeder og resultater bevaret**. *(Hvis din Windows eller browser står på engelsk, vil knapperne have de engelske navne i guiden ovenfor.)*

<!-- RECENT_UPDATES_DA_START -->
### Nyt i PigeonLoft (seneste opdateringer)

| Version | Dato | Overblik | Hent / Detaljer |
| --- | --- | --- | --- |
| **v1.7.5** *(Nyeste)* | 2026-12-31 | Valgfri sortering på vaccinationsskemaet (sidste 4 cifre, fuldt ringnummer, fødselsår eller land og klub) samt forkortelse af udenlandske ringnumre til DdB-format (CCC-ÅÅ-SSSS) | [Udgivelsesnoter & installationsfil](https://github.com/Joerndm/PigeonLoft-releases/releases/tag/v1.7.5) |
| **v1.7.4** | 2026-12-29 | Beskytter danske klubringe mod udenlandsk omdøbning, tilføjer 1-kliks oprydning af klub-/land-uoverensstemmelse i Datakvalitetstjek og opdaterer dansk foreningsliste til 224 koder fra 2026-oversigten | [Udgivelsesnoter & installationsfil](https://github.com/Joerndm/PigeonLoft-releases/releases/tag/v1.7.4) |
| **v1.7.3** | 2026-12-27 | Komplet dansk foreningsregister med 195 klubber (aktive og nedlagte), officiel 2026-standard for landekoder (§ 33.1, 901–920) og interaktiv styring af lande- og klubkoder i Indstillinger | [Udgivelsesnoter & installationsfil](https://github.com/Joerndm/PigeonLoft-releases/releases/tag/v1.7.3) |
| **v1.7.2** | 2026-12-25 | Kortbaseret Enkelt-/Flere-registrering, ny rækkefølge i Indstillinger, filtrerede tal i Datakvalitetstjek, standardisering af udenlandske ringe, forældrefotos i 1. gen. & landekode på stamtavler | [Udgivelsesnoter & installationsfil](https://github.com/Joerndm/PigeonLoft-releases/releases/tag/v1.7.2) |
| **v1.7.1** | 2026-12-22 | Tilpasning af stamtavler i Indstillinger (løbs-/sundhedsdata, generationer & fotoplacering), fuldbredde Søskende & forbundet Afkomstræ samt rettelser til resultatredigering | [Udgivelsesnoter & installationsfil](https://github.com/Joerndm/PigeonLoft-releases/releases/tag/v1.7.1) |

Se hele opdateringsoversigten på dansk og engelsk i [**CHANGELOG.md**](CHANGELOG.md).
<!-- RECENT_UPDATES_DA_END -->

### Trin 1: Hent installationsfilen

Klik på dette link for at hente den nyeste udgave:

- [**Hent PigeonLoft-Setup.exe**](https://github.com/Joerndm/PigeonLoft-releases/releases/latest/download/PigeonLoft-Setup.exe)

*(Hvis du i stedet åbnede [Releases-siden](https://github.com/Joerndm/PigeonLoft-releases/releases/latest), så rul ned til **Assets** og klik på **`PigeonLoft-Setup.exe`**. Du kan se bort fra `.sha256` og `Source code`.)*

Vent et øjeblik på, at filen (~47 MB) er hentet færdig. Hvis din browser viser en advarsel om, at filen *"ikke hentes ofte"*, kan du se hjælpen under [Min browser advarede om eller blokerede download](#faq-dansk) længere nede.

### Trin 2: Åbn den hentede fil

1. Klik på **`PigeonLoft-Setup.exe`** i browserens download-boks (oftest i øverste højre hjørne af Edge eller Chrome).
2. *Kan du ikke se den?* Tryk **`Ctrl` + `J`** i din browser for at åbne listen over hentede filer, **eller** åbn **Stifinder** → **Overførsler** og dobbeltklik på **`PigeonLoft-Setup.exe`** *(filen kan også blot hedde **`PigeonLoft-Setup`**, hvis Windows skjuler filendelser)*.

### Trin 3: Tillad sikkerhedsadvarslen fra Windows

> [!IMPORTANT]
> **Denne advarsel er helt normal**, når du henter PigeonLoft direkte fra denne officielle side (`github.com/Joerndm/PigeonLoft-releases`). Slå **aldrig** Windows Defender eller dit antivirusprogram fra, og klik **kun** videre, hvis du selv har hentet filen fra linket ovenfor.

Fordi PigeonLoft er et mindre, uafhængigt program uden et betalt Microsoft-kodesigneringscertifikat, genkender Windows ikke udgiveren automatisk (især lige efter en ny version er udgivet). Du vil derfor sandsynligvis se et **stort rødt eller blåt advarselsvindue**, hvor der står **"Windows beskyttede din pc"** (og **"Ukendt udgiver"**).

I første omgang ser du kun knappen **Kør ikke** — knappen til at fortsætte er skjult, indtil du folder detaljerne ud:

1. Klik **ikke** på **Kør ikke**.
2. Klik på det lille link **`Flere oplysninger`** *(eller **`Vis flere detaljer`**)* lige under teksten.
3. Tjek at der ud for **App** står **`PigeonLoft-Setup.exe`**.
4. Nu dukker der en ny knap op, som hedder **`Kør alligevel`**, ved siden af **Kør ikke** — klik på **`Kør alligevel`**.

```text
+----------------------------------------------------+
|  Windows beskyttede din pc                         |
|                                                    |
|  Microsoft Defender SmartScreen forhindrede en     |
|  ukendt app i at starte...                         |
|                                                    |
|  Flere oplysninger   <-- 1. Klik her først!        |
|                                                    |
|  (Når du har klikket på "Flere oplysninger":)      |
|  App:     PigeonLoft-Setup.exe                     |
|  Udgiver: Ukendt udgiver                           |
|                                                    |
|          [ Kør alligevel ]      [ Kør ikke ]       |
|                  ^                                 |
|     2. Klik derefter på denne knap                 |
+----------------------------------------------------+
```

### Trin 4: Følg installationsguiden

Nu åbner det almindelige installationsvindue. *(Hvis du opdaterer en eksisterende installation, springer programmet automatisk et par af punkterne over.)*

1. **Vælg hvem der skal installeres for** *(hvis du bliver spurgt)*: klik på **`Installér kun for mig (anbefales)`**. *(Kræver ikke administrator-kodeord.)*
2. **Sprog** *(hvis du bliver spurgt)*: vælg **`Dansk`** (eller English / Deutsch) og klik på **`OK`**.
3. **Installationsmappe** *(hvis du bliver spurgt)*: lad standardmappen stå som den er, og klik på **`Næste`**.
4. **Start-menu-mappe** *(hvis du bliver spurgt)*: lad den stå som **`PigeonLoft`**, og klik på **`Næste`**.
5. **Genvej på skrivebordet**: sæt flueben i **`Opret genvej på skrivebordet`**, hvis du gerne vil have et PigeonLoft-ikon på skrivebordet, og klik på **`Næste`**.
6. **Installér**: klik på **`Installér`** og vent et par sekunder på, at den grønne bjælke bliver færdig.
7. **Færdig**: lad fluebenet i **`Start PigeonLoft`** blive siddende, og klik på **`Afslut`**. PigeonLoft åbner nu af sig selv!

> [!TIP]
> **Sådan åbner du PigeonLoft fremover:** Dobbeltklik på **PigeonLoft**-ikonet på skrivebordet (hvis du valgte det), eller tryk på **Windows-tasten** på tastaturet, skriv **`PigeonLoft`**, og klik på programmet. Når programmet er installeret, må du gerne slette `PigeonLoft-Setup.exe` fra mappen **Overførsler**.

### Sådan opdaterer du PigeonLoft fremover

Alle dine slagdata bevares automatisk ved hver eneste opdatering.

- **Hvis du har `v1.6.6` eller nyere:** Åbn PigeonLoft → **Indstillinger** → **Data (import / eksport)** → klik på **Søg efter opdateringer** → klik på **Hent og installér opdatering**. *(Du kan også slå **Søg automatisk efter opdateringer ved opstart** til.)* Når det nye installationsprogram starter, kan du få den samme advarsel fra Windows — følg blot [Trin 3](#trin-3-tillad-sikkerhedsadvarslen-fra-windows) igen.
- **Hvis du har `v1.6.5` eller ældre:** Følg Trin 1–4 ovenfor **én gang** for at installere `v1.6.6` (eller nyere) oven på din gamle version. Derefter virker den indbyggede opdatering automatisk.

<a id="faq-dansk"></a>

### Ofte stillede spørgsmål & fejlfinding

<details>
<summary><strong>Min browser (Edge eller Chrome) advarede om eller blokerede download</strong></summary>

Fordi installationsfilen ikke er kodesigneret, kan browseren bede dig bekræfte hentningen:

- **Microsoft Edge:** Hold musen over den blokerede fil → klik på **`⋯`** (*Flere handlinger*) → **`Behold`** → klik på **`Vis flere`** (eller **`Vis mere`**) → **`Behold alligevel`**.
- **Google Chrome:** Åbn download-ikonet øverst til højre → klik på **`Behold`** eller **`Download ubekræftet fil`**.

Gør kun dette, når du henter direkte fra `github.com/Joerndm/PigeonLoft-releases`.

</details>

<details>
<summary><strong>Jeg klikkede på advarslen, men der er ingen "Kør alligevel"-knap</strong></summary>

På nogle arbejds- eller skolecomputere — eller Windows 11-pc'er hvor **Smart App Control** er låst i streng tilstand — skjuler Windows knappen **Kør alligevel** for usignerede programmer. Slå ikke sikkerhedsfunktioner fra, medmindre du ved, hvad det indebærer. Oplever du dette, så opret gerne en besked under [Issues](https://github.com/Joerndm/PigeonLoft-releases/issues) med din Windows-version og den præcise tekst i vinduet.

</details>

<details>
<summary><strong>Hvor gemmes mine duedata, og hvordan afinstallerer jeg?</strong></summary>

- **Selve programmet:** `%LOCALAPPDATA%\Programs\PigeonLoft` (ved installation kun for dig).
- **Dine slagdata (duer, billeder, backups):** `%APPDATA%\PigeonLoft`. Du kan også åbne mappen inde fra PigeonLoft via **Indstillinger → Data → Åbn datamappe**.
- **Afinstallation:** Åbn Windows **Indstillinger → Apps → Installerede apps**, find **PigeonLoft**, og klik på **Afinstaller**. Dine slagdata i `%APPDATA%\PigeonLoft` bliver **aldrig** slettet ved afinstallation.

</details>

<details>
<summary><strong>Valgfrit (avanceret): Tjek SHA-256-tjeksum</strong></summary>

Hvis du vil dobbelttjekke, at den hentede `PigeonLoft-Setup.exe` matcher den officielle fil 100 %, kan du hente `PigeonLoft-Setup.exe.sha256` fra [Releases-siden](https://github.com/Joerndm/PigeonLoft-releases/releases/latest) til samme mappe, åbne PowerShell i mappen og køre:

```powershell
(Get-FileHash .\PigeonLoft-Setup.exe -Algorithm SHA256).Hash.ToLower()
Get-Content .\PigeonLoft-Setup.exe.sha256
```

Begge koder på 64 tegn skal være helt ens. *(Den indbyggede opdatering i `v1.6.6`+ tjekker dette automatisk, før installationen startes.)*

</details>

---

## Feedback & Issues / Hjælp og fejlmelding

If you get stuck, spot a bug, or have a suggestion, please open an issue in the [**Issues** tab](https://github.com/Joerndm/PigeonLoft-releases/issues) *(Danish or English are both welcome)*.

## Source Code & Distribution Notice

This repository contains **binary installer distributions only**; the PigeonLoft source code is maintained privately.
