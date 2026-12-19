# CLAUDE.md – Evidence oprávnění techniků (opravneni)

> Řídí se globálními pravidly (C:\Projekty\pravidla\PRAVIDLA.md, skill vyvoj-appky-zaklad). Na začátku sezení: git pull, přečti tento soubor (a ZADANI.md) a potvrď řádkem „✅ Řídím se: pravidla vX + skill vyvoj-appky-zaklad“. Historie etap je v HISTORIE.md – čti jen když je potřeba.

## Zadání

PWA pro přehled a hlídání profesních oprávnění techniků HVAC firmy: kdo má jaké oprávnění, do kdy platí, co propadá a co je objednané; doklady (foto/PDF) s historií, e-mailová upozornění v předstihu, AI vyčtení dokladu.

**Hotovo** = kritéria v `ZADANI.md` §1 (zadání 16. 11. 2026); splněno a ověřeno naostro 18. 11. 2026. Vzor: sesterská pracovní appka (cesta v `../opravneni-interni/INTERNI.md`; jen číst, nic neměnit).

## Repo je VEŘEJNÉ – pravidlo (od 2026-11-18)

Do žádného souboru ani commitu (ani zprávy commitu, issue, výpisu v logu Actions) **nepsat** názvy serverů a domén mimo github.io / supabase.co / jsdelivr, e-maily, jména osob (kromě vlastníka projektu Vladana, který je i autorem commitů), interní náklady (Kč, tokeny, čas), hashe ani jejich části, ID sezení a běhů, údaje o ostatních appkách ve sdíleném Supabase a o zaměstnavateli. To patří do soukromého repa **`vm73-prace/opravneni-interni`**. Tajné hodnoty jen v GitHub Secrets / Supabase Secrets. Ukázková data jen smyšlená (`example.cz`, `firma.cz`).

## Interní podklady

Soukromé repo `vm73-prace/opravneni-interni` naklonované vedle: `C:\Projekty\opravneni-interni` (na novém PC naklonovat obě). Obsah: `NAKLADY.md` (čas a náklady po etapách), `INTERNI.md` (SMTP server a ladění, certifikát, okraje hashů tokenu, poznámky k PC, ostatní appky ve sdíleném Supabase, ID sezení a běhů, výsledky ostrých testů AI), `opravneni-historie.bundle` (plná historie do 18. 11. 2026; veřejné repo má od 18. 11. zkrácenou historii).

**Po zkrácení historie na domácím PC:** nejdřív ověřit, že tam není nic nepushnutého (`git status` a `git log origin/main..HEAD` před fetch – musí být prázdné), pak `git fetch origin && git reset --hard origin/main`; vedle naklonovat `opravneni-interni`.

## Rozhodnutí z úvodních otázek (2026-11-16)

1. **GitHub:** pracovní organizace `vm73-prace`, repo `opravneni`.
2. **SMTP:** stejně jako sesterská pracovní appka – skript v GitHub Actions, secrets `OPRAVNENI_SMTP_HOST`, `OPRAVNENI_SMTP_PORT`, `OPRAVNENI_SMTP_USER`, `OPRAVNENI_SMTP_PASSWORD`, `OPRAVNENI_SMTP_FROM` (465 = SSL, jinak STARTTLS s ověřením certifikátu). Hodnoty zadává Vladan (pracovní schránka, port 587; podrobnosti v `opravneni-interni/INTERNI.md`).
3. **AI vyčtení:** Anthropic **Claude Haiku 5.5** (`claude-haiku-5-5`, $0.10 / $0.50 za 1M tokenů), strukturovaný výstup přes tool use (`strict: true`). Secret `OPRAVNENI_ANTHROPIC_API_KEY` v Supabase Secrets. Přepnutí na Sonnet 5.5 = změna modelu v jedné konstantě.
4. **Lhůty druhů:** v seedu jen orientační, skutečné doplní Vladan v Nastavení.
5. **Filtr kategorií** (2026-11-16, ověřeno proti `ZADANI.md` sekce 7; „skrýt, nebo šedě“ rozhodnuto: **šedě „bez oprávnění“**):
   - Segmentový přepínač Vše + kategorie **z katalogu**, na úzkém displeji (320 px, více kategorií) **vodorovně posuvný**; zvolená kategorie se posune do viditelné části (tabulka `kategorie`: `id` = kód, `nazev`, `poradi`; spravuje se v Nastavení, nic natvrdo v kódu).
   - Je v **Přehledu i v Detailu technika**, jedna společná volba. V Detailu technika zúží seskupené seznamy na zvolenou kategorii (stav v hlavičce technika zůstává celkový).
   - Při zvolené kategorii se semafor, počty i „K vyřízení“ počítají jen z oprávnění té kategorie; odznak počítá vše.
   - Technici bez oprávnění v kategorii **zůstanou v seznamu**: šedé prázdné kolečko, popisek „bez oprávnění“, řazení až za „doba neurčitá“.
   - **Odkaz `?kat=ppk|vyrobci|fplyny|elektro`** (kód z katalogu) má přednost; neznámý kód = Vše. Adresa se při přepnutí aktualizuje (`history.replaceState`), Vše parametr odebere.
   - **Zapamatování** v localStorage (`opr_kat`), čtení i zápis v try/catch se zálohou v paměti.
   - Výpočet v `// <calc>` (`Calc.prehled`), Playwright test pro každou kategorii.
