---
name: "Bezpečný Impulz — Elektroinštalácie na hornej Orave"
description: "Vysokokontrastná úžitková identita pre rýchly servis porúch, revízie, normy STN a čisté rozvádzače na hornej Orave."
colors:
  primary: "#14171A"
  secondary: "#4B5563"
  tertiary: "#F5B800"
  neutral: "#F4F5F6"
  surface-elevated: "#FFFFFF"
  border-subtle: "#D1D5DB"
typography:
  h1:
    fontFamily: "Barlow"
    fontSize: "2.625rem"
    fontWeight: 800
    lineHeight: 1.12
  h2:
    fontFamily: "Barlow"
    fontSize: "1.875rem"
    fontWeight: 700
    lineHeight: 1.2
  body-md:
    fontFamily: "Inter"
    fontSize: "1rem"
    fontWeight: 400
    lineHeight: 1.55
  label-caps:
    fontFamily: "JetBrains Mono"
    fontSize: "0.75rem"
    fontWeight: 700
    letterSpacing: "0.08em"
spacing:
  unit: "4px"
  sm: "8px"
  md: "16px"
  lg: "28px"
  xl: "56px"
rounded:
  none: "0px"
  sm: "4px"
  md: "6px"
elevation:
  card: "0 1px 0 rgba(20, 23, 26, 0.12)"
  cabinet: "0 10px 24px rgba(20, 23, 26, 0.22)"
components:
  button-cta:
    backgroundColor: "{colors.tertiary}"
    textColor: "{colors.primary}"
    borderColor: "{colors.primary}"
    borderRadius: "{rounded.sm}"
    padding: "10px 18px"
  card-service:
    backgroundColor: "{colors.surface-elevated}"
    borderColor: "{colors.border-subtle}"
    borderRadius: "{rounded.md}"
---

## Overview
Bezpečný Impulz je vizuálny systém pre elektroinštalácie a servis na hornej Orave (Námestovo, Tvrdošín, Trstená a okolie). Navrhnutý je pre okamžitú dôveru v krízových situáciách (výpadok prúdu, akútna porucha z mobilu) aj pri plánovaní nových rozvodov a rekonštrukcií domov. Symbolika vychádza z certifikačnej osemuholníkovej pečate, VDE izolovaného náradia a prehľadných rozvádzačov podľa platných noriem STN.

## Colors
- **Primary (`{colors.primary}`):** Karbónová čierna pre vysokokontrastnú hlavičku, osemuholníkovú pečať loga, hlavné nadpisy a pevné texty na žltom podklade.
- **Secondary (`{colors.secondary}`):** Grafitová oceľ pre technické popisy, doplnkové poznámky v cenníku a sekundárne ovládacie prvky.
- **Tertiary (`{colors.tertiary}`):** Bezpečnostná voltová žltá vyhradená pre primárne CTA (`tel:` zavolanie, požiadanie o obhliadku) a vnútorný impulz loga. Vždy musí byť párovaná výlučne s `{colors.primary}` (kontrast 9.6:1).
- **Neutral (`{colors.neutral}`):** Neutrálne svetlé pozadie pre pohodlné a prehľadné čítanie obsahu bez únavy očí.

## Typography
Nadpisy používajú `Barlow` (váhy 700–800) s úderným, technicky čistým rytmom a plnou podporou slovenskej diakritiky. Bežný text pre majiteľov domov je v `Inter` (400/500) pre maximálnu čitateľnosť na mobile. Telefónne čísla, otváracie hodiny, normy a označenia ističov v otvárajúcej sa elektrickej skrinke používajú `JetBrains Mono` (700).

## Layout
Kompaktná, prehľadná mriežka optimalizovaná predovšetkým pre mobilnú obrazovku: klikateľné telefónne číslo (`tel:`) a pôsobnosť na hornej Orave sú viditeľné hneď nad ohybom. Šírka hlavného kontajnera je max. `1200px` s rozstupmi zo stupnice `spacing`.

## Elevation & Depth
Namiesto mäkkých rozmazaných tieňov používaj ostré `1px`–`2px` kontúry (`{colors.border-subtle}` alebo `{colors.primary}`). Hlbší tieň `{elevation.cabinet}` je vyhradený iba pre interaktívnu otvárajúcu sa elektrickú skrinku v Hero sekcii.

## Shapes
Technické malé zaoblenie `{rounded.sm}` (`4px`) pre tlačidlá a štítky a `{rounded.md}` (`6px`) pre karty služieb a cenníka, doplnené o 45° skosené rohy inšpirované osemuholníkovou pečaťou loga.

## Components
- **Header:** Tmavá karbónová lišta `{colors.primary}` s logom `logo.svg` vľavo, krátkou navigáciou a vysoko viditeľným tlačidlom `button-cta` s klikateľným telefónnym číslom (`tel:`) vpravo.
- **Hero Cabinet:** Otvárajúca sa elektrická skrinka pri rolovaní má karbónový plášť `{colors.primary}`, žlté akcenty `{colors.tertiary}` a prehľadné značenie obvodov (230/400V, L1/L2/L3, FI, PE, N).
- **Service & Price Cards:** Používajú `{colors.surface-elevated}` s ostrým okrajom `{colors.border-subtle}` a jasne oddelenou orientačnou sumou.

## Do's and Don'ts
- **Do:** Vždy páruj `{colors.tertiary}` (`#F5B800`) výlučne s tmavým písmom `{colors.primary}` (`#14171A`) pre garantovaný kontrast minimálne 9.6:1.
- **Do:** Používaj reálne fotografie čisto zapojených rozvádzačov a ukážky *pred a po* v ostrých rámoch.
- **Don't:** Nikdy nepoužívaj biely text na žltom tlačidle ani žltý text na svetlom podklade `{colors.neutral}` (neprejde WCAG kontrastom).
- **Don't:** Nepridávaj neónové žiary, korporátny žargón ani fotobankové ilustrácie.
