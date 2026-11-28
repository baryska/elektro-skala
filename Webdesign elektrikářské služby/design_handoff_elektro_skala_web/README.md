# Handoff: Web Elektro Skála (jednostránková prezentace)

## Přehled
Jednostránkový prezentační web pro živnostníka – elektrikáře Václava Skálu (Elektro Skála). Cíl webu: získat poptávku (formulář) nebo telefonát. Cílová skupina: domácnosti (drobné práce, chytrá domácnost) a B2B (SVJ, firmy, školy – servisní paušály). Region: Berounsko, Praha, Střední Čechy. Jazyk: čeština (`<html lang="cs">`).

## O přiložených souborech
Soubory v tomto balíčku jsou **designové reference vytvořené v HTML** – prototyp ukazující zamýšlený vzhled a chování, **ne produkční kód ke zkopírování**. Úkolem je **znovu vytvořit tento design v cílovém prostředí** podle jeho zavedených vzorů. Pokud žádný codebase zatím neexistuje, zvol nejvhodnější jednoduchý stack pro statický web (doporučení: Astro nebo čisté HTML + CSS, bez těžkého JS frameworku; formulář přes serverless endpoint nebo službu typu Formspree).

Prototyp `Elektro Skala.dc.html` používá interní runtime (`support.js`) a všechny styly má **inline** v atributech `style` (hover/focus v atributech `style-hover` / `style-focus`). Značky `<sc-if>` jsou podmíněné vykreslení, `{{ … }}` jsou hodnoty z logiky na konci souboru. **Runtime ani inline zápis nepřebírej** – styly přepiš do běžného CSS podle `tokens.css`. Inline hodnoty v prototypu jsou zdrojem pravdy pro přesné rozměry.

## Věrnost
**High-fidelity.** Barvy, typografie, rozestupy, rádiusy a texty jsou finální – implementuj je přesně. Výjimky: dvě fotografie jsou placeholdery (viz Assety) a fakturační údaje mají zástupný text `[doplnit]`.

## Struktura stránky
Pořadí shora dolů. Každá sekce má vnitřní kontejner `max-width:1200px; margin:0 auto`. Standardní padding sekce: `clamp(56px,8vw,112px)` svisle, `clamp(20px,5vw,64px)` vodorovně.

### 1. Navigace (`<header>`, sticky)
- `position:sticky; top:0; z-index:50`, pozadí `#1f3a5f`, spodní linka `1px #3a5680`.
- Vnitřní řádek: flex, `justify-content:space-between`, `align-items:center`, `flex-wrap:wrap`, `gap:10px 28px`, padding `14px clamp(16px,4vw,40px)`.
- **Logo** vlevo: `assets/logo-inverzni.png`, výška `clamp(56px,7vw,84px)`, odkaz na `#top`. Logo má být výrazné – lišta je díky němu vysoká cca 112 px.
- **Menu** uprostřed (flex, `gap:6px 26px`, zalamuje se): Služby (`#sluzby`) · Paušály pro firmy a SVJ (`#pausaly`) · Proč já (`#proc-ja`) · Kontakt (`#kontakt`). 15px/500, barva `#c9d3e1`, hover `#fff`, bez podtržení.
- **Tlačítko telefonu** vpravo: `+420 737 88 77 44`, `href="tel:+420737887744"`, pill, pozadí akcent, text `#1f3a5f`, 15px/700, padding `11px 18px`, min-height 44px.
- Na úzkých šířkách se menu zalomí pod logo a tlačítko. Tlačítko telefonu musí zůstat vždy viditelné.

### 2. Hero (`#top`)
- Pozadí `#1f3a5f`, text bílý. Padding `clamp(48px,7vw,104px) clamp(20px,5vw,64px) clamp(56px,7vw,96px)`.
- Mřížka 2 sloupce (`.grid-hero`), na mobilu 1 sloupec.
- **Vlevo:**
  - H1: „Elektroinstalace, chytrá domácnost a technická správa. **Dopřejte si jiný přístup.**“ – poslední věta barvou akcentu. `clamp(32px,4.6vw,56px)`, 800, lh 1.06, ls −0.025em, `text-wrap:balance`.
  - Podnadpis: „Spolehlivý elektrikář s přesahem do IT, sítí a zabezpečení pro Berounsko, Prahu a Střední Čechy. Od výměny jediné zásuvky přes kamery a Wi-Fi až po pravidelnou správu firem a SVJ.“ – `clamp(17px,1.5vw,20px)`, barva `#c9d3e1`, max-width 560px, margin-top 26px.
  - **Žádná CTA tlačítka ani lišta důvěry** – byly záměrně odstraněny.
