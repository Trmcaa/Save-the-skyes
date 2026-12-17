# Save The Skyes

**Save The Skyes** je browserová letecká akční hra, ve které hráč pilotuje stíhací letoun v otevřeném prostoru, létá proti AI protivníkům a využívá různé letové i bojové systémy. Herní režim se v samotné hře označuje jako **Viper Freeroam**.

Projekt se vyvíjel v šesti hlavních verzích. Jednotlivé verze postupně rozšiřují letový model, chování protivníků, výzbroj a taktické možnosti. Hra je vytvořena jako samostatný HTML soubor, takže ji lze spustit přímo v moderním webovém prohlížeči bez instalace balíčků.

## Obsah repozitáře

```text
Save-the-skyes/
├── v.1/
│   ├── README.md
│   └── save-the-skyes.html
├── v.2/
│   ├── README.md
│   └── save-the-skyes.html
├── v.3/
│   ├── README.md
│   └── save-the-skyes.html
├── v.4/
│   ├── README.md
│   └── save-the-skyes.html
├── v.5/
│   ├── README.md
│   └── save-the-skyes.html
├── v.6/
│   ├── README.md
│   └── save-the-skyes.html
└── README.md
```

Každá složka obsahuje samostatnou verzi hry a vlastní dokumentaci. **V6 je nejnovější verze**.

## Hlavní funkce hry

- Volné létání v otevřeném herním prostoru bez pevně daných misí.
- Řízení letounu ve třech osách: pitch, roll a yaw.
- Regulace tahu, přídavné spalování a vzdušná brzda.
- Souboje proti AI stíhačkám a přátelští wingmani.
- Palubní kanón, řízené střely a obranné světlice.
- Dva pohledy kamery: pohled za letounem a pohled z kokpitu.
- Pokročilejší manévry včetně cobry a thrust vectoringu.
- Letový model se ztrátou vztlaku při nízké rychlosti (stall).
- Oddělené typy střel IR a RADAR, jejich výběr a rozdílné chování.
- Radarové systémy a v nejnovější verzi také terrain masking.
- Základní podpora gamepadu.

Konkrétní funkce a dostupné ovládání se mohou mezi verzemi lišit. Podrobnosti jsou uvedeny v README uvnitř příslušné složky.

## Vývoj a historie verzí

### V1.0 — Základní prototyp

První verze představila základ volného létání a vzdušných soubojů. Hráč mohl pilotovat letoun, regulovat tah, používat kanón, odpalovat střely a vypouštět světlice. Ve hře se objevili AI protivníci a možnost návratu do hry po vyřazení.

### V2.0 — Wingmani a pokročilé manévrování

Druhá verze rozšířila původní prototyp o přátelské wingmany, bounty souboj proti vybranému protivníkovi a scoreboard. Přibyl obranný manévr cobra a systém thrust vectoringu, který rozšířil možnosti manévrování při nízké rychlosti. Změnilo se také ovládání tahu a rozšířila se podpora gamepadu.

### V3.0 — Přepracovaný letový model a stall

Třetí verze se zaměřila především na fyziku letu. Přibyl model vztlaku, odporu a gravitace a chování letounu při nedostatečné rychlosti. Stoupání nyní může vést ke ztrátě rychlosti a následnému pádu. Hra také výrazněji rozlišuje směr, kterým míří nos letounu, a skutečný směr jeho pohybu.

### V4.0 — Dva typy řízených střel

Čtvrtá verze rozšířila bojový systém o dva typy střel: infračervenou **R-73 (IR)** a radarovou **R-77 (RADAR)**. Hráč mezi nimi může přepínat a každý typ má vlastní způsob zaměření a odlišné vlastnosti. Rozšířil se HUD, evidence munice a také reakce AI na použitou výzbroj. Doplněny byly další obranné mechanismy a práce s přetížením.

### V5.0 — Pokročilejší simulace střel

