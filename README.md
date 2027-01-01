# PreAmpPSU

Síťový zdroj pro audio předzesilovač, deska **ozreg III**. Z jedné desky napájí řídicí desku,
přepínač vstupů a zesilovací moduly Actidamp a HYPA 1. Sama zůstává v pohotovosti na 5 V
a transformátory zapíná až na povel řídicí desky.

![Postavený zdroj ozreg III](hardware/img/foto_zdroj.jpg)

*Postavený zdroj. Vlevo síťová část, vpravo stabilizátory na společném chladiči, nahoře výstupy.*

> ⚠️ **Na desce je síťové napětí 230 V.** Je i na pojistkách, filtru a relé, a to i ve vypnutém
> stavu. Zapojení patří do uzavřené skříně a má ho oživovat jen osoba s odpovídající kvalifikací.
> Před každým zásahem vytáhni síťovou šňůru a počkej, až se vybijí kondenzátory.

> **Před stavbou si přečti [známé problémy](#známé-problémy).** Výstup označený ±22 V dává
> s osazenými odpory jen asi ±20 V.

## Jak to funguje

```mermaid
flowchart LR
    K1["K1<br/>230 V"] --> F1["F1 a síťový filtr"]
    F1 --> F2["F2"] --> M1["Modul AC/DC M1"] --> V5["K3<br/>+5 V trvale, On-Off IV"]
    F1 --> REL["Relé REL1"] --> K2["K2<br/>primáry transformátorů"]
    CON1["CON1<br/>PSU_ON"] --> REL
    K2 -.-> TR["Transformátory<br/>mimo desku"]
    TR -.-> S1["K4"] --> R1["LM317 → 7808"] --> O1["K10, K11<br/>+8 V, volné"]
    TR -.-> S2["K5"] --> R2["LM317 → 7808"] --> O2["K12<br/>+8 V, přepínač vstupů"]
    TR -.-> S3["K6, K7"] --> R3["LM317 a LM337"] --> O3["K14<br/>±22 V, HYPA 1"]
    TR -.-> S4["K8, K15"] --> R4["usměrňovač a filtr"] --> O4["K9<br/>±24 V, Actidamp"]
```

Po připojení k síti běží jen modul M1. Dává 5 V pro procesor, který tak může čekat na tlačítko nebo
dálkový ovladač. Signál `PSU_ON` sepne relé, to připojí transformátory a naběhnou ostatní napětí.

## Výstupy

| Konektor | Napětí podle potisku | Skutečně | Provedení | Určení |
|---|---|---|---|---|
| `K3` | +5 V | 5 V, nejvýš 0,4 A podle M1 | trvale zapnuté | řídicí deska On-Off IV, `K2` |
| `K12` | +8 V | 8 V | dvoustupňová stabilizace | přepínač vstupů, přes `K5` na On-Off IV |
| `K13` | +8 V | 8 V | paralelně s `K12` | volný |
| `K10`, `K11` | +8 V | 8 V | dvoustupňová stabilizace, samostatná zem | volné |
| `K14` | ±22 V | asi ±20,2 V | LM317 a LM337 | HYPA 1 |
| `K9` | ±24 V | podle transformátoru | **bez stabilizace** | Actidamp |

- Přepínač vstupů nemá vlastní napájecí svorky. Z `K12` jde 8 V na `K5` řídicí desky, tam se stabilizuje
  na 5 V a plochým kabelem pokračuje do analogové části přepínače. Relé přepínače napájí trvalých 5 V z `K3`.
- Zem je na desce oddělená pro `K3`, pro `K10` s `K11`, pro `K12` s `K13`, pro `K14` a pro `K9`.
- Související projekt: řídicí deska a firmware [PreAmpCtrl](https://github.com/StavJi/PreAmpCtrl).

## Konektory

### Síťová část

| Konektor | Zapojení |
|---|---|
| `K1`, vstup 230 V | `L`, `N`, `PE` podle potisku, jedna svorka je volná |
| `K2`, primáry transformátorů | 1 = `N`, 2 = volná, 3 = `L` spínaná relé |

Relé rozpojuje jen fázi, oba kontakty jsou spojené paralelně.

### Sekundáry transformátorů

Deska transformátory nenese. Střídavé napětí je odhad podle použitých součástek, ověř ho podle
skutečného odběru.

| Konektor | Vinutí | Odhad |
|---|---|---|
| `K4` | jedno vinutí pro +8 V na `K10` a `K11` | asi 12 V |
| `K5` | jedno vinutí pro +8 V na `K12` a `K13` | asi 12 V |
| `K6`, `K7` | dvě vinutí, střed na `K6` pin 2 a `K7` pin 1 | 2 × 18 až 20 V |
| `K8`, `K15` | dvě vinutí, střed na `K8` pin 1 a `K15` pin 2 | 2 × 18 V |

- Filtrační kondenzátory jsou na 35 V. Napětí naprázdno po usměrnění se pod tuto mez musí vejít
  i při zvýšeném napětí v síti.
- Dvojice vinutí zapoj do série ve fázi. Mezi krajními vývody musí být dvojnásobek napětí jednoho vinutí.

### Výstupní svorky

| Konektor | Pin 1 | Pin 2 | Pin 3 |
|---|---|---|---|
| `K3` | zem | +5 V | |
| `K10`, `K11`, `K12`, `K13` | +8 V | zem | |
| `K14` | + | zem | − |
| `K9` | + | zem | − |
| `K17`, LED zapnuto | anoda | katoda, přes 470 Ω | |

### CON1: povel z řídicí desky

Na desce On-Off IV se stejný konektor jmenuje také `CON1`, kabel je 1:1.

| Pin | Tady | Na On-Off IV |
|---|---|---|
| 1 | emitor T1 | GND |
| 2 | zem 5 V | GND |
| 3 | `PSU_ON`, aktivní v jedničce | `PSU_ON` |
| 4, 6 | +5 V | propojené s pinem 5 |
| 5 | napájení cívky relé | propojený s piny 4 a 6 |

Cívka relé dostane 5 V až přes propojku na řídicí desce. Bez zapojeného kabelu tedy relé nesepne.

## Základní údaje

| Parametr | Hodnota |
|---|---|
| Rozměry | 75 × 205 mm, 2 vrstvy |
| Vstup | 230 V AC |
| Jištění | F1 T315mA pro celou desku, F2 T100mA pro modul M1 |
| Chlazení | společný profil SK 609, délka 94 mm |
| Osazení | klasické součástky, z jedné strany |
| Revize | 1.00, StavJi 2020 |

Výstupní napětí LM317 a LM337 je 1,25 V × (1 + R / 220 Ω) plus asi 50 µA × R, kde R je R4, R6, R8 nebo R10.

## Náhledy

| Síťová část | Usměrňovače a stabilizátory |
|---|---|
| [![Síťová část](hardware/img/schema_sitova_cast.png)](hardware/img/schema_sitova_cast.png) | [![Stabilizátory](hardware/img/schema_stabilizatory.png)](hardware/img/schema_stabilizatory.png) |

Horní strana:

![Horní strana desky](hardware/img/deska_horni.png)

Spodní strana při pohledu zespodu:

![Spodní strana desky](hardware/img/deska_spodni.png)

Náhledy jsou vykreslené ze souborů EAGLE a slouží jen pro orientaci. Pro výrobu použij `.brd`.
Popisky napětí a svorek jsou v souboru ve vlastní vrstvě 103, kterou je potřeba do potisku zahrnout.

## Známé problémy

Zjištěno kontrolou schématu, desky a katalogových údajů, ne měřením.

1. **Výstup ±22 V dává asi ±20,2 V.** S R8 a R10 = 3k3 vychází 20,2 V. Výrobce modulu HYPA 1 uvádí
   [napájení 2 × 22 V](https://www.customworks.cz/hypa1). Pro asi 21,9 V osaď 3k6. Transformátor pak musí
   mít dostatečnou rezervu pro stabilizátor.
2. **Všechny stabilizátory musí být od chladiče izolované.** Jsou na jednom profilu, ale jejich chladicí
   plošky mají různý potenciál: LM317 výstup, LM337 vstup, 7808 zem. Použij izolační podložky
   a průchodky a před zapnutím změř, že nikde není zkrat.
3. **CY1 a CY2 musí být bezpečnostní kondenzátory třídy Y.** Jsou zapojené mezi síť a ochranný vodič. Hodnota
   10n/3kV ve schématu třídu neurčuje. CX1 a CX2 musí být třídy X2, typy jsou uvedené ve schématu.
4. **Malé mezery u svorkovnice K1.** Mezi ploškami `PE` a `N` je 1,27 mm. Frézovaná drážka mezi nimi
   prodlužuje cestu po povrchu, vzdušnou vzdálenost ale ne. Fáze u F1 je 1,5 mm od okraje desky, od kovové
   stěny skříně proto potřebuje izolaci. Obojí ověř podle normy platné pro tvůj přístroj.
5. **Ochranný vodič je jen na jednom montážním otvoru**, tom u svorky `PE`. Chladič ani ostatní otvory
   uzemněné nejsou. Kovovou skříň uzemni samostatným vodičem přímo od síťového přívodu.
6. **T1 potřebuje dostatečné zesílení.** Budí se přes 4k7 z obvodu 40106, který dá jen malý proud. Podle odběru
   cívky relé vol BC337-40.
7. **Typ M1 a REL1 chybí ve schématu.** Na postavené desce je jako M1 osazený Vigortronix VTX-214-002-105
   (5 V, 0,4 A). Náhrada musí mít stejné vývody. Typ REL1 zatím není doplněný, musí mít cívku na 5 V DC
   a dva přepínací kontakty.
8. **Ochrana TVS2 na řídicí desce.** `K12` přivádí na její `K5` 8 V. Typ SMCJ5CA ze schématu On-Off IV se
   otevírá už od 6,4 V a trvale by se přetěžoval. Musí tam být SMCJ12CA, který je uvedený v atributech součástky.

## Oživení

Měření na síťové části dělej jen s izolovanými hroty a bez zátěže na výstupech.

1. Bez napájení změř odpor mezi `L`/`N` a všemi výstupy a mezi chladičem a ploškami stabilizátorů.
   Nikde nesmí být zkrat.
2. Připoj síť bez transformátorů. Na `K3` má být 5 V a svítit D11.
3. Odpoj síť, připoj řídicí desku přes `CON1` a `K3` a zkontroluj, že po zapnutí sepne relé a svítí D10.
4. Odpoj síť, připoj transformátory a znovu zapni. Změř napětí na `K9` až `K14` naprázdno.
5. Teprve potom připoj moduly, nejlépe postupně po jednom.

## Seznam součástek

<details>
<summary>Zobrazit seznam</summary>

| Ks | Hodnota | Pouzdro | Označení |
|---|---|---|---|
| 3 | LM317 | TO-220 | IC1, IC2, IC3 |
| 1 | LM337 | TO-220 | IO3 |
| 2 | 7808 | TO-220 | IO1, IO2 |
| 1 | BC337 (viz známé problémy) | TO-92 | T1 |
| 4 | můstek B250C1000 | DIL | U1, U2, U3, U5 |
| 8 | 1N4007 | DO-41 | D2–D9 |
| 1 | 1N4148 | DO-35 | D1 |
| 2 | LED 2,5 × 5 mm | – | D10, D11 |
| 1 | modul AC/DC Vigortronix VTX-214-002-105, 5 V / 0,4 A | 28 × 23 mm | M1 |
| 1 | relé 5 V, 2 přepínací kontakty | – | REL1 |
| 1 | tlumivka Talema CAV-3.1-1.2 | – | L2 |
| 8 | 1000u/35V | radiální | C3, C11, C19, C25, C31, C32, C34, C35 |
| 7 | 100u | RM3,5 | C1, C8, C10, C16, C18, C24, C30 |
| 4 | 10u | RM2,5 | C6, C14, C22, C28 |
| 8 | 100n fóliový | RM5 | C4, C5, C12, C13, C20, C21, C26, C27 |
| 6 | 100n | RM5 | C7, C9, C15, C17, C23, C29 |
| 2 | 330n třída X2 | RM15 | CX1, CX2 |
| 2 | 10n třída Y | RM10 | CY1, CY2 |
| 1 | 1M/2W | RM15 | R1 |
| 2 | 4k7 | 0207 | R2, R3 |
| 2 | 1k8 | 0207 | R4, R6 |
| 2 | 3k3 (pro ±22 V 3k6) | 0207 | R8, R10 |
| 4 | 220R | 0207 | R5, R7, R9, R11 |
| 3 | 470R | 0207 | R12, R13, R14 |
| 1 | pojistka T315mA s držákem | RM22,5 | F1 |
| 1 | pojistka T100mA s držákem | RM22,5 | F2 |
| 1 | chladič SK 609, 94 mm | – | H3 |
| 1 | svorkovnice 230 V, 4 póly | RM5 | K1 |
| 1 | svorkovnice 230 V, 3 póly | RM5 | K2 |
| 11 | svorkovnice ARK500/2 | RM5 | K3–K8, K10–K13, K15 |
| 2 | svorkovnice ARK500/3 | RM5 | K9, K14 |
| 1 | PSH02-02P | RM2,54 | K17 |
| 1 | MLW06 | RM2,54 | CON1 |

Do počtu nepatří montážní otvory, izolační podložky a transformátory.

</details>

## Obsah repozitáře

| Soubor | Obsah |
|---|---|
| `hardware/ozreg_III.sch` | schéma, EAGLE 6.4, 3 listy |
| `hardware/ozreg_III.brd` | deska, EAGLE 6.4 |
| `hardware/img` | náhledy |
