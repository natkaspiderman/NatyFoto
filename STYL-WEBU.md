# Jak se dělá tenhle typ webu

Návod pro úpravy a nový vzhled fotografického portfolia s vestavěným editorem. Popisuje, **jak je web postavený** (to se nemění) a **jak vypadá teď** (to se může přestylovat podle nových návrhů, třeba z Pinterestu).

Shrnutí: vzhled (barvy, písmo, rozvržení, efekty) se dá změnit skoro celý. Architektura musí zůstat: obsah v `content.json`, vykreslování v `site.js` a editor, který používá tutéž stránku.

---

## 1. Pevná pravidla (neměnit)

| Pravidlo | Proč |
|---|---|
| **Žádné knihovny, žádný build, žádný framework.** Jen `index.html`, `style.css`, `site.js`. | Web běží na GitHub Pages tak, jak leží ve složce. Editor zapisuje přímo do repozitáře, žádný build mezi tím není. |
| **Všechno, co jde upravit, je v `content.json`.** | Editor ukládá jen tento soubor (a fotky). Text napsaný natvrdo v HTML nebo JS editor nezmění. |
| **Texty se kreslí přes `text()`, fotky přes `frame()`.** | Tyhle dvě funkce v editoru udělají z textu editovatelné pole a z fotky slot s tlačítkem „Vyměnit“. |
| **`index.html` je prázdná kostra.** Obsah dodává `site.js`. | Stejnou kostru má `admin/index.html`. Obě musí mít stejná `id` (`brand`, `nav`, `nav-cta`, `hero`, `sections`, `foot`). |
| **Content-Security-Policy se nevypíná.** | Viz kapitola 6: kvůli ní nejde použít Google Fonts, CDN, inline `<style>`/`<script>` ani atribut `style=""`. |
| **Žádné `innerHTML` s obsahem.** Jen `el()` + `textContent`. | Text z editoru se nikdy nevkládá jako HTML. |
| **Odkazy jen přes `safeUrl()` / `mailUrl()` / `instagramUrl()`.** | Do `href` se dostane jen `https://`, `mailto:` nebo `#kotva`. |

---

## 2. Jak je to poskládané

```
index.html        prázdná kostra: header.top, main > section#hero + div#sections, footer#foot
style.css         veškerý vzhled webu (a základ i pro editor)
site.js           načte content.json a vykreslí stránku; v editoru totéž, jen s háčky na úpravy
content.json      všechen obsah
photos/           fotky z editoru: <id>.jpg (max 2200 px) a <id>-s.jpg (náhled, max 900 px)
admin/            editor: stejná kostra + admin.js (úpravy, publikování) + admin.css (lišty, tlačítka)
dev-server.js     místní náhled: node dev-server.js → http://localhost:8080 a /admin/
```

### Tok vykreslení (`site.js`)

1. `load()` stáhne `content.json`.
2. `render()` zavolá postupně:
   - `renderChrome()`: logo, menu (z `label` viditelných sekcí), tlačítko Kontakt vpravo nahoře, patička;
   - `renderHero()`: úvodní blok s fotkou na pozadí, pozdravem, jménem, textem a tlačítkem na kontakt;
   - `renderSections()`: pro každou sekci hlavička (label, nadpis, poznámka) a pak tělo podle typu z objektu `TYPES`.
   - Malý skript na konci `site.js` přidává hlavičce třídu `is-solid`, jakmile se stránka odroluje (průhledná nad hero, pak plná).
3. V editoru je `state.edit` nastavený na háčky z `admin.js` a stejné funkce pak:
   - `text(...)` → `contentEditable` s placeholderem;
   - `frame(...)` → slot s tlačítky Nahrát/Vyměnit/✕;
   - `state.edit.item(...)` → lišta ↑ ↓ Vyměnit ✕ u položky;
   - `state.edit.adder(...)` / `photoAdder(...)` → dlaždice „+ Přidat…“;
   - `state.edit.section(...)` → lišta sekce (posun, skrýt, smazat).

### Datový model (`content.json`)

