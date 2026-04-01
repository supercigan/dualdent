# DUALDENT s.r.o. — Web Summary

## Stav projektu
- [x] Scraping původního webu dualdentsro.cz
- [x] Návrh fontů a barevné palety
- [x] Vytvoření index.html (jednostránkový web)
- [x] Mobilní responsivita (320–428px)
- [ ] GitHub push (čeká)

## Design rozhodnutí

### Fonty
- **Nadpisy:** Playfair Display — elegantní serif, důvěryhodnost, prémiovost
- **Text:** Inter — moderní sans-serif, výborná čitelnost

### Barevná paleta
| Barva | Hex | Použití |
|-------|-----|---------|
| Námořní modrá | #1B3A5C | Primary, nav, headings |
| Teal | #2A9D8F | Accent, CTAs, ikonky |
| Zlatá | #C9A96E | Highlight, premium akcent |
| Světlé pozadí | #F5F7FA | Section bg |
| Tmavý text | #1A2332 | Body text |

## Obsah webu (z původního webu)

### Firma
- **Název:** DUALDENT s.r.o.
- **IČ:** 03582744
- **Stop stav:** Nepřijímá nové pacienty

### Lékaři
- MUDr. Jindřich Kliment — +420 739 790 149
- MUDr. Elen Stašková — +420 572 540 884

### Adresy
- Masarykovo náměstí 157/8, 686 01 Uherské Hradiště (hlavní)
- Burešín 500, 687 23 Ostrožská Lhota (pobočka, Kliment středy)

### Služby (6 karet)
1. Záchovná stomatologie
2. Estetická stomatologie
3. Protetika
4. Parodontologie
5. Endodoncie
6. Bělení zubů

### Pojišťovny (6)
VZP, VoZP, ČPZP, OZP, ZPŠ, RBP

## Struktura webu (sekce)
1. Nav (sticky, hamburger na mobilu)
2. Hero (full-screen, CTA tlačítka)
3. Alert banner (stop stav info)
4. O nás (grid: karta + features)
5. Služby (3×2 grid karet)
6. Lékaři (2 karty s ordinačními hodinami)
7. Pojišťovny (3×2 grid)
8. Kontakt (info + mapa)
9. Footer

## Technické detaily
- Pure HTML/CSS/JS, žádné frameworky
- CSS custom properties (variables)
- Intersection Observer pro fade-in animace
- Hamburger menu pro mobil
- Breakpointy: 1024px, 768px, 640px, 428px, 375px, 320px
- Všechny fonty min 16px, tlačítka min 44px, overflow-x: hidden
