# Viper Freeroam — Verze 1.0

> První doložená verze projektu **Save The Skyes**. Herní stránka se v samotném rozhraní jmenuje **Viper Freeroam**.

## Přehled

V1 je základní prototyp letecké akční hry běžící přímo v prohlížeči. Hráč pilotuje proudový letoun v otevřeném prostoru, může manévrovat, bojovat proti AI stíhačkám a zkoušet, jak dlouho v souboji vydrží. Úvodní obrazovka výslovně popisuje režim jako volné létání bez misí.

Projekt je dodán jako jediný HTML soubor. V něm jsou společně obsaženy struktura stránky, styly i herní skripty; není potřeba instalovat balíčky ani spouštět samostatný server.

## Funkce a obsah

### Létání a ovládání
- Řízení náklonu nosu letadla (pitch) pomocí **W/S**.
- Náklon křídel (roll) pomocí **A/D**.
- Směrové řízení (yaw) pomocí **Q/E** nebo šipek **←/→**.
- Změna tahu pomocí **Shift** a **Right Alt**, případně šipek **↑/↓**.
- Přídavné spalování při nastavení tahu na maximum.
- Vzdušná brzda při držení **V**.

### Souboj
- Palubní kanón: **Space**.
- Řízená střela: **F**; pro zaměření je třeba držet protivníka blízko středu obrazovky.
- Obranné světlice: **X**.
- AI protivníci, jejich chování v souboji a možnost poškození či zničení letounu.
- Opětovné nasazení / respawn: **R**.

### Kamera a gamepad
- **C** přepíná kameru mezi pohledem za letadlem a pohledem z první osoby.
- Hra obsahuje základní podporu gamepadu: levá páčka pro řízení, pravá páčka pro yaw, triggery a tlačítka pro střelbu, střely, světlice, brzdu a kameru; D-pad ovládá tah.

## Update log

### V1.0 — První vydání

První verze je výchozím bodem historie projektu, takže zde není předchozí verze, se kterou by šlo změny porovnat.

- Vytvořen základ otevřeného režimu **Freeroam** bez misí.
- Přidáno základní řízení letounu ve třech osách a regulace tahu.
- Doplněno přídavné spalování a vzdušná brzda.
- Implementována střelba z kanónu a zaměřování / odpalování střel.
- Přidány obranné světlice a AI stíhačky jako protivníci.
- Doplněny pohledy kamery a možnost návratu do hry po vyřazení.
- Základní ovládání klávesnicí a gamepadem.

## Ovládání — rychlá reference

| Akce | Ovládání |
|---|---|
| Pitch | W / S |
| Roll | A / D |
| Yaw | Q / E nebo ← / → |
| Tah | Shift / Right Alt nebo ↑ / ↓ |
| Kanón | Space |
| Střela | F |
| Světlice | X |
| Vzdušná brzda | držet V |
| Kamera | C |
| Respawn | R |

## Spuštění

1. Otevři `save-the-skyes.html` ve složce `v.1`.
2. Soubor otevři v moderním webovém prohlížeči (Chrome, Edge, Firefox nebo Safari).
3. Na úvodní obrazovce zvol **Take off**.

## Struktura

```text
v.1/
├── README.md
└── save-the-skyes.html
```

## Poznámky k verzi

V1 je prototyp s jedním volným herním režimem. Pozdější prvky jako wingmani, bounty souboje, pokročilé řízení tahu, stall simulace, výběr různých typů střel a radarové maskování terénem zde ještě nejsou doloženy.