```jsonc
{
  "settings": { "brand", "title", "description", "email", "instagram", "copyright" /* {year} se nahradí rokem */ },
  "hero":     { "tag", "title1", "title2", "name" /* akcentem za title2 */, "lead", "button", "photo" /* {src, thumb, w, h} nebo null */ },
  "sections": [
    { "id", "type": "gallery",  "visible", "label", "title", "note", "items": [{ "title", "cat", "src", "thumb", "w", "h" }] },
    { "id", "type": "projects", "visible", "label", "title", "note", "items": [{ "title", "date", "note", "text", "tags" /* "a, b, c" */, "photos": [foto…] }] },
    { "id", "type": "text",     "visible", "label", "title", "note", "body", "photo" },
    { "id", "type": "contact",  "visible", "label", "title", "note", "text" /* e-mail a IG bere ze settings */ }
  ]
}
```

- Sekce typu `contact` se v menu nezobrazuje jako odkaz, ale jako tlačítko (`#nav-cta`) vpravo nahoře.
- Kategorie galerie (`cat`) tvoří filtr samy, ten se objeví od dvou kategorií.
- Víceřádkové texty (`lead`, `note`, `body`, `text`) se zobrazují s `white-space: pre-line`, takže Enter v editoru = nový řádek na webu.

---

## 3. Současný vizuální styl: „tmavé portfolio s reflektorem“

Charakter: tmavý, elegantní, fotky na prvním místě. Velký úvodní blok přes celou šířku se ztmavenou fotkou a textem na středu, pod ním galerie typu masonry (každá fotka si drží svůj poměr stran). Úzké tučné písmo VELKÝMI PÍSMENY, jedna teplá pískově béžová akcentová barva (jméno v hero, popisky, focus). Tlačítka jsou hranatá s tenkým rámečkem. Předloha: `web.jpg` (jen pro inspiraci, v `.gitignore`, na web se nenahrává).

### 3.1 Tokeny (`:root` ve `style.css`)

Všechny barvy a rozměry jdou přes proměnné. **Nový vzhled = začít tady.** `admin.css` používá tytéž proměnné, takže se editor přebarví sám.

| Token | Teď | Význam |
|---|---|---|
| `--bg` | `#0d0e0f` | pozadí stránky (téměř černá) |
| `--bg-rgb` | `13, 14, 15` | totéž jako `--bg` v číslech, pro poloprůhledné vrstvy: `rgba(var(--bg-rgb), .8)` |
| `--bg-2` | `#121315` | pozadí každé druhé sekce |
| `--panel` | `#191a1c` | prázdné rámy fotek, dialogy, přihlášení |
| `--line` | `rgba(255,255,255,.14)` | jemné linky (1 px) |
| `--line-strong` | `rgba(255,255,255,.5)` | rámečky tlačítek a aktivního filtru |
| `--text` | `#f2f0eb` | hlavní text (teplá bílá) |
| `--muted` | `#a09d96` | vedlejší text |
| `--accent` | `#d8c09c` | jediná výrazná barva: jméno v hero, popisky sekcí, kategorie, čísla projektů, focus |
| `--on-accent` | `#141414` | text na akcentovém pozadí |
| `--display` | **Saira Semi Condensed** (vlastní soubory ve `fonts/`), záložně Bahnschrift / Avenir Next Condensed / Arial Narrow | nadpisy, logo, menu, tlačítka, popisky |
| `--sans` | Segoe UI / system-ui / Helvetica Neue / Arial | běžný text |
| `--pad` | `clamp(16px, 3vw, 40px)` | nejmenší vodorovný okraj |
| `--gap` | `clamp(10px, 1.5vw, 22px)` | mezery mezi fotkami v galerii |
| `--wide` | `1560px` | max. šířka obsahu |
| `--side` | vypočítané | vodorovný okraj, který zároveň drží obsah v `--wide` (pozadí sekcí jdou přes celou šířku) |

Natvrdo zůstalo jen: barva textu `.hero .lead` (`rgba(242,240,235,.78)`), barvy spotlight přechodu v `.hero` (`#2a2b2e`, `#17181a`), červená u tlačítka smazat v `admin.css`, `<meta name="theme-color">` v obou HTML a barvy ve `favicon.svg`.

**Písmo:** Saira Semi Condensed leží ve `fonts/` jako `.woff2`, takže vypadá všude stejně (Windows, Mac, Android, iPhone). Řezy 400, 500 a 600, každý rozdělený na latinku a rozšířenou latinku s českými znaky (`unicode-range`), prohlížeč stáhne jen to, co stránka použije (asi 15–18 kB na soubor). Licence SIL OFL je v `fonts/OFL.txt` a musí zůstat u písma. Pravidla `@font-face` jsou úplně nahoře ve `style.css`. Jiné písmo: dát jeho `.woff2` do `fonts/`, přepsat `@font-face` a první jméno v `--display`. Tučnější řez (700) ve složce není, proto nikde nepoužívat `font-weight` nad 600 (prohlížeč by tučnost jen napodobil). Systémová úzká písma v `--display` jsou jen záloha, než se soubor načte, a k tomu slouží i `font-stretch: 85%`.