- **Vpravo:** fotografie (v prototypu pruhovaný placeholder), `aspect-ratio:4/4.4`, max-height 520px, max-width 560px, rádius 20px, okraj `1px #3a5680`.
- V prototypu existují dvě vypínatelné varianty, které **nejsou výchozí** a nemusí se implementovat: krátký nadpis „Elektro Skála – prostě zapojeno.“ a formulář místo fotky.

### 3. Služby (`#sluzby`)
- Pozadí stránky `#f5f6f8`. H2 „Služby“.
- Mřížka 4 karet 2×2 (`.grid-services`), na mobilu 1 sloupec.
- **Karta:** bílá, okraj `1px #dde2ea`, rádius 20px, padding `clamp(24px,3vw,36px)`, flex column, gap 16px. Bez ikon, čísel a štítků (záměrně čistý design).
  - H3 24px/700, lh 1.2.
  - Úvodní odstavec, barva `#3a4a63`.
  - Seznam bez odrážek: každý řádek `padding:10px 0; border-top:1px solid #e6eaf0`, 16px.
- **Obsah karet** (přesné texty viz prototyp):
  1. Drobné elektropráce
  2. Chytrá domácnost, sítě a kamery (položky začínají tučným názvem: „Chytrá domácnost bez sekání zdí:“, „Kamerové systémy:“, „Datové sítě a Wi-Fi:“, „Pohony a přístupy:“)
  3. Elektroservis, opravy a havárie
  4. Správa nemovitostí, firem a SVJ – dole odkaz „Zobrazit paušály →“ (`#pausaly`), 15px/700, podtržení akcentem 2px, offset 5px.

### 4. Paušály (`#pausaly`)
- Pozadí `#e6ebf2`.
- H2 „Elektroslužby vždy po ruce. Servisní paušály pro firmy, školy a SVJ.“ – přes celou šířku kontejneru.
- Odstavec pod ním také přes celou šířku, 18px, `#3a4a63`, margin `20px 0 clamp(28px,4vw,48px)`.
- 3 cenové karty vedle sebe (`.grid-pricing`), na mobilu pod sebou. Stejná výška, tlačítko přitlačené dolů (`margin-top:auto`).
- **Karta paušálu:** rádius 20px, padding `clamp(24px,3vw,34px)`, flex column.
  - Název: IBM Plex Mono 13px/500, ls 0.1em, verzálky.
  - Podtitul 15px, tlumený.
  - Cena 40px/800, pod ní „měsíčně“ 15px.
  - Řádky parametrů (`<dl>`): flex `space-between`, gap 16px, padding `11px 0`, horní linka; popisek tlumený, hodnota 600, zarovnaná vpravo, 15.5px.
  - Tlačítko „Mám zájem“ → `#kontakt`.
- **Základ a Komplet:** bílá karta, okraj `1px #d3dae4`, linky `#e6eaf0`, popisky `#51607a`, tlačítko outline (`1.5px #1f3a5f`, hover: plné modré s bílým textem).
- **Standard (zvýrazněný, prostřední):** pozadí `#1f3a5f`, text bílý, název barvou akcentu, popisky `#c3cfdf`, linky `#3a5680`, stín `0 18px 40px rgba(31,58,95,.22)`, tlačítko plné akcentové. Bez štítku „nejčastější volba“.

| | ZÁKLAD | STANDARD | KOMPLET |
|---|---|---|---|
| Pro koho | Pro SVJ a bytové domy | Pro firmy a provozovny | Elektro + IT a kamery |
| Cena | 1 490 Kč měsíčně | 2 990 Kč měsíčně | 4 490 Kč měsíčně |
| V ceně | 1,5 hod. práce měsíčně | 3 hod. práce měsíčně | 5 hod. práce měsíčně |
| Prevence | 1× za čtvrtletí (pochůzka) | 1× měsíčně (rozvaděče, RCD) | 1× měsíčně (elektro + sítě/kamery) |
| Dojezd (běžně) | do 48 hodin | do 24 hodin | do 24 hodin |
| Havárie | do 4 hodin | do 4 hodin | do 2 hodin (+ vzdálená diagnostika) |
| Sleva nad limit | 10 % z hodinové sazby | 15 % z hodinové sazby | 20 % z hodinové sazby |
| Revize | Hlídání lhůt a zajištění | Hlídání lhůt a zajištění | Hlídání lhůt vč. spotřebičů |

