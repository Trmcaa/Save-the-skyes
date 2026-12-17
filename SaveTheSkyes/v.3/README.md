# Viper Freeroam — Verze 3.0

> Třetí verze projektu **Save The Skyes**. Hlavní doloženou novinkou V3 je skutečnější chování letounu při nízké rychlosti a při stoupání.

## Přehled

V3 zachovává herní režimy a ovládání zavedené ve V2: wingmany, bounty souboje, scoreboard, cobru, thrust vectoring i pohled z kokpitu. Největší změnou je úprava letové fyziky. Rychlost už není jen jednoduchou hodnotou, která se drží v požadovaném rozsahu; hra nově počítá s podporou křídel, odporem, gravitací a vlivem směru letu.

## Novinka V3 — Stall

Při poklesu rychlosti pod přibližně **165 kt** už křídlo podle herní nápovědy nedokáže nést letoun. Nos začne klesat a letadlo ztrácí výšku. Stoupání spotřebovává rychlost, takže pilot musí přidat tah nebo přejít do vodorovnějšího letu.

Thrust vectoring sice umožňuje natočit nos letounu vzhůru i při malé rychlosti, ale samo o sobě nezachrání přetažené stoupání. Letoun může být natočený nosem nahoru, zatímco jeho skutečná trajektorie směřuje dozadu nebo dolů.

## Změny ve fyzice

- Přidán výpočet podpory křídel závislý na rychlosti a úhlu mezi směrem letu a orientací letounu.
- Do pohybu trajektorie se výrazněji promítá gravitace.
- Tah působí ve směru nosu letounu, zatímco odpor působí proti směru letu.
- Při nedostatečné rychlosti se letová dráha začne sklápět k zemi.
- U thrust vectoringu je oddělenější směr nosu a směr skutečného pohybu.

## Update log — změny oproti V2.0

1. **Nový stall model:** přidána ztráta vztlaku při rychlosti pod přibližně 165 kt.
2. **Pád při nízké rychlosti:** při nedostatečné rychlosti začne nos klesat a letoun ztrácí výšku.
3. **Cena za stoupání:** stoupavý let ubírá rychlost; pilot musí pracovat s tahem a sklonem letu.
4. **Přepracovaná letová fyzika:** nově se počítá podpora křídel, gravitace, odpor a tah ve vztahu ke směru nosu a trajektorii.
5. **Jasnější rozdíl mezi orientací a trajektorií:** při thrust vectoringu se letoun může dívat jinam, než kam se skutečně pohybuje.
6. **Nápověda v rozhraní:** přidána samostatná sekce **Stall**, která vysvětluje hranici rychlosti a chování při přetažení.

## Zachované funkce z V2

- Wingmani a bounty souboj aktivovaný klávesou **K**.
- Scoreboard při podržení **Tab**.
- Cobra na **Z** a thrust vectoring na **B**.
- Kanón, střely, světlice a AI protivníci.
- Chase a cockpit kamera, vzdušná brzda a respawn.
- Podpora gamepadu.

## Ovládání

| Akce | Ovládání |
|---|---|
| Pitch / roll / yaw | W/S, A/D, Q/E nebo ←/→ |
| Tah | Left Shift / Right Shift nebo ↑ / ↓ |
| Kanón / střela / světlice | Space / F / X |
| Cobra / thrust vectoring | Z / B |
| Bounty / scoreboard | K / držet Tab |
| Vzdušná brzda / kamera / respawn | držet V / C / R |

## Spuštění a struktura

Otevři `save-the-skyes.html` ve složce `v.3` v moderním prohlížeči a zvol **Take off**.

```text
v.3/
├── README.md
└── save-the-skyes.html
```

## Poznámky

Hodnota 165 kt je přibližná hranice uvedená přímo v herní nápovědě; nejde o univerzální fyzikální limit skutečného letadla. V3 nepřidává nový samostatný herní režim, ale prohlubuje samotné létání.
