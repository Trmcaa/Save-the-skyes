# Viper Freeroam — Verze 4.0

> Čtvrtá verze projektu **Save The Skyes**. V4 přináší dva odlišné typy řízených střel, přepínání výzbroje a nové možnosti obrany.

## Přehled

V4 staví na letovém modelu V3 a významně rozšiřuje bojovou část. Místo jediného obecného typu střely jsou zavedeny dva typy s rozdílným způsobem navedení a použití: krátkodosahová infračervená střela **R-73 (IR)** a dálkovější radarová **R-77 (RADAR)**. Hráč si může vybrat, kterou z nich ponese / použije, a stejný princip výběru výzbroje používá také AI.

## Nový systém výzbroje

### R-73 — infračervená střela
- Kratší dosah a rychlejší zamčení cíle.
- Navádění na infračervený podpis.
- Světlice jsou proti tomuto typu relevantní obrannou pomůckou.

### R-77 — radarová střela
- Delší dosah a delší doba zaměření.
- Sleduje radarový podpis cíle.
- Samotné světlice jsou proti ní výrazně méně účinné; důležitá je změna směru / notch nebo správně načasovaný úhybný manévr.

### Výběr zbraně
- **1** vybere IR střelu.
- **2** vybere radarovou střelu.
- HUD zobrazuje vybraný typ a související informace o zaměření.
- Výzbroj má oddělené počty kusů pro oba typy.

## Obrana a chování AI

- Přidán systém přerušení radarového zaměření při vhodném úhlovém manévru (notch).
- Přidána časová hranice pro poslední úhybný manévr pomocí cobry nebo thrust vectoringu.
- AI rovněž volí mezi IR a radarovou střelou podle vzdálenosti a dostupné munice.
- AI se při hrozbě radarovou střelou pokouší změnit let tak, aby její navedení narušila.
- Přidána správa limitů přetížení a stavů, které mohou vést ke ztrátě křídla nebo roztočení letounu.

## Update log — změny oproti V3.0

1. **Dva typy střel:** přidány R-73 IR a R-77 RADAR s odlišným dosahem, dobou zaměření a chováním.
2. **Přepínání výzbroje:** klávesy **1** a **2** umožňují vybrat požadovaný typ střely.
3. **Oddělená munice:** hráč i AI mají evidované zásoby jednotlivých typů střel.
4. **Rozšířený HUD:** doplněny informace o zvoleném typu zbraně a jejím zaměřování.
5. **Nové obranné principy:** radarovou střelu lze zkusit setřást vhodným natočením letounu (notch); světlice jsou proti ní podstatně méně spolehlivé.
6. **Last-second dodge:** cobra nebo thrust vectoring mohou při správném načasování v krátkém okně před dopadem střelu zmást.
7. **Chytřejší AI výzbroje:** protivníci vybírají typ střely podle vzdálenosti, dostupné munice a podmínek zaměření.
8. **Nové limity přetížení:** doplněna práce s limitem g, poškozením křídla a spin-out stavem při přetížení thrust vectoringu.

## Ovládání

| Akce | Ovládání |
|---|---|
| IR střela | 1 |
| Radarová střela | 2 |
| Kanón | Space |
| Odpal zvolené střely | F |
| Světlice | X |
| Cobra | Z |
| Thrust vectoring | B |
| Základní let | W/S, A/D, Q/E |
| Tah | Left Shift / Right Shift nebo ↑ / ↓ |
| Bounty / scoreboard | K / držet Tab |

## Spuštění a struktura

Otevři `save-the-skyes.html` ve složce `v.4` v moderním prohlížeči a zvol **Take off**.

```text
v.4/
├── README.md
└── save-the-skyes.html
```

## Poznámky

Konkrétní parametry střel (například dosahy a časy zaměření) jsou herní hodnoty simulace. Popisuje se zde jejich role v této verzi hry, nikoli přesné parametry skutečné výzbroje.