6. **Ikona:** vybraná **A** (odznak se zaškrtnutím), sada vygenerovaná `node icons/render.mjs A`.
7. **Stav Objednáno ukazuje datum termínu školení**: „objednáno · termín 6. 12.“, po termínu „termín 14. 11. proběhl – nahraj nový doklad“ (rok jen u jiného než letošního roku). Datum platnosti v řádcích je „platí do …“.

## Stack, nasazení a Supabase

- **Frontend:** HTML/CSS/JS, supabase-js 2.118.0 z jsDelivr. PWA (`manifest.json`, `sw.js`). Verze: `VERZE` v `app.js` (dnes 10) a `CACHE` v `sw.js` (`opravneni-v10`) zvyšovat spolu.
- **Git a nasazení:** https://github.com/vm73-prace/opravneni (veřejné), větev `main` = GitHub Pages (kořen) https://vm73-prace.github.io/opravneni/.
- **Režimy:** `?demo=1` = `apiDemo` (data z `demo.js` v paměti, `&jako=<id technika>` = pohled technika), jinak `apiSupabase` (stejné metody); `?debug=1` = log panel.
- **Auth:** jen `signInWithPassword`; `storageKey: 'opravneni-auth'`, vlastní `authStorage` (paměť + odložený zápis), `getUser()` při startu, Odhlásit = `signOut({ scope: 'local' })` s limitem 5 s, událost `storage`. **Nic neodebírat** – každá část má test v `tests/odhlaseni.spec.mjs`, meze v `HISTORIE.md` (verze 9 a 10).
- **Schéma `opravneni`** (sdílený Supabase, Exposed schemas): `kategorie`, `druhy`, `technici`, `opravneni`, `doklady`, `nastaveni`, `tajne`, `uzivatele`, `upozorneni_log`, `ai_log`. Přístup přes `profily.aplikace` se slugem `opravneni`.
- **Funkce:** authenticated `smi`, `je_spravce`, `muj_technik`, `nastaveni_vypocet`, `ai_zacni`, `ai_dokonci`; anon jen `upozorneni_data`, `zapis_upozorneni` (token, v DB jen SHA-256); nic pro PUBLIC.
- **Storage:** soukromý bucket `opravneni-doklady`, cesta `<technik_id>/<uuid>.jpg|.pdf`, podepsané URL.
- **Migrace** (`sql/`, + rollbacky, přes konektor): `001_init`, `002_upozorneni`, `003_ai_log`. **Pozor:** opětovné spuštění 002 odebere práva všem funkcím schématu (i `ai_*`) → pak znovu 003. Přístup účtů jen lokálně `sql/lokalni/001b_pristup.sql` (v .gitignore).
- **Edge Function `opravneni-vycteni` v5** (`verify_jwt: false`, přihlášení ověřuje sama): Haiku 5.5, limit 30 vyčtení/den, log `ai_log`. CORS jen `https://vm73-prace.github.io` a `http://localhost:8124`.
- **Workflowy:** `upozorneni.yml` (cron `17 5 * * *`, režimy test / nahled / ostry / smtp-sonda; log Actions je veřejný – bez jmen, e-mailů, serverů), `keepalive.yml` (cron `41 4 1 * *`).
- **Secrets (jen názvy):** GitHub `OPRAVNENI_SUPABASE_URL`, `_SUPABASE_PUBLISHABLE_KEY`, `_NOTIFY_TOKEN`, `_SMTP_HOST|PORT|USER|FROM|PASSWORD`, variable `OPRAVNENI_APP_URL`; Supabase `OPRAVNENI_ANTHROPIC_API_KEY`.

## Struktura projektu