### 3.2 Typografie

- **Nadpisy** (`h1`–`h3`, logo, čísla projektů): `--display`, polotučné (600), VELKÁ PÍSMENA, řádkování `1.04`, `text-wrap: balance`. Velikosti přes `clamp()`: `h1 44→96 px`, `h2 32→58 px`, `h3 22→30 px`, kontakt `h2` až 96 px.
- **Hero nadpis má dva řádky**: `title1` (pozdrav) a `title2` + `name`, kde `name` je akcentem („TADY **NATY**“).
- **Popisky** (`.tag`, `.chip`, `.pill`, menu, patička, `figcaption`…): `--display`, 13 px, `letter-spacing: .14em`, VELKÁ PÍSMENA. Jedna sdílená skupina selektorů nahoře ve `style.css`.
- **`.tag`** (label sekce, podtitul v hero) je akcentem a má po stranách dvě krátké linky (`::before`, `::after`).
- **Odstavce**: `.lead` ztlumený, max. 62 znaků; `.prose` (O mně) tenký a větší, max. 60 znaků. Základ 16 px / 1.65.

### 3.3 Prvky, které dělají styl

- **Hlavička**: `position: fixed`, nejdřív průhledná nad hero; po odrolování (`.is-solid`) dostane tmavé pozadí s `backdrop-filter: blur`, spodní linku a zmenší se. Rozložení: logo vlevo, menu na středu, tlačítko Kontakt vpravo.
- **Logo**: text z nastavení s velkým prostrkáním a malým „objektivem“ před ním (kroužek s akcentovou tečkou, `.brand::before`).
- **Hero**: fotka přes celou plochu, ztmavená vrstvou `rgba(var(--bg-rgb), .55)` a přechody nahoře (kvůli menu) a dole (do pozadí stránky). Bez fotky je vidět tmavý „reflektor“ (radiální přechod). Text na středu: podtitul, pozdrav, jméno, odstavec, tlačítko s ikonou obálky, které vede na sekci Kontakt. Při načtení prvky jemně vyjedou (`@keyframes rise`), v editoru je to vypnuté.
- **Hlavička sekce** (`.sec-head`): na středu, akcentový label mezi linkami, velký nadpis, ztlumená poznámka. Nadpis a poznámka se na webu nezobrazí, když jsou prázdné.
- **Galerie (masonry)**: CSS `columns: 5 230px` (max. 5 sloupců, na mobilu 2), fotky si drží poměr stran z `w`/`h`. Pořadí jde po sloupcích shora dolů. Filtr nad galerií: textová tlačítka na středu, aktivní má tenký rámeček. Název a kategorie fotky se ukážou přes spodní přechod až při najetí myší (v editoru jsou vždy pod fotkou). Prázdné rámy mají střídavé poměry (`:nth-child`), aby i prázdná galerie vypadala jako masonry.
- **Tlačítka** (`.pill`): hranatá (`border-radius: 2px`), tenký světlý rámeček, při najetí akcentem. `.pill-solid` = plný akcent s tmavým textem.
- **Rámy fotek** (`.frame`): při najetí zvětšení `scale(1.04)` a lehké zesvětlení, kurzor lupa. Prázdný rám = panel s tenkým křížkem a popiskem.
- **Projekty**: vlevo velké akcentové číslo, linka a datum, pod tím název, poznámka, text a štítky (hranaté `.chip`); vpravo fotky ve 3 sloupcích. Bez fotek jde text přes celou šířku (`.project-solo`).
- **O mně**: fotka vlevo (4/5), text vpravo; bez fotky text na středu.
- **Kontakt**: vše na středu, největší nadpis na stránce, tlačítko s e-mailem (plné) a Instagram (obrysové).
- **Střídání pozadí**: každá druhá sekce má `--bg-2`.
- **Lightbox**: nativní `<dialog>`, téměř černé pozadí, hranatá tlačítka `← → ✕`, popisek „Název / Kategorie“ a čítač `03 / 12`. Šipky na klávesnici fungují.
- **Pohyb**: krátké přechody (barvy 0.15 s, zoom fotky 0.6 s, hlavička 0.25 s). `prefers-reduced-motion` vypne přechody i animace.

