# Viper Freeroam — Verze 5.0

> Pátá verze projektu **Save The Skyes**. V5 přepracovává let střel, jejich navádění, ztrátu energie a obranné reakce.

## Přehled

V5 zachovává dva typy střel zavedené ve V4, ale výrazně mění jejich vnitřní simulaci. Střely už nejsou popsány pouze jednoduchým zrychlením a zatáčením směrem k cíli. Nově mají detailnější fáze letu, vlastní životnost, ztrátu rychlosti, plynulejší navádění a omezení úhlu, ve kterém dokážou cíl sledovat.

Změny se týkají také obrany: účinnost světlic je definována zvlášť pro každý typ střely a cobra / thrust vectoring mají společně definované okno pro úhybný manévr.

## Hlavní změny

### Realističtější průběh letu střel
- Oddělená počáteční akcelerace, fáze motorového tahu a následný klouzavý let.
- Každý typ střely má vlastní parametry rychlosti, zrychlení, odporu a životnosti.
- Střela postupně ztrácí energii podle rychlosti a fáze letu.
- Navádění používá předvídání budoucí polohy cíle (lead pursuit) a vyhlazení změn směru, takže zatáčky působí plynuleji.
- Schopnost zatáčet se mění podle rychlosti střely a času do předpokládaného zásahu.

### Odolnost navádění a obrana
- Přidán limit vychýlení hledače (gimbal). Pokud cíl zůstává mimo tento úhel dostatečně dlouho, střela ztratí zaměření.
- Světlice mají samostatnou účinnost pro IR a radarovou střelu.
- Cobra i aktivní thrust vectoring jsou vyhodnocovány jako úhybný manévr v definovaném časovém okně před dopadem.
- Upraveno chování při přetížení thrust vectoringu; přetížení může vyvolat spin-out a zobrazí se upozornění.

## Update log — změny oproti V4.0

1. **Kompletně rozšířený model střely:** přidána životnost, stáří střely, stav ztráty zaměření a uložený směr navádění.
2. **Tři fáze letu:** počáteční boost, udržování rychlosti během motorové fáze a následné zpomalování po jejím skončení.
3. **Vlastní letové parametry pro každý typ:** IR a radarová střela mají odlišné hodnoty akcelerace, odporu, rychlostních limitů, životnosti a zatáčení.
4. **Plynulejší navádění:** místo přímého sledování okamžité polohy cíl předvídá a povel ke změně směru se vyhlazuje.
5. **Proměnlivá schopnost zatáčet:** rychlost a čas do zásahu ovlivňují, jak rychle se střela dokáže přesměrovat.
6. **Gimbal limit:** střela může ztratit cíl, pokud se nachází mimo zorný úhel jejího hledače po dostatečně dlouhou dobu.
7. **Přepracované světlice:** pravděpodobnost odklonění je určena parametrem konkrétního typu střely, nikoli jedním společným zjednodušeným pravidlem.
8. **Sjednocený úhybný stav:** cobra a thrust vectoring se vyhodnocují stejnou funkcí pro last-second dodge.
9. **Lepší zpětná vazba:** hra vypisuje informaci o úspěšném setřesení střely a o spin-outu při přetížení.

## Zachované systémy

- IR R-73 a radarová R-77, výběr klávesami **1/2**.
- Kanón, světlice, AI protivníci a řízení letounu.
- Cobra, thrust vectoring, stall a systém přetížení.
- Wingmani, bounty a scoreboard z dřívějších verzí.

## Ovládání

| Akce | Ovládání |
|---|---|
| Výběr IR / radarové střely | 1 / 2 |
| Kanón / odpal střely / světlice | Space / F / X |
| Cobra / thrust vectoring | Z / B |
| Pitch / roll / yaw | W/S / A/D / Q/E nebo šipky |
| Tah | Left Shift / Right Shift nebo ↑ / ↓ |
| Vzdušná brzda / kamera / respawn | držet V / C / R |

## Spuštění a struktura

Otevři `save-the-skyes.html` ve složce `v.5` v moderním prohlížeči a zvol **Take off**.

```text
v.5/
├── README.md
└── save-the-skyes.html
```

## Poznámky

V5 je především technická a herně-fyzikální aktualizace bojového systému. Změny se soustředí na chování střel a interakci jejich navádění s obrannými manévry, nikoli na přidání nové mapy nebo samostatné mise.