Pátá verze přepracovala chování střel. Jejich let je rozdělen do několika fází, střely postupně mění rychlost a jejich navádění zohledňuje předpokládanou polohu cíle. Přibyl limit vychýlení hledače (gimbal), po jehož překročení může střela ztratit zaměření. Upravena byla také účinnost světlic, vyhodnocování úhybných manévrů a zpětná vazba při některých stavech letounu.

### V6.0 — Terrain masking a radarová detekce

Šestá verze přidala systém **terrain masking**. Letouny letící níže než přibližně **1 500 ft AGL** (výška nad terénem) se skryjí před radarovou detekcí. Radarové obrazovky je přestanou zobrazovat jako běžné radarové kontakty a radarové střely je nemohou standardně sledovat. Na krátkou vzdálenost však může být nízko letící letoun stále vizuálně zjištěn a může být zaměřen infračervenou střelou. AI nově zohledňuje radarovou zjistitelnost při výběru a sledování cílů. Oproti předchozí verzi byl zároveň odstraněn bounty systém.

## Ovládání — V6

| Akce | Klávesa |
|---|---|
| Pitch — náklon nosu nahoru/dolů | W / S |
| Roll — náklon křídel | A / D |
| Yaw — směrové řízení | Q / E nebo ← / → |
| Přidat / ubrat tah | Left Shift / Right Shift nebo ↑ / ↓ |
| Palubní kanón | Space |
| Odpal vybrané střely | F |
| Vybrat IR střelu | 1 |
| Vybrat radarovou střelu | 2 |
| Obranné světlice | X |
| Cobra | Z |
| Thrust vectoring | B |
| Vzdušná brzda | držet V |
| Přepnutí kamery | C |
| Respawn | R |
| Scoreboard | držet Tab |

> Poznámka: Ovládání je uvedeno pro V6. Ve starších verzích nemusí být všechny akce dostupné. Hra může podle rozložení klávesnice zobrazovat některé klávesy odlišně.

## Spuštění hry

Hra nevyžaduje Node.js, npm ani instalaci dalších závislostí.

1. Stáhni nebo naklonuj repozitář.
2. Otevři složku verze, kterou chceš spustit, například `v.6`.
3. Otevři soubor `save-the-skyes.html` v moderním webovém prohlížeči.
4. Na úvodní obrazovce hry zvol **Take off**.

### Naklonování repozitáře

```bash
git clone https://github.com/Trmcaa/Save-the-skyes.git
cd Save-the-skyes
```

### Spuštění konkrétní verze

Například pro nejnovější verzi V6:

```text
v.6/save-the-skyes.html
```

Soubor lze otevřít přímo z Průzkumníka souborů nebo přes nabídku prohlížeče. Pokud chceš spustit starší verzi, otevři odpovídající HTML soubor ve složce `v.1` až `v.5`.

## Technologie

- **HTML** — struktura hry.
- **CSS** — vzhled a uživatelské rozhraní.
- **JavaScript** — herní logika, ovládání, letový model, AI a bojové systémy.
- **WebGL / Canvas podle implementace v HTML souboru** — vykreslování herní scény.

Projekt je distribuován jako samostatný HTML soubor pro každou verzi. Není potřeba spouštět příkaz `npm install` ani `npm start`.

## Dokumentace jednotlivých verzí

Podrobný popis funkcí, změn oproti předchozí verzi, update log a ovládání najdeš v jednotlivých souborech:

- [V1.0 — README](v.1/README.md)
- [V2.0 — README](v.2/README.md)
- [V3.0 — README](v.3/README.md)
- [V4.0 — README](v.4/README.md)
- [V5.0 — README](v.5/README.md)
- [V6.0 — README](v.6/README.md)

## Poznámky

- Uvedené hodnoty, například hranice **1 500 ft AGL**, jsou parametry herní simulace a nemusí odpovídat skutečným provozním parametrům letadel nebo zbraňových systémů.
- Všechny verze jsou uchovány samostatně, aby bylo možné porovnávat vývoj projektu.
- Repozitář neobsahuje automatický instalační ani buildovací proces; ke spuštění stačí moderní webový prohlížeč.