### 3.4 Responzivita

- **≤ 900 px**: projekty v jednom sloupci (fotky pod textem); O mně v jednom sloupci s fotkou max. 420 px.
- **≤ 720 px**: menu se skryje (zůstane logo a tlačítko Kontakt); lightbox má šipky dole.
- **≤ 560 px**: galerie má 2 sloupce s menšími mezerami, fotky projektů 2 sloupce.
- Jinak galerie řeší počet sloupců sama (`columns: 5 230px`).

---

## 4. Jak předělat vzhled podle nových návrhů

Postup, když přijdou návrhy (Pinterest, screenshoty):

1. **Rozebrat návrh na tokeny.** Pozadí, text, ztlumený text, linky, akcent, písma, okraje, max. šířka. Přepsat `:root` (včetně `--bg-rgb` a `--on-accent`), pak zbytek natvrdo zapsaných barev ze seznamu v 3.1, `theme-color` a favicon.
   - Světlý web: `color-scheme: light`, a hlídat, že `--line` bude tmavá (`rgba(0,0,0,.12)`) a text na akcentu bude čitelný.
2. **Písmo.** Jen lokální soubory: dát `.woff2` do složky (např. `fonts/`) a `@font-face` do `style.css`. Google Fonts a jiné CDN zablokuje CSP. Ověřit licenci písma.
3. **Rozvržení po blocích.** Každý blok má svou CSS sekci a své místo v `site.js`:
   - header → `.top`, `renderChrome()`;
   - hero → `.hero*`, `renderHero()`;
   - galerie → `.grid`, `.shot`, `.filters`, `TYPES.gallery`;
   - projekty → `.projects`, `.project*`, `.strip`, `TYPES.projects`;
   - text/O mně → `.about`, `.prose`, `TYPES.text`;
   - kontakt → `.sec-contact`, `TYPES.contact`;
   - patička → `.foot`.
   Většinu změn jde udělat jen v CSS. Do `site.js` sáhnout, až když se mění pořadí nebo struktura prvků (např. jiná skladba hero, masonry místo mřížky).
4. **Když návrh potřebuje nový obsah** (další text, druhá fotka, odkaz…): přidat klíč do `content.json`, vykreslit ho přes `text()`/`frame()`, a když jde o nový typ sekce, zapsat ho i do `addSection()` v `admin/admin.js` (nabídka + výchozí prázdná data).
5. **Zkontrolovat editor** (kapitola 5).
6. **Otestovat** (kapitola 7).

### Co z Pinterestu jde a co ne

- ✅ Barvy, písma, velikosti, mezery, linky, zaoblení, mřížky, masonry, asymetrie, velké fotky přes celou šířku, překrývání textu přes fotku, poměry stran, hover efekty, jemné animace v CSS.
- ⚠️ Animace při scrollu: jen čistým JS v `site.js` (`IntersectionObserver`), bez knihoven, s `prefers-reduced-motion`, a v editoru vypnuté (`if (state.edit)`).
- ⚠️ Vícestránkový web: dnes je to jedna stránka s kotvami. Další stránky = větší přestavba renderu i editoru, je potřeba to rozmyslet zvlášť.
- ❌ Vložená videa z YouTube/Vimea, mapy, externí widgety, Instagram feed, formulář s odesíláním: CSP a „žádný server“ je nepustí bez změny architektury.
- ❌ Text zapečený do obrázků nebo napsaný natvrdo v HTML: nešel by upravit v editoru.

---

## 5. Aby editor fungoval i po přestylování

Editor je tatáž stránka s `admin.css` navrch. Při změně vzhledu hlídat:

