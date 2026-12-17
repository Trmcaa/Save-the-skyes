# Viper Freeroam — Verze 2.0

> Druhá iterace projektu **Save The Skyes**. V2 rozšiřuje volné létání o wingmany, cílené souboje a pokročilejší ovládání letounu.

## Přehled

V2 navazuje na základ V1 a mění charakter hry: hráč už nelétá pouze proti volně útočícím AI stíhačkám, ale má k dispozici vlastní wingmany a může si vyžádat samostatný souboj s vybraným protivníkem. Výrazně se rozšiřuje také letový model a ovládání.

Hra je stále zabalena do jediného souboru `save-the-skyes.html`. Nevyžaduje instalaci knihoven ani buildovací nástroje.

## Novinky a funkce V2

### Wingmani a bounty souboj
- Do volného prostoru jsou přidáni **wingmani**.
- Klávesou **K** lze přijmout bounty: hra vybere jednoho nepřátelského pilota pro souboj jeden na jednoho.
- Ostatní letouny během tohoto souboje hráče a vybraný cíl ignorují, takže se souboj soustředí na určeného protivníka.
- Přidán přehled skóre / scoreboard, který se zobrazí podržením **Tab**.

### Nové manévry a thrust vectoring
- **Cobra** na klávese **Z** slouží jako obranný manévr; podle nápovědy je účinný při velmi krátkém čase do dopadu střely (1,5 s nebo méně).
- **Thrust vectoring** lze přepínat klávesou **B** (v nápovědě se může zobrazovat i znak „ů“ podle rozložení klávesnice).
- Díky thrust vectoringu může nos letounu měnit směr i při nízké rychlosti a výrazně se odchýlit od směru skutečného letu. Hra zmiňuje cobru, ploché zatáčky a přemety.
- Přetížení nad hranicí přibližně 12 g může stále způsobit utržení křídla.

### Letoun a kokpit
- Kamera přechází z označení „first person“ na konkrétnější pohled **cockpit**; druhou možností zůstává chase kamera.
- Rozšířena vizuální a funkční konstrukce letadla: samostatné skupiny křídel a pohyblivých částí, prvky ovládacích ploch a motorové trysky.
- Přidány / rozšířeny přístrojové prvky kokpitu a zobrazení související s letovým stavem.

### Ovládání
- Změna tahu je sjednocena na **Left Shift** (přidat) a **Right Shift** (ubrat), případně šipky **↑/↓**.
- Světlice mají situační nápovědu: použít je, když HUD zobrazí **NOW**.
- Gamepad doplňuje tlačítko pro cobru a samostatný vstup pro bounty.

## Update log — změny oproti V1.0

1. **Nový systém wingmanů:** do hry přidána přátelská letadla, která tvoří hráčovu letku.
2. **Bounty režim:** klávesou K lze vyvolat souboj jeden na jednoho s vybraným protivníkem; ostatní AI do něj nezasahuje.
3. **Scoreboard:** přidán přehled skóre dostupný podržením Tab.
4. **Cobra:** přidán obranný manévr na Z, navázaný na načasování vůči přilétající střele.
5. **Thrust vectoring:** nový režim řízení vektorování tahu, který rozšiřuje možnosti manévrování při nízké rychlosti a vysokém úhlu mezi nosem a trajektorií.
6. **Model letadla:** motorové trysky a jejich plameny jsou seskupeny a mohou se pohybovat společně; křídla a ovládací plochy jsou rozděleny do samostatných skupin.
7. **Kokpit a přístroje:** přidány funkce pro kreslení přístrojů a aktualizaci kokpitu; kamera je označena jako cockpit.
8. **Přepracované ovládání tahu:** místo kombinace Shift + Right Alt se používá levý a pravý Shift.
9. **Lepší situační nápověda:** HUD výslovně upozorňuje, kdy použít světlice.
10. **Gamepad:** rozšířeno mapování o cobru a bounty.

## Ovládání

| Akce | Ovládání |
|---|---|
| Pitch | W / S |
| Roll | A / D |
| Yaw | Q / E nebo ← / → |
| Přidat / ubrat tah | Left Shift / Right Shift nebo ↑ / ↓ |
| Kanón | Space |
| Střela | F |
| Světlice | X |
| Cobra | Z |
| Thrust vectoring | B (v nápovědě také „ů“) |
| Přijmout bounty | K |
| Scoreboard | držet Tab |
| Vzdušná brzda | držet V |
| Kamera | C |
| Respawn | R |

## Spuštění a struktura

Otevři `save-the-skyes.html` ve složce `v.2` v moderním prohlížeči a zvol **Take off**.

```text
v.2/
├── README.md
└── save-the-skyes.html
```

## Stav oproti další verzi

V2 už obsahuje pokročilejší manévrování a bounty souboje. V3 na to naváže přidáním výraznějšího modelu ztráty vztlaku při nízké rychlosti (stall).
