# Drobné památky

Statická archivační verze webu [drobnepamatky.cz](https://www.drobnepamatky.cz/) – komunitní databáze drobných sakrálních a profánních památek v České republice (kapličky, kříže, boží muka, smírčí kameny apod.).

## O projektu

Cílem je vytvořit dlouhodobě životaschopnou statickou kopii dat z původního webu, hostovanou na GitHub Pages. Obsah (texty i fotografie) je se souhlasem autorů původního webu volně dostupný a zde slouží především k archivačním účelům.

> **Zdroj dat:** [drobnepamatky.cz](https://www.drobnepamatky.cz/) – komunitní projekt mapující drobné památky v ČR.
> Tento repozitář není oficiálním produktem autorů původního webu; jde o nezávislou statickou archivační kopii.

## Dlouhodobá vize

Z tohoto repozitáře se má postupně stát veřejný frontend původního webu – data i mapa staticky na GitHub Pages, na VPS zůstane pouze administrační rozhraní Drupalu, odkud se budou data periodicky exportovat sem. Cíl: oddělit dlouhodobou archivační vrstvu (rychlou, levnou, prakticky nesmrtelnou) od redakčního rozhraní, které lze kdykoli nahradit bez rizika ztráty veřejně dostupných dat.

## Technologie

- [Leaflet](https://leafletjs.com/) – interaktivní mapa
- [Leaflet.glify](https://github.com/robertleeplummerjr/Leaflet.glify) – WebGL renderer pro vykreslení všech ~81k bodů bez clusteringu
- [MiniSearch](https://github.com/lucaong/minisearch) – fulltextové vyhledávání v prohlížeči
- Mapové podklady: OpenStreetMap, OpenTopoMap, WMS [ČÚZK Ortofoto](https://geoportal.cuzk.cz/)
- Data ve formátu **GeoJSON**, statický hosting na **GitHub Pages**

## Spuštění lokálně

Statická stránka – stačí libovolný HTTP server v adresáři projektu:

```bash
python3 -m http.server 8000
# nebo
npx serve .
```

Otevřít [http://localhost:8000](http://localhost:8000).

## Aktualizace dat ze zdroje

Vlastní snapshot z produkční Drupal databáze (vyžaduje SSH přístup na VPS + `.env` s DB credentials, viz [AGENTS.md](AGENTS.md)):

```bash
bash scripts/sync-from-source.sh            # full sync (hodiny, GB)
bash scripts/sync-from-source.sh --limit 50 # pilot (50 záznamů)
```

Skript přes SSH tunel stáhne aktuální data, vygeneruje JSON/GeoJSON do `data/`, dotáhne nové JPG fotky a vygeneruje AVIF náhledy (inkrementálně — pomocí `data/thumbs-manifest.json` jako diff base). Po proběhnutí zkontrolujte `git diff data/` a manuálně commitněte.

Pro deploy na `gh-pages` po commitu: `bash scripts/deploy.sh`.

## Velikost webu

GitHub Pages povoluje publikovaný web do velikosti [1 GB](https://docs.github.com/en/pages/getting-started-with-github-pages/github-pages-limits). Po synchronizaci z 28. 12. 2026 má web **983 MB**, zbývá tedy asi 17 MB. Za předchozí půlrok přibylo 1 162 památek a web narostl zhruba o 15 MB, takže při stejném tempu dojde místo přibližně v polovině roku 2027.

| Část webu | Velikost | Podíl |
|---|---|---|
| Náhledy fotek (`data/thumbs/`, 114 030 souborů) | 612 MB | 62 % |
| Stránky památek (`pamatka/`, 83 318 souborů) | 275 MB | 28 % |
| Detaily památek pro mapu (`data/details/`) | 39 MB | 4 % |
| Vyhledávací index, body mapy, seznam náhledů, sitemapy | asi 56 MB | 6 % |

Náhledy jsou ve formátu AVIF, mají nejvýše 250 px na delší straně a kvalitu 50. Fotky v plném rozlišení zůstávají na původním webu, na který vede odkaz u každé památky.

### Jak web zmenšit

| Možnost | Úspora | Cena |
|---|---|---|
| Nenasazovat `data/thumbs-manifest.json` | 12 MB | žádná, web ho nečte, potřebuje ho jen synchronizace |
| Odstranit z náhledů metadata (Exif) | asi 36 MB | žádná viditelná, náhledy se musí jednou vygenerovat znovu |
| Kvalita náhledů 45 místo 50 | asi 130 MB včetně metadat | mírně měkčí obraz, při srovnání viditelné i na běžných fotkách |
| Kvalita náhledů 40 | asi 235 MB | znatelně rozmazanější kámen a nápisy |
| Kvalita náhledů 35 | asi 300 MB | viditelná ztráta detailů |
| Vypustit ze stránek památek strukturovaná data `BreadcrumbList` | asi 27 MB | méně informací pro vyhledávače |
| Úspornější formát `data/pamatky.geojson` | asi 8 MB | úprava načítání mapy |

**Rozhodnutí (28. 12. 2026):** náhledy zatím zůstávají v kvalitě 50. Kvalita 45 je přijatelná, ale rozdíl je vidět i na běžných fotkách, takže se použije, až bude místo opravdu potřeba.

**Doporučený další krok:** první dvě možnosti z tabulky. Kvalitu nezhorší a dohromady ušetří asi 48 MB.

## Struktura

```
.
├── index.html          # vstupní stránka s mapou
├── src/                # JS moduly
├── assets/             # CSS, statické soubory
├── data/               # GeoJSON s body památek
└── README.md
```

## Stav projektu

Plně funkční mapa s ~81 000 reálnými záznamy památek importovanými z databáze původního webu. Detail panel s fotogalerií, fulltextové vyhledávání, hluboké odkazy na konkrétní památku (`/pamatka/<nid>-<slug>/`). Aktivní vývoj – viz [otevřené issues](https://github.com/kratocz/drobne-pamatky/issues).

## Analytika

Web používá [Cloudflare Web Analytics](https://www.cloudflare.com/web-analytics/) — cookie-less,
GDPR-friendly, bez consent banneru. Beacon token se vkládá při buildu z env proměnné
`CF_BEACON_TOKEN` (lokálně `.env`, v CI GitHub variable). Při forku bez vlastního tokenu se
analytika prostě nevloží — repo funguje out-of-box.

## Plánovaná vylepšení a hlášení chyb

Úkoly, nápady a bugy jsou vedeny jako [GitHub Issues](https://github.com/kratocz/drobne-pamatky/issues). Pokud narazíte na problém, máte návrh na vylepšení nebo se chcete na něčem podílet, založte (nebo si vyberte) issue tam – diskuse probíhá u konkrétního ticketu.

## Licence

Data památek pocházejí z [drobnepamatky.cz](https://www.drobnepamatky.cz/) a podléhají licenci tamních autorů. Kód tohoto repozitáře je pod licencí MIT – viz [LICENSE](LICENSE).

## Autor archivační větve

**Petr Kratochvíl** · [krato.cz](https://krato.cz) · [krato@krato.cz](mailto:krato@krato.cz)

Tento repozitář je nezávislá archivační iniciativa – není oficiálním produktem autorů původního webu drobnepamatky.cz, kteří jsou tvůrci samotných dat a fotografií.
