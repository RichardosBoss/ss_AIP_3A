# Elektroinštalácie na Orave

## 1. Účel webstránky
Prezentácia ponuky elektroinštalačných služieb na hornej Orave.

## 2. Cieľová skupina a hlavná akcia
- **Cieľová skupina:** Bežní občania a majitelia domov na hornej Orave, ktorí potrebujú opravu poruchy alebo realizáciu novej elektroinštalácie v dome.
- **Čo má návštevník na stránke nájsť:** Prehľad služieb, ukážky realizovaných prác, orientačný cenník a rýchle kontakty (kde a kedy ste k dispozícii).
- **Hlavná akcia (v 1. verzii):** Prejsť na kontakty a telefonicky alebo e-mailom požiadať o obhliadku či opravu *(žiadosť cez formulár pribudne v ďalšej verzii)*.

## 3. Používateľské príbehy
- Ako majiteľ domu chcem vedieť, či a kedy mi môžete opraviť elektroinštaláciu, aby som si vedel naplánovať opravu.
- Ako majiteľ domu chcem vedieť, koľko približne stojí elektroinštalácia na celý dom, aby som si vedel odhadnúť rozpočet.
- Ako človek, ktorý má problém s elektrikou, chcem rýchlo zistiť kontakty, kedy a kde ste k dispozícii, aby som sa vám mohol hneď ozvať.

## 4. Štruktúra stránky (1. verzia)
1. **Hlavička** s logom, navigáciou a klikateľným telefónnym číslom (`tel:`) pre okamžité zavolanie z mobilu
2. **Hero sekcia** – hlavný nadpis s lokalitou (horná Orava) a dôrazom na bezpečnosť/poriadok (`[doplniť finálny text]`) + CTA tlačidlo „Kontaktujte nás“ (presmeruje na sekciu Kontakty)
3. **Služby** – prehľad ponúkaných prác `[doplniť presný zoznam, napr. nové rozvody, rekonštrukcie, opravy, revízie, bleskozvody]`
4. **Ukážky našich prác** – fotogaléria reálnych realizácií (najmä čisto zapojené rozvádzače, prípadne ukážky *pred a po*) `[doplniť fotky a krátke popisy]`
5. **CTA sekcia** – „Potrebujete obhliadku alebo opravu?“ (odkaz na sekciu Kontakty + krátky 3-krokový postup: kontakt → obhliadka → realizácia)
6. **Cenník** – orientačné ceny vybraných prác s jasnou poznámkou, že presná suma sa určí po obhliadke `[doplniť položky a orientačné sumy]`
7. **Kontakty + päta** – klikateľný telefón, e-mail, pôsobnosť na hornej Orave, dostupnosť / otváracie hodiny `[doplniť reálne údaje]`

## 5. Rozsah a obmedzenia 1. verzie (čo v nej NEBUDE)
- V prvej verzii ide iba o statický **frontend**, vizuálne zladený vo farbách zvoleného loga (**Smer 3 – Bezpečný Impulz**): `img/logo-svetle.svg` a `img/logo-tmave.svg`, podrobne definované v [DESIGN.md](DESIGN.md).
- Nebude tu prihlasovanie používateľov ani funkčný kontaktný/dopytový formulár (ten je naplánovaný do ďalšej verzie; dovtedy všetky CTA tlačidlá smerujú na sekciu Kontakty).

## 6. Inšpirácia
- Referenčný web: https://kalisdigital.sk/web-pre-elektrikar.html
- Úvodný vizuálny prvok: elektrická skrinka, ktorá sa otvorí pri rolovaní stránky.

## 7. Prevzaté prvky z analýzy konkurencie
Podrobnejší smer a odlíšenie sú rozpracované v [positioning.md](positioning.md). Z analyzovaných webov preberáme najmä prvky, ktoré v pôvodnom zadaní chýbali:
- **Dôveryhodnosť a odbornosť:** Viditeľne uviesť prácu podľa platných noriem, prípadne oprávnenia (vyhláška / revízie) a dôvody „Prečo si vybrať nás“ `[doplniť konkrétne oprávnenia / roky praxe]`.
- **Reálne fotografie namiesto fotobanky:** Ukazovať vlastné realizácie (čisté zapojenia rozvádzačov, rekonštrukcie *pred a po*), nie ilustračné obrázky.
- **Sociálny dôkaz (ak budú podklady):** Krátke recenzie alebo hodnotenia od reálnych zákazníkov z Oravy `[doplniť, ak sú k dispozícii]`.
- **Mobilná použiteľnosť:** Keďže ľudia pri poruche volajú najmä z mobilu, telefónne číslo musí byť okamžite klikateľné už v hornej časti stránky.

## 8. Zvolený vizuálny smer (Smer 3 – Bezpečný Impulz)
- **Vizuálna identita:** Vysokokontrastný servisný štýl podľa špecifikácie v [DESIGN.md](DESIGN.md) (`google-labs-code/design.md`).
- **Súbory loga v priečinku `/img`:**
  - [img/logo-svetle.svg](img/logo-svetle.svg) – verzia na svetlé pozadie (karbónová osemuholníková pečať `#14171A` so žltým rámikom a impulzom `#F5B800`).
  - [img/logo-tmave.svg](img/logo-tmave.svg) – verzia na tmavé pozadie a tmavú hlavičku webu (voltová pečať `#F5B800` s karbónovým rámikom a impulzom `#14171A`).
- **Farebná paleta:**
  - Primárna (Karbónová): `#14171A` (hlavička, nadpisy, kontúry, text na žltých CTA prvkoch)
  - Sekundárna (Grafitová oceľ): `#4B5563` (popisy a sekundárny text)
  - Akcentová (Bezpečnostná voltová): `#F5B800` (CTA tlačidlá, impulz loga, zvýraznenia – **vždy párovať výhradne s `#14171A`**)
  - Neutrálna (Dielenský betón): `#F4F5F6` (podklad stránky) a `#FFFFFF` (karty)
- **Typografia:** `Barlow` (nadpisy), `Inter` (bežný text), `JetBrains Mono` (telefónne čísla, normy STN, označenia ističov v rozvádzači).


