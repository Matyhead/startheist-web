# startheist.com

Web hry **Hush Heist**: popis hry, videa ze hry a stažení dema pro Windows a Mac.

Statická stránka bez build kroku (`styles.css`, `main.js`, média v `assets/`), ve dvou jazycích:

- `index.html` je česká verze (`/`),
- `en/index.html` je anglická verze (`/en`).

Obě stránky mají stejnou strukturu, stejné třídy a sdílí `styles.css`, `main.js` i média, takže
**změna obsahu se dělá v obou souborech**. Kde je ve hře vidět text (plán loupeže, noviny,
počítač ochranky, nástěnka v hospodě, šéfův obchod...), má anglická stránka vlastní snímek
s příponou `_en` (`news_en.mp4`, `ui_planning_en.jpg` atd.), natočený ze hry v angličtině.

Jazyk: kořen `/` má v `<head>` krátký skript, který prohlížeč bez češtiny a slovenštiny
v `navigator.languages` přesměruje na `/en`. Přepínač EN/CZ v liště (a odkaz v patičce)
si volbu uloží do `localStorage` (`hh-lang`) a ta má přednost. Roboti se nepřesměrovávají,
obě verze se navzájem odkazují přes `hreflang` (`x-default` je angličtina).

Vercel ji servíruje tak, jak je (nastavení v `vercel.json`).

## Fáze webu: playtest, nebo Již brzy na Steamu

Jediné místo je `config.js` (načítá ho `<head>` obou stránek):

- `phase: "playtest"`: odznak INTERNÍ PLAYTEST, hlavní tlačítko Stáhnout demo (playtest), návod pro testery.
- `phase: "soon"`: odznak JIŽ BRZY NA STEAMU, hlavní tlačítko Přidat do přání (Steam), demo zůstane
  ke stažení jako vedlejší možnost. Do `steam` patří adresa stránky hry na Steamu, bez ní se tlačítka
  Steamu schovají.
- `feedback`: odkaz pro zpětnou vazbu (Discord, formulář). Prázdný = text „napiš tomu, kdo tě pozval“.

V HTML se obsah pro jednotlivé fáze označuje třídami `if-playtest` a `if-soon`.
- `press`, `discord`: e-mail pro média a pozvánka na Discord pro media kit `/press`. Prázdné = řádky
  s kontaktem se v media kitu schovají (`press.js`, atribut `data-need`).

## Media kit `/press`

Stránka pro novináře a tvůrce (`press/index.html`, `press.css`, `press.js`, soubory v `assets/press/v2/`,
balík `assets/press/v2/hush-heist-presskit.zip`). Po změně textů v `assets/press/v2/` přebalit ZIP:

```bash
cd assets/press/v2 && zip -X -r hush-heist-presskit.zip README.txt fact_sheet.txt logo keyart screenshots cutouts gifs
```

## Administrace `/admin`

Soukromý přehled projektu pro majitele (plán, rozhodnutí, dokumenty, balíčky assetů), přihlášení heslem.
Tohle repo je veřejné, proto obsah administrace **není tady**: stránka (`admin/`) je jen zobrazení
a funkce Vercelu v `api/admin/` čtou soukromé repo hry přes GitHub API. Bez proměnných prostředí
administrace nic neukáže.

Proměnné (Vercel › Settings › Environment Variables, Production, pak Redeploy):

| Proměnná | Hodnota |
|---|---|
| `ADMIN_PASSWORD` | heslo aspoň 20 znaků, vygenerované (`openssl rand -base64 24`) a uložené ve správci hesel |
| `ADMIN_SECRET` | náhodný řetězec aspoň 32 znaků (`openssl rand -hex 32`) |
| `GITHUB_TOKEN` | fine-grained token jen pro čtení repa hry (Contents a Metadata: Read-only) |
| `GITHUB_REPO`, `GITHUB_BRANCH` | volitelné (výchozí repo hry a `main`) |

Přihlášení je podepsaná cookie na 30 dní, změna hesla nebo `ADMIN_SECRET` odhlásí všechna zařízení.
Číst jde jen `docs/**` (markdown, JSON, obrázky) a `CLAUDE.md` repa hry a releasy se štítkem `assets-*`.

## Stažení dema

Tlačítka na webu vedou na nejnovější release tohoto repa:

- Windows: `https://github.com/Matyhead/startheist-web/releases/latest/download/HushHeist-demo.zip`
- Mac: `https://github.com/Matyhead/startheist-web/releases/latest/download/HushHeist-mac.zip`

Datum a velikost obou verzí si web načte z GitHub API. Na Macu je hlavní (zlaté) tlačítko
verze pro Mac.

Nová verze se vydá z repa hry skriptem `tools/publish_demo.sh` (export pro Windows i Mac
a nový release s oběma zipy). Web se kvůli tomu měnit nemusí.

## Vzhled a média (V2)

Od 26. 12. 2026 web vypadá jako V2 hry: každá sekce je kus látky (`.patch--red`, `--navy`, `--kraft`…),
kraj je ustřižený zoubkovými nůžkami a sešitý, navigace má zip, který ukazuje, kolik stránky je
za tebou. Písma (`hush_cut`, `hush_text`), textury, samolepky, postavy i videa jsou ze hry a leží
v `/assets/v2`. Vznikají v repu hry ve složce `v2/tools`:

- úvodní smyčka na šířku a na výšku, kočka a loutky na průhledném pozadí: `web_hero.gd`
  (`--layout=web_wide|web_tall`, `--cat`, `--puppets`),
- osm scének ze hry: `web_scenes.sh film SNÍMKY scéna…`, smyčky a GIFy pro Steam `web_encode.sh`,
- samolepky smyslů a nástrojů: `render_ui_icons.gd --size=384`, fotky míst `render_postcards.gd --width=`.

Textury (`felt_over.avif`, `card_over.avif`) jsou černá vlákna s průhledností přes `background-color`.
Nepoužívat `background-blend-mode`: Safari na iPhonu ho u velkých ploch vynechá a texty nejsou vidět
(hlášeno 26. 12.). Obsah nesmí být před najetím neviditelný, `.reveal` ho jen posouvá.

Stránka si hraje: posuvník „Jak nahlas to řekne?“ má dosahy ze hry (šepot 3, řeč 9, křik 13)
a kdo scrolluje moc rychle, na toho nejvýš dvakrát za návštěvu vykoukne kočka. S omezenými
animacemi v systému se nic nehýbe.

Trailer na stránce není, protože ukazuje starou podobu hry. Přehrávač v `main.js` zůstal: až bude
trailer z V2, stačí vrátit tlačítko s `data-trailer` a `<div class="lightbox" id="trailer" hidden>`.
Staré obrázky a videa v `assets/img`, `assets/video` a `assets/press` (mimo `v2`) stránka nepoužívá.

Demo ke stažení je pořád verze před předělávkou, píše to rámeček u tlačítek a otázka v dotazech.
Až vyjde demo z V2, obojí smazat.

## Lokální náhled

```bash
python3 -m http.server 8765 --directory .
```

Česká verze je na `http://localhost:8765/` (prohlížeč bez češtiny přesměruje na `/en/`),
anglická na `http://localhost:8765/en/`.