- **Třídy, na které `admin.css` míří**: `.grid`, `.shot`, `.strip`, `.projects`, `.project`, `.frame`, `.hero-photo`, `.pill-solid`, `.sec-head`. Když se přejmenují nebo se změní jejich struktura, upravit i `admin.css` (umístění lišt `.ed-tools`, dlaždice `.ed-add`).
- **`.grid > .ed-add`** je v masonry galerii další blok ve sloupci (`break-inside: avoid`, stejná spodní mezera `--gap`). Když se změní galerie, změnit to i tady.
- **Popisky fotek v galerii** jsou na webu přes fotku a ukážou se při najetí myší; v editoru je `admin.css` vrací pod fotku (`.editing .shot figcaption`), aby šlo psát. Při změně galerie hlídat obojí.
- **Hlavička je `position: fixed`** nahoře. Lišta s tlačítkem „Nahrát fotku“ u hero je proto posunutá dolů (`.hero-photo > .ed-tools { top: 96px }`). Když se změní výška hlavičky, upravit i tohle.
- **Animace při načtení hero** je v editoru vypnutá (`.editing .hero-body > *`), protože se stránka po každé změně překreslí.
- **V editoru se zobrazují i prázdná nepovinná pole** (`if (state.edit || p.note)`). Návrh musí snést prázdné texty s placeholderem i prázdné rámy fotek.
- **Odkazy se v editoru kreslí jako `<span>`** místo `<a>` (tlačítko v hero, e-mail), aby klik do textu nikam neodvedl. Styl proto musí fungovat na `.pill` bez ohledu na tag.
- **Spodní lišta editoru** je `position: fixed` a `body.editing` má spodní odsazení. Nic na webu nesmí být fixně dole, jinak se to s lištou překryje.
- **Překryvy přes fotky** (přechody, `::after`) musí mít `pointer-events: none`, jinak zablokují tlačítka Vyměnit/✕.
- **Skrytá sekce** v editoru je poloprůhledná (`section.is-hidden`). Nový styl to nesmí přebít.

---

## 6. Bezpečnost a CSP

Hlavička v `index.html`:

```
default-src 'self'; img-src 'self' blob: data:; style-src 'self'; script-src 'self';
connect-src 'self'; base-uri 'none'; form-action 'none'
```

Z toho plyne:

- Styly jen v `style.css` (a `admin.css`). Žádné `<style>` v HTML ani atribut `style="…"`. Nastavení přes `element.style.x = …` v JS projde, ale lepší je přepínat třídy.
- Skripty jen jako soubory. Žádné `onclick=""` v HTML.
- Písma, obrázky a ikony jen ze stejné domény. Ikony nejlépe jako znaky (`→ ✕ +`) nebo inline SVG vytvořené v JS.
- `admin/index.html` má navíc `connect-src https://api.github.com` a `noindex`. Kostru obou HTML držet stejnou.

---

## 7. Kontrola před publikováním

```powershell
node dev-server.js
```

- [ ] `http://localhost:8080`: web s reálným obsahem, bez chyb v konzoli.
- [ ] Prázdný stav: sekce bez fotek, prázdná galerie, chybějící e-mail/IG. Nic se nerozpadne.
- [ ] Dlouhé texty: dlouhý nadpis, dlouhý název fotky, hodně štítků.
- [ ] Mobil (375 px), tablet (768 px), široký monitor (> 1360 px).
- [ ] Lightbox: otevření, šipky, Esc, klik mimo fotku.
- [ ] Filtr galerie (aspoň dvě kategorie).
- [ ] `http://localhost:8080/admin/`: klik do textů, přidání a výměna fotky, posun ↑↓, skrytí sekce, nová sekce každého typu, Publikovat (místně zapisuje do složky).
- [ ] Klávesnice: Tab ukáže focus (`:focus-visible` akcentem), tlačítka mají `aria-label`.
- [ ] `prefers-reduced-motion`: animace vypnuté.
- [ ] Kontrast textu a `--muted` na pozadí je čitelný.

---

## 8. Rychlá mapa: „chci změnit X“

| Chci změnit | Kde |
|---|---|
| barvy, písmo, okraje, šířku | `:root` ve `style.css` (+ zbytek natvrdo podle 3.1, `theme-color`, favicon) |
| velikost nadpisů | `h1, h2, h3` a `.sec-contact h2` ve `style.css` |
| styl malých popisků | sdílená skupina `.tag, .chip, .note, .pill, …` ve `style.css` |
| tlačítka | `.pill`, `.pill-solid` |
| úvodní blok | `.hero*` + `renderHero()` |
| počet sloupců galerie | `.grid { columns }` (+ `@media (max-width: 560px)`) |
| vzhled projektů | `.project*`, `.strip` + `TYPES.projects` |
| menu a patičku | `.top`, `nav`, `.foot` + `renderChrome()` |
| nový typ sekce | `TYPES` v `site.js` + `addSection()` v `admin.js` + CSS |
| výchozí texty | `content.json` (nebo v editoru) |
| velikost nahrávaných fotek | `FULL` / `THUMB` v `admin/admin.js` |