- Appka: `index.html`, `app.css`, `app.js`, `calc.js` (`// <calc>`), `demo.js`, `manifest.json`, `sw.js`, ikony v kořeni; zdroj ikon `icons/` (`node icons/render.mjs A`).
- `sql/` (průzkum, migrace 001–003, rollbacky), `supabase/functions/opravneni-vycteni/` (`index.ts` + `vycteni.js`), `scripts/` (`upozorneni.py`, `overeni-api.ps1`), `.github/workflows/`, `README.md` = předávací balíček.

## Testy

- `npm test` = Node (`calc`, `sql` vč. 003, `vycteni`) + Playwright (iPhone 13, Pixel 7, 320, 390, 768, 1280) + znovu s `?debug=1` (`tests/s-debugem.mjs`).
- Python zvlášť: `tests/test_upozorneni.py` (potřebuje `requirements.txt`).
- Testovací server port 8124 (jiná appka má port 8123). E2E mají pevné „dnes“ 16. 11. 2026; `odhlaseni.spec.mjs` bez pevného data.
- Mock Supabase `tests/supabase-mock.mjs` (anon 401 / 42501 jako produkce). Smoke test ostré adresy `node tests/smoke-ostry.mjs` (není v `npm test`).

## Čas a náklady

Postup podle skillu `vyvoj-appky-zaklad` §9 bod 4b. Zápis do **`../opravneni-interni/NAKLADY.md`** (commit + push tam, ne sem). Záznamy sezení Claude Code: `~/.claude/projects/C--Projekty-opravneni/`.

## Stav projektu: HOTOVO, PROVOZ (od 2026-11-18)

Appka běží na https://vm73-prace.github.io/opravneni/ (verze 10, funkce `opravneni-vycteni` v5), upozornění chodí z GitHub Actions denně. Etapy 0–6 hotové a ověřené naostro (PC i iPhone z plochy, AI vyčtení PDF i fotky). Další práce = samostatné úkoly, každý v novém sezení (kontext z tohoto souboru), náklady do `../opravneni-interni/NAKLADY.md`.

**Otevřené body:**
1. **Technici – rozhodnutí 19. 11. (Vladan): bez přihlašovacích účtů, přehled má jen správce.** Technici se do appky nepřihlašují; vybraní technici dostávají jen e-mailová upozornění na svá oprávnění (`technici.email`, skript `upozorneni.py` to už umí). Účty v Auth / `opravneni.uzivatele` pro techniky nezakládat; RLS pro roli technik zůstává (neškodí, připraveno pro případ změny). ZADANI §2 („technik čte svou sekci“) tím pro provoz neplatí.
   - Pozor: technik s vyplněným e-mailem dostane při nejbližším denním běhu (6:17) e-mail „vstup“ ke všem svým položkám k řešení (např. Mandík 23. 11.).
   - Známá drobnost: smazání technika s propojeným účtem v `uzivatele` selže (`uzivatele_check` vs. `ON DELETE SET NULL`) – dnes se netýká (žádný technik nemá účet).
2. **Import 11 dokladů ze skenů z 18. 11.** – podklady v souboru `import-skeny` mimo repo (nepřidávat do gitu); nahrát přes appku (Vyčíst AI → kontrola → Uložit).
3. **Kontrola veřejného repa sesterské pracovní appky** na citlivé údaje (stejný postup jako u opravneni 18. 11.: pracovní strom + celá historie + logy Actions) – samostatný úkol; název repa v `../opravneni-interni/INTERNI.md`. **Kontrola provedena 19. 12., čeká vyřízení žádosti na GitHub o odstranění 24 starých commitů** (ověřit 404 u starého commitu – zkrácený hash a číslo žádosti v `../opravneni-interni/INTERNI.md`).
4. ~~AI – vydavatel jen název firmy~~ – uzavřeno 2026-11-18 (funkce v5), viz `HISTORIE.md`.
5. **Katalog druhů:** Vladan zkontroluje lhůty a popisy druhů (AI je používá při výběru druhu).
6. **Flaky timeout w1280 supabase.spec při plném běhu na pomalém PC** (18. 11.: `page.goto` 20 s v testu „správce: přihlášení … odhlášení“ při `npm test`; samostatně 3× po sobě prošel, sada s `?debug=1` 222/222) – zatím neopravováno; pokud se bude opakovat, zvýšit timeout / omezit workers.
7. Později: vlastní doména (původ do `POVOLENE_PUVODY` + nasadit funkci), hlídat platnost certifikátu SMTP serveru (datum v `INTERNI.md`).
8. **Neověřeno (verze 10, dělá Vladan):** skutečný účet – přihlásit PC i iPhone → na PC Odhlásit → iPhone po znovuotevření zůstává přihlášený, PC po F5 ne; totéž na PC s blokujícím antivirem; WebKit na iPhonu.