- Poznámka pod kartami, 14px `#51607a`, max-width 820px: „Spotřebovaný materiál se účtuje zvlášť dle skutečné spotřeby. Paušál platí pro oblast Berounska, Prahy a okolí. Potřebujete řešení na míru? Rád připravím individuální nabídku.“ (poslední věta je odkaz na `#kontakt`, 600).

### 5. Proč já (`#proc-ja`)
- Mřížka 2 sloupce (`.grid-split`, `align-items:center`, gap `clamp(32px,5vw,80px)`).
- **Vlevo:** portrét (placeholder), `aspect-ratio:4/5`, max-height 560px, rádius 20px.
- **Vpravo:** H2 „Řemeslo dělané s hlavou a technickým přesahem“ + dva odstavce 18px `#3a4a63` (texty viz prototyp). Bez štítků.

### 6. Jak probíhá spolupráce
- Pozadí `#1f3a5f`, text bílý, padding svisle `clamp(56px,8vw,104px)`. H2 „Jak probíhá spolupráce“.
- 4 kroky v řadě (`.grid-steps`), při zúžení 2×2, na mobilu 1 sloupec.
- **Krok:** horní linka 2px (první krok akcentem, ostatní `#3a5680`), padding-top 20px; číslo 52px/800 barvou akcentu; H3 20px/700, margin `16px 0 8px`; text 16px `#c9d3e1`.
- Kroky: 1 Ozvěte se · 2 Domluva a odhad ceny · 3 Čistá realizace · 4 Předání a podpora (texty viz prototyp).

### 7. Kontakt (`#kontakt`)
- Mřížka 2 sloupce (`.grid-split`, `align-items:start`).
- **Vlevo:** H2 „Potřebujete elektrikáře? Ozvěte se.“, pod ním „Václav Skála – Elektro Skála“ (18px/700). Pak 4 řádky s horní linkou `1px #d3dae4` (poslední i spodní), každý `grid-template-columns:100px minmax(0,1fr)`, gap 16px, padding `16px 0`. Popisek: IBM Plex Mono 12px, verzálky, ls 0.08em, `#51607a`.
  - Telefon: `+420 737 88 77 44` jako `tel:` odkaz, 26px/800, podtržení akcentem 3px, offset 6px. Pod ním 14.5px: „Pokud právě pracuji a nemohu vzít telefon, zavolám vám co nejdříve zpět.“
  - E-mail: `vaclav@elektroskala.cz` (`mailto:`), 600.
  - Působnost: Beroun, Hořovice, Praha-západ, Praha a okolí.
  - Fakturace: IČO, sídlo, Oprávnění TIČR č. – **zatím `[doplnit]`, vyžádej si od klienta.**
- **Vpravo:** bílý box (okraj `1px #dde2ea`, rádius 20px, padding `clamp(24px,3vw,40px)`) s formulářem:
  - Nadpis „Nezávazná poptávka“ 24px/800.
  - Pole: „Jméno a příjmení“ (required), „Telefon nebo e-mail“ (required), „S čím potřebujete pomoci?“ (textarea, 5 řádků, placeholder „např. zapojení desky, oprava zásuvky, poptávka paušálu pro SVJ…“). Label 14.5px/600 nad polem, gap 7px; pole viz `.input` v `tokens.css`.
  - Tlačítko „Odeslat poptávku“: pill, akcent, 700, padding 17px, min-height 54px, přes celou šířku.
  - Pod ním 13.5px: „Ozvu se zpravidla do jednoho pracovního dne.“

### 8. Patička
- Pozadí `#1f3a5f`, text `#c3cfdf` 14.5px, padding `32px clamp(20px,5vw,64px)`.
- Flex, `space-between`, zalamuje se, gap `18px 32px`: logo (výška 44px) · „© 2026 Václav Skála · Beroun, Praha a Střední Čechy“ · tlačítko „Zavolat: +420 737 88 77 44“ (`tel:`, pill, akcent, padding `12px 20px`).

