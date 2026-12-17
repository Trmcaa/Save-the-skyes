# Viper Freeroam — Verze 6.0

> Šestá verze projektu **Save The Skyes**. V6 přidává systém terrain masking: nízko letící letouny se skryjí před radarem a radarovým naváděním.

## Přehled

V6 navazuje na bojový systém V5 a přidává do hry nový taktický prvek — výšku letu vzhledem k terénu. Letouny letící níže než **1 500 ft AGL** (výška nad zemí) nejsou zachytitelné radarem. Radarové obrazovky je přestanou zobrazovat a radarové střely je nedokážou dále sledovat. Na krátkou vzdálenost však mohou být stále vizuálně zjištěny a zaměřeny infračervenou střelou.

Současně se mění úvodní popis hry: místo bounty souboje jako hlavního vysvětlení režimu zdůrazňuje nepřátelské letouny a možnost využívat nízký let k ukrytí před radarem.

## Novinka V6 — Terrain masking

### Výška nad terénem
- Hra vypočítává AGL z výšky letounu a výšky terénu pod ním.
- Hranice maskování je **1 500 ft AGL**.
- Pod touto hranicí je letoun skrytý na radarových obrazovkách.
- Radarové střely ztrácejí možnost cíl zaměřit / sledovat, pokud je pod hranicí maskování.

### Vizuální a infračervené zjištění
- Skrytí před radarem neznamená úplnou neviditelnost.
- Nízký letoun může být na krátkou vzdálenost stále spatřen.
- IR střela (typ 1, v nápovědě označená jako key 1) může nízko letící cíl zaměřit zblízka.
- Takový cíl je v rozhraní zobrazen jednodušším markerem s údajem o vzdálenosti, nikoli jako běžný radarový kontakt.

### Změny chování AI
- AI při výběru cíle respektuje, zda je protivník radarově zjistitelný.
- Pokud AI používá radarovou střelu a cíl letí nízko, může přejít na IR variantu.
- Podmínka zjištění cíle je zohledněna také při nabíjení / dokončení zaměření.

## Update log — změny oproti V5.0

1. **Terrain masking:** přidán nový systém skrývání letounů před radarem při letu nízko nad zemí.
2. **Hranice 1 500 ft AGL:** nová podmínka se počítá vůči povrchu pod letounem, nikoli pouze vůči absolutní výšce.
3. **Radarové obrazovky:** nízko letící nepřátelé se přestanou zobrazovat jako běžné radarové kontakty.
4. **Radarové střely:** radarové navádění nemůže zaměřit / udržet nízko letící cíl pod hranicí maskování.
5. **IR střely:** infračervené navádění zůstává možností pro zaměření nízko letícího cíle na krátkou vzdálenost.
6. **Vizuální detekce:** přidána možnost spatřit maskovaný letoun zblízka; rozhraní jej zobrazuje prostým markerem se vzdáleností.
7. **Úprava AI výběru cíle:** AI vynechává radarově skryté letouny a při vhodné situaci volí IR střelu místo radarové.
8. **Odstranění bounty systému z rozhraní a logiky:** V6 už v nápovědě nenabízí „Find a bounty“ na K; ze zdrojového kódu jsou odstraněny bounty stav, funkce a související počítání / ukončování bounty soubojů.
9. **Úprava popisu hry a gamepadu:** úvodní text nově vysvětluje boj proti nepřátelským letounům a terrain masking; z gamepadové nápovědy zmizí vstup pro výběr bounty.
10. **Drobné úpravy AI a vyhledávání cílů:** upraveny některé rychlostní a vzdálenostní limity AI a podmínky, za kterých může cíl sledovat.

## Ovládání

| Akce | Ovládání |
|---|---|
| Pitch / roll / yaw | W/S / A/D / Q/E nebo ←/→ |
| Tah | Left Shift / Right Shift nebo ↑ / ↓ |
| Kanón | Space |
| Odpal vybrané střely | F |
| Výběr IR / radarové střely | 1 / 2 |
| Světlice | X |
| Cobra / thrust vectoring | Z / B |
| Vzdušná brzda | držet V |
| Kamera | C |
| Respawn | R |
| Scoreboard | držet Tab |

## Spuštění a struktura

Otevři `save-the-skyes.html` v kořenové složce `v.6` v moderním webovém prohlížeči a zvol **Take off**.

```text
v.6/
└── save-the-skyes.html
```

Tento archiv neobsahuje původní README pro V6; tento dokument je nově doplněná dokumentace.

## Poznámky

Hranice 1 500 ft a dosah vizuální detekce jsou herní parametry implementované v této verzi. Terrain masking rozšiřuje taktiku soubojů: výška nad terénem nově ovlivňuje, zda může být letoun nalezen radarem a jaký typ střely proti němu lze použít.