## Interakce a chování
- **Kotvy:** plynulé scrollování (`scroll-behavior:smooth`); sekce s id mají `scroll-margin-top:120px` kvůli vysoké sticky liště.
- **Hover:** akcentová tlačítka `filter:brightness(1.08)`; outline tlačítka se vyplní modrou; odkazy v menu zbělají. Bez animací a přechodů navíc.
- **Focus polí:** bez outline, okraj `#1f3a5f`. Při implementaci doplň viditelný `:focus-visible` i pro odkazy a tlačítka (přístupnost).
- **Formulář:** v prototypu jen maketa – po odeslání se formulář nahradí potvrzením: kosočtverec v akcentu, „Děkuji, poptávka odeslána.“ (26px/800) a „Ozvu se vám co nejdříve. Pokud to spěchá, volejte 737 88 77 44.“ V produkci: skutečné odeslání na e-mail `vaclav@elektroskala.cz`, stav odesílání (disabled tlačítko), chybový stav s možností zavolat, ochrana proti spamu (honeypot). Validace: jméno a kontakt povinné; kontakt přijmi jako telefon nebo e-mail.
- **Responzivita:** vše řešeno přes `auto-fit` mřížky a `clamp()` bez media queries (viz třídy `.grid-*` v `tokens.css`). Cílové chování: služby 2×2 → 1; paušály 3 → 1; kroky 4 → 2×2 → 1; hero a kontakt 2 → 1. Dotykové cíle min. 44 px.
- **Mobil:** telefonní tlačítko (`tel:+420737887744`) musí být vždy na očích – ve sticky liště a v patičce.

## Stav
- `sent: boolean` – formulář odeslán (přepíná formulář / potvrzení).
- Při reálné implementaci přidej `submitting` a `error`.
- Žádné načítání dat; obsah je statický.

## Design tokeny
Kompletní sada je v `tokens.css` (barvy, typografie, rozměry, rádiusy, stín, mřížky, základní komponenty). Shrnutí:
- **Barvy:** modrá `#1f3a5f`, akcent žlutá `#f4b82e` (alternativa tyrkysová `#2ec4b6` – nepoužívat, pokud klient neřekne), pozadí `#f5f6f8`, podbarvení `#e6ebf2`, karty `#ffffff`, text `#1f3a5f` / `#3a4a63` / `#51607a`, na modré `#ffffff` / `#c9d3e1` / `#c3cfdf`.
- **Fonty:** Archivo 400–800 (vše), IBM Plex Mono 400–500 (názvy paušálů, popisky v kontaktu).
- **Rádiusy:** tlačítka pill (999px), karty a obrázky 20px, pole 12px.
- **Stín:** jen zvýrazněný paušál.

## Assety
- `assets/logo-inverzni.png` – logo dodané klientem, bílá inverzní verze (1348×517, průhledné pozadí). Použitelné **jen na modrém podkladu**. Pro favicon, OG obrázek a světlé podklady si vyžádej barevnou/vektorovou verzi.
- **Fotografie chybí** – v prototypu pruhované placeholdery s popisem:
  - Hero: detail moderního rozvaděče s chytrými relé / čistá instalace, tmavší tonalita.
  - Proč já: Václav Skála – civilní, sympatický portrét v čistém polotriku s logem, světlé pozadí.
- Žádné ikony – design je záměrně bez ikon, štítků a odrážek. Nepřidávej je.

## Doporučení k implementaci
- Sémantické HTML (`header`, `nav`, `main`, `section`, `footer`), jedna `h1`, `lang="cs"`.
- SEO: title a meta description s lokalitou (elektrikář Beroun, Praha-západ), strukturovaná data `LocalBusiness` / `Electrician` (telefon, e-mail, oblast působnosti).
- Fonty hostuj lokálně s `font-display:swap`; obrázky ve WebP/AVIF s `width`/`height`.
- Výkon: statický web, minimum JS (jen formulář).

## Soubory
- `Elektro Skala.dc.html` – HTML prototyp (design reference; otevři v prohlížeči spolu se `support.js` a složkou `assets/`).
- `support.js` – runtime prototypu, **nepoužívat v produkci**.
- `tokens.css` – design tokeny a základní třídy připravené k převzetí.
- `assets/logo-inverzni.png` – logo.
