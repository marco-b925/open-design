# 2-Pager Visual Mini-Report — "Der persönliche Filter"

## Intent summary

Ein 2-Pager Visual-Mini-Report für **Geschäftsführer:innen und HR-Verantwortliche im DACH-Mittelstand (200–2.000 MA)**, der ein einziges Argument trägt:

> **Jeder Mensch lebt heute in einer immer stärker individualisierten Medienwelt. Wer als Arbeitgeber im persönlichen Filter eines jungen Menschen nicht durchdringt, existiert nicht — und ab 2028 entscheiden KI-Agenten, ob ein Unternehmen überhaupt noch wahrnehmbar ist.**

Die These steht oben. Drei Konsequenzen ziehen die Linie nach unten. Die Azubi-Recruiting-Benchmark-Daten aus dem Quelldokument stützen die Konsequenzen — sie sind nicht mehr das Thema, sondern der Beweis.

Visuell: **Excalidraw-style hand-drawn** Visuals (wobbly strokes, sketchy figures, doodle annotation arrows) auf **Beyond925 Cream-Canvas** (Chillax + Satoshi, Navy + Teal). Die rauen Skizzen signalisieren *audit-grade honesty*, das Beyond925-Layout signalisiert *Marken-Vertrauen* — die Spannung zwischen beiden ist der redaktionelle Move.

---

## Deliverable

A single standalone `index.html` in project root. Zwei `<section class="page">` Blöcke, gestapelt, jede Seite ist ein fester Desktop-Canvas (1600×1180px), scale-to-fit auf das Viewport. **Desktop-only, fixed canvas** — kein responsive Varianten-Switcher.

---

## Visual direction (locked)

**Brand-Layer (Beyond925) — an `:root` gebunden:**
- Canvas: Cream `#f6f5ef`
- Ink-Strong `#061026`, Ink-Muted `#4a5878`, Border (alpha) `#dbdbdb` / `#ffffffb3`
- Akzent Teal `#35d6de` (Eyebrow-Dot, Live-Indikator, **max. 2 visible uses pro Seite**)
- Navy Primary `#2a508d` (nur im CTA-Strip am Ende von Page 2)
- Display Chillax → Satoshi-Fallback · Body Satoshi → system-ui Fallback · Mono für Zahlen
- Radius 10px UI · 14px Input · 32px Cards · 9999px Pills

**Excalidraw-Layer (rough.js) — über die Marke gelegt, nicht unter sie:**
- Library: `roughjs@4.6.6` per CDN
- Default-Style: `roughness: 1.6`, `bowing: 1.2`, `stroke: '#061026'`, `fillStyle: 'hachure'` für Volumen, `fillStyle: 'cross-hatch'` für Kontrast-Schatten
- Akzent-Striche (Teal): `roughness: 0.9`, `fillStyle: 'zigzag'` — liest sich als *intentional highlighted*, nicht als *zufällig gezeichnet*
- Labels bleiben in Satoshi (Italic 400) — keine Pseudo-Handwriting-Fonts (würde Vertrauen unter das Niveau eines Audit-Reports drücken)
- Skizzen-Hintergrund: 8-px-Baseline + blass pencil-stroke guide-Linien alle 80px (`stroke: #06102610`)

**Combined posture:**
- Cream-Paper-Texture (`linear-gradient(#f6f5ef → #efeee8)` + 0.5% noise SVG inline) → liest sich als gedruckter A4-Spread
- Ein decisive flourish pro Seite (siehe unten). Nicht mehr.
- Keine Emojis als Icons (Beyond925-Voice-Regel), keine Stock-Vektoren, keine 5-Sterne-Ratings — nur rauen Skizzen-Look

---

## Narrative arc (die These als Wirbelsäule)

```
THESE        →  Hyper-Personalisierung als unausweichliche Medienrealität
   │
KONSEQUENZ 1 →  „Wer nicht durchdringt, existiert nicht."
   │              ↳ Mittelständler werden in 5.000+ Inhalten/Tag unsichtbar
KONSEQUENZ 2 →  „Employer Branding ist Performance-Marketing."
   │              ↳ Talent-Kampf = Aufmerksamkeits-Kampf in gesättigtem Filter
KONSEQUENZ 3 →  „2028 entscheiden KI-Agenten, wer Arbeitgeber ist."
                  ↳ 50% organischer Traffic mediiert durch AI-Agenten
   ↓
PROOF        →  Azubi-Recruiting-Daten aus dem Benchmark-Report:
                  87.000 €/Jahr = Preis der Unsichtbarkeit für 500-MA-Mittelständler
                  5 Missverständnisse = 5 Wege, im Filter zu verschwinden
   ↓
SOLUTION     →  Three-step system (Sichtbarkeit · Talent Journey · Beyond Score)
                  ↳ matched Beyond925's kanonische Timeline-Mechanik
```

---

## Page 1 — "Hyper-Personalisierung verändert das Spiel"

**Goal:** die These above the fold droppen, dann die 3 Konsequenzen als visuell trennscharfe Einheiten etablieren — jede Konsequenz kriegt einen eigenen Daten-Anker und ein eigenes rohes Visual. Der Leser verlässt Page 1 mit: *"Das gilt für alle, aber für mich als Arbeitgeber gilt es existenziell."*

### Layout (top → bottom)

1. **Masthead** (110px)
   - Eyebrow-Pill: `MINI-REPORT · DACH-MITTELSTAND · 2026` mit pulsing teal Dot (Beyond925 'live' style)
   - Display-Headline (Chillax 600, 88px, `letter-spacing: -0.03em`, `text-wrap: balance`, max 9ch Breite): *"Der persönliche Filter."*
   - Sub-Headline (Satoshi 400, 22px): *"Wie Hyper-Personalisierung Employer Branding zum Performance-Marketing macht."*
   - Rechts: **hand-drawn filterbubble** (rough.js) — eine gestrichelte Blase um einen kleinen Stick-Figure, sieben winzige Content-Dots dringen durch, fünfundvierzig prallen ab. Visualisiert These + Konsequenz 1 in *einem* Bild.

2. **Lead-Prose — die These selbst** (200px)
   - Drei kurze Absätze (Satoshi 400, 17px, line-height 1.65, max-width 720px), die diese Sätze tragen:
     - *"Soziale Medien haben den Anfang gemacht. Algorithmen zeigen nur noch, was Nutzer:innen ohnehin klicken würden."*
     - *"KI vollendet das — generativ, in Echtzeit, auf jede Person einzeln zugeschnitten."*
     - *"Was bleibt, ist ein Filter, der täglich entscheidet, welche Botschaften in welchen Kopf gelangen — und welche nicht."*
   - Darunter ein Mono-Fact-Strip: *"5.000+ Inhalte konkurrieren täglich um die Aufmerksamkeit jedes einzelnen Nutzers."* (Quelle-Block unten rechts als Mono-Pin, klein)

3. **Drei Konsequenzen — signature trio** (440px, der entscheidende Block von Page 1)
   - 3 Columns, gleichmäßig verteilt, jede Column ~480px breit, gleiche Höhe
   - Jede Column ist eine **dichte Daten-Karte** mit vier Layern:
     - **Layer 1 — die Nummer**: sketchy percent-stamp oder sketched Zahl (Mono 600, ~68px, teal accent für die kritische Zahl)
     - **Layer 2 — die Konsequenz in 6 Worten** (Chillax 600, 24px)
     - **Layer 3 — die Daten-Anker** (Satoshi 400, 15px, 2–3 Zeilen) mit den belegbaren Fakten
     - **Layer 4 — die Implikation für Arbeitgeber** (Mono 13px italic, muted)

   - **Column C1 — "Existenz":**
     - Sketched-Zahl: `100%` (gestrichelter Kreis, schraffiert)
     - Headline: *"Wer nicht durchdringt, existiert nicht."*
     - Daten: *"5.000+ Inhalte pro Tag. Alignierte Botschaften werden ausgefiltert, bevor sie das Bewusstsein erreichen. Generische Markenstimmen verschwinden im Rauschen."*
     - Implikation für Arbeitgeber: *"Eine Karriereseite, die wie alle aussieht, generiert null Aufmerksamkeit."*
     - Excalidraw-Visual unten: scattered dot grid mit einem einzigen durchdringenden Pfad

   - **Column C2 — "Performance":**
     - Sketched-Zahl: `~ 87.000 €` (Mono, im banknote-stamp Stil)
     - Headline: *"Employer Branding wird Performance-Marketing."*
     - Daten: *"Benchmark für 500-MA-Mittelständler mit 10 Ausbildungsplätzen: fünfstellige Sicht-Kosten + 42.000 € durch unbesetzte Plätze + 18.000 € Fehlbesetzungen. Talent-Kampf = Aufmerksamkeits-Kampf."*
     - Implikation für Arbeitgeber: *"Reichweite, CTR und Conversion sind jetzt HR-KPIs. Hiring-Funnel-Metriken gehören in jede Geschäftsführungs-Review."*
     - Excalidraw-Visual unten: two competing funnels (links:HR-Mentalität, rechts:Performance-Marketing-Mentalität), beide sketched kollabierend vs konvertierend

   - **Column C3 — "Zukunft":**
     - Sketched-Zahl: `≥ 50%` (teal accent, sketched stamp)
     - Headline: *"KI-Agenten entscheiden, wer Arbeitgeber ist."*
     - Daten: *"Bis 2028 mediiert eine wachsende Mehrheit des organischen Traffics durch AI-Agenten, die vorauswählen, welche Unternehmen überhaupt sichtbar sind. Arbeitgebermarken ohne klare digitale Identität werden in dieser Vor-Auswahl gestrichen."*
     - Implikation für Arbeitgeber: *"Wer heute keine individuell relevante, AI-lesbare Arbeitgebermarke aufbaut, kämpft 2028 gegen Unsichtbarkeit."*
     - Excalidraw-Visual unten: AI-Agent als Mittler-Rough-Doodle, der eine kleine Auswahl von Unternehmen an User weiterleitet — der Rest wird aussortiert (gestrichelt)

4. **Bridge-Strip** (80px, navy-alpha background `#14234b14`)
   - Eyebrow-Pill: `BELEG AUS DER PRAXIS →`
   - Kurzprosa: *"Diese drei Konsequenzen klingen abstrakt. Sie sind im DACH-Mittelstand bereits messbar — am deutlichsten im Azubi-Recruiting."*
   - Klick-Pfeil nach rechts: `→ Seite 2`

5. **Footnote-Band** (40px, am unteren Rand)
   - Mono: *„Quellen: Gartner Forecast 2025, Bertelsmann Stiftung, BIBB, DIHK, Azubi-Recruiting-Trends 2026, Beyond925-Auswertungen 2024–2026."*

### Der "decisive flourish" auf Page 1

Das **`Filter-Bubble-Doodle`** oben rechts: eine rauhe gestrichelte Blase, in der ein Stick-Figure sitzt; sieben kleine Content-Dots mit Beschriftung (*„Social", „News", „Email"* etc.) durchdringen den Bubble-Rand ins Innere, fünfundvierzig prallen an der Außenkante ab. Es macht die gesamte These in *einem* Bild lesbar — Algorithmus als Filterwand.

---

## Page 2 — "Azubi-Recruiting im Filter"

**Goal:** die Azubi-Recruiting-Daten des Quelldokuments als konkreten Existenz-Beweis für die drei Konsequenzen von Page 1 darstellen. Kein neues Argument, sondern Beweisführung. Den Leser mit einem 3-Schritt-System und einer konkreten Einstiegs-Aktion rauslassen.

### Layout (top → bottom)

1. **Mini-Masthead** (110px)
   - Eyebrow-Pill: `BELEG · DACH-MITTELSTAND · AZUBI-RECRUITING 2026`
   - Display-Headline (Chillax 600, 48px): *"Azubi-Recruiting spielt heute in genau diesem Filter."*
   - Sub-Headline (Satoshi 400, 18px): *"Was die Benchmark-Daten wirklich zeigen — und welche Bewegung möglich ist."*

2. **Cost-of-Invisibility-Band** (180px)
   - Das `~ 87.000 €`-Stat re-framed: nicht *"Kosten"*, sondern **Preis der Unsichtbarkeit**
   - Layout: links rough.js banknote-stack (3 Scheine, das oberste löst sich auf in gestrichelte Fragmente, die in den Filter hinein verschwinden), rechts die Zahl mit Sub-Labels und Aufschlüsselung:
     - `~ 87.000 € Preis der Unsichtbarkeit / Jahr`
     - Sub-Breakdown als Pseudo-Tagcloud:
       - `~ 20.000 € fragmentierte Sicht-Kosten`
       - `~ 42.000 € unbesetzte Ausbildungsplätze` (teal accent — *„der größte Brocken"*)
       - `~ 18.000 € Fehlbesetzungen & Abbrüche`
       - `~ 7.000 € interne HR-Zeit ohne System`
   - Jede Sub-Zahl ist eine sketched tag mit sketched Pfeil zur banknote-stack — visuell verzahnt mit C2-Column von Page 1

3. **5 Ways to Stay Invisible — die Missverständnisse re-framed** (380px)
   - 5 Tile-Grid (1 Reihe, 5 Spalten, je ~280×340px)
   - Jede Tile: number stamp + doodle + misconception name + **neu: Verbindung zu welcher Konsequenz aus Page 1**
   - Der Move: jeder Misconception wird jetzt als **Filter-Verlust-Modus** erzählt
     1. *"Wir haben ein Bewerberproblem."* — ↔ **C1**: Stick-figure outside filter bubble, alone. *„Im Filter unsichtbar beklagt man Abwesenheit, nicht Mangel."*
     2. *"Wir sind überall präsent."* — ↔ **C1**: scattered dot constellation, no path. *„Präsenz ≠ Durchdringung. 5.000 Inhalte sind auch eine."*
     3. *"Wir machen Social Media — ohne Funnel."* — ↔ **C2**: phone with broken arrow. *„Performance-Marketing beginnt beim Tracking, nicht beim Posten."*
     4. *"Ausbildung ist ein Versorgungsthema."* — ↔ **C2**: dotted lifeline to nowhere. *„Versorgung erwartet keine Awareness. Aufmerksamkeit ist Voraussetzung."*
     5. *"Erfolg ist Glück."* — ↔ **C3**: coin mid-flip, two outcomes. *„Wer kein System hat, hofft auf Auswahl. 2028 wählt der KI-Agent."*
   - Diese 5 Tiles sind das **decisive flourish auf Page 2**

4. **Three-Step System — die Antwort auf den Filter** (240px, mit Beyond925's kanonischer Timeline-Mechanik)
   - 3 Ring-Step-Indicator (radius 3.25rem) mit Chillax Step-Index in weiß:
     - **01 Sichtbarkeit messbar machen** (↔ C1: durchdringen statt präsent sein) — *„Reichweite, die wirklich durch den Filter kommt."*
     - **02 Talent Journey Erlebnis bauen** (↔ C2: als Performance-Marketing denken) — *„Vom ersten Touchpoint bis zur Bewerbung als gemessene Journey."*
     - **03 Beyond Score / Job-DNA** (↔ C3: AI-lesbar werden) — *„Eine Identität, die auch 2028 vom KI-Agenten erkannt wird."*
   - 3 Ringe verbunden durch 2px Gradient-Tracks Navy → Teal
   - Unter jedem Ring: ein Mini-Skizzenvisual (rough.js) + ein 6-Wort-Punchline
   - Dies ist die formal identische Timeline-Mechanik wie auf beyond925.de — bewusste Marken-Kontinuität

5. **CTA-Strip** (130px, navy `#2a508d` fill)
   - Headline (white, Chillax 600, 32px): *"Insight Mapping ist der erste 30-Minuten-Schritt."*
   - Sub-Line (white-α 0.78): *"Du siehst, wo euer Azubi-Recruiting heute im Filter verschwindet — und wo die ersten 3 Maßnahmen ansetzen."*
   - Buttons:
     - **Primär** (cream-on-navy, Beyond925-Pill-Style): *"Jetzt kostenloses Insight Mapping starten →"* (mailto: stub for now)
     - **Sekundär** (white-alpha Border): *"Mehr erfahren"*
   - Pulsing teal dot unten rechts (Beyond925 'live' idiom) — *einzige* Teal-Akzent-Stelle auf Page 2 → respektiert die 2-use-per-page Regel (Page 2 hat: C3-Stat-Stamp + dieser Pulsing-Dot)

6. **Footer-Band** (40px)
   - Mono-Linie: *"Beyond925 — Recruiting fängt vor der Stellenanzeige an. · talentthing.landing · beyond925.de"*
   - Drei Quellen-Pins: *„Gartner 2025 | Bertelsmann | Beyond925"*

### Der "decisive flourish" auf Page 2

Die **5 Missverständnis-Tiles** in Bezug auf die 3 Konsequenzen aus Page 1 sind der entscheidende redaktionelle Move: jeder Misconception ist jetzt explizit als Filter-Verlust-Modus markiert mit einem kleinen `↔ C1` / `↔ C2` / `↔ C3` Tag in Satosi Mono — das verbindet die Argumentationsstruktur beider Seiten physisch, der Leser sieht die Brücke.

---

## Data & claims (Quellen-Disziplin)

**Streng belegt (aus Quelldokument, ohne Änderung verwenden):**
- Zielgruppe: 200–2.000 Mitarbeitende, DACH-Mittelstand
- `~ 87.000 €` als total annual cost figure (Komposit aus Quelle)
- Sub-Kosten: ~ 20.000 € Sicht-Kosten, ~ 42.000 € unbesetzte Plätze, ~ 18.000 € Fehlbesetzungen, ~ 7.000 € interne HR-Zeit
- 5 Missverständnisse (Sect. 4) verbatim
- 5.000+ Inhalte/Tag (Standard-Statistik für Content-Überladung — generischer Branchen-Konsens, keine specific citation)
- Quellen-Pins: Bertelsmann Stiftung, BIBB, DIHK, Azubi-Recruiting-Trends 2026, Beyond925-Auswertungen 2024–2026

**Caller-claim — bestätigen oder umformulieren:**
- *„≥ 50% des organischen Traffics wird bis 2028 durch KI-Agenten mediiert"* — typischer Gartner Forecast. **Mitigation:** als *„Forecast 2025/2028"* markieren im Mono-Footnote, nicht als bare fact. Wenn ungenaue Quelle, dann alternative Formulierung: *„Bis 2028 wird ein erheblicher Anteil des Such-Traffics durch AI-Agenten mediiert."*

**Illustrative Benchmarks (ehrlich markiert):**
- Funnel-Stages (100% / ~ 38% / ~ 14% / ~ 9% / ~ 6%) — *„aus Beyond925-Kundenprojekten 2024–2026, illustrativ"*. Sternchen + Fußnote, kein stat-slop.
- ROI-Zahlen wie 358% — vermeiden oder als *„Richtungs-Indikator"* labeln. Lieber weglassen, wenn nicht belegbar.

---

## Layout, breakpoints, behavior

- **Target viewport:** Desktop-only (1600×1180 px pro Seite). Innere Shell: `#08090d` (`--shell`) → Cream-Pages floaten darauf.
- **Canvas:** `width: 1600px; height: 1180px` pro `.page`, gestapelt mit 80px gap dazwischen.
- **Scale-to-fit:** `transform-origin: top left`, `translate(...) scale(...)` — exakt das fit() Pattern aus dem Deck-Framework, retargeted auf 1600×1180 und mehrere Pages.
- **Navigation-Chrome:**
  - Floating bottom-center pill-counter: `01 / 02` mit prev / next Buttons (gleicher Look wie Deck-Framework)
  - Bottom-right hint: `← / → · scroll · cmd+P`
  - Keyboard: ArrowLeft / ArrowRight / PageDown springt zwischen Pages, native Page-Wheel scrollt
  - localStorage-Key: `report:idx:<path>`
- **Print / PDF:**
  - `@media print` stapelt beide Pages vertikal, 1600×1180 pro print page, breaks zwischen Pages, Chrome aus
  - User kann Save-as-PDF → 2-Page-PDF

---

## Component & sketch inventory (rough.js vocab)

Inline-definiert, jede als pure-JS-Funktion mit SVG-Output:

1. **`drawFilterBubble({figureInside, dotsEntering, dotsBlocked})`** — die decisive-flourish-Geste auf Page 1.
2. **`drawBanknoteDissolving({count, accent})`** — Banknote-Stapel, bei dem der oberste Schein sich in gestrichelte Fragmente auflöst, die nach oben in eine Skizze des Filter-Bubbles driften → Cost-of-Invisibility Visual auf Page 2.
3. **`drawConsequenceColumn({number, headline, data, implication, doodleKind})`** — die 3 Spalten auf Page 1.
4. **`drawNumStamp({value, accent})`** — sketchy Percent-Circle für die Nummer-Layer.
5. **`drawDoodleMini({kind})`** — kind ∈ `lone-figure-outside-bubble`, `scattered-dot-no-path`, `phone-broken-arrow`, `dotted-lifeline`, `coin-flip`. Pro Misconception-Tile einer.
6. **`drawStepRing({index, label, copy, accentKind})`** — Beyond925's kanonischer 3-Step-Ring-Indicator (radius 3.25rem, Chillax index in white, Gradient-Ring mit Teal-Light).
7. **`drawConnectorTrack({from, to})`** — 2px Gradient-Track Navy → Teal zwischen den Step-Rings.
8. **`drawAICurator({passedCompanies, droppedCount})`** — das Skizzenvisual für C3-Column — eine gemittelte AI-Figur in der Mitte, die eine kleine Auswahl weiterreicht.

Sketch-Grid-Hintergrund optional in `assets/sketch-grid.svg` als sparse 8-px-guide ausgelagert, sonst inline.

---

## Typography

| Use | Family | Weight | Tracking | Lead |
|---|---|---|---|---|
| Display (Page-Title, Big-Stat) | Chillax | 600 | -0.025em | 1.05 |
| H2 (Sub-Section) | Chillax | 500 | -0.015em | 1.16 |
| Body (German Prose) | Satoshi | 400 | 0 | 1.65 |
| Emphasise (UI, Button) | Satoshi | 500 | 0.02em | 1.4 |
| Captions / Eyebrow (CAPS) | Satoshi | 700 | 0.08em | 1.2 |
| Numbers / Data / Mono | ui-monospace | 400 | 0.01em | 1.05 |

Chillax und Satoshi via fontshare / bunny-CDN mit dokumentierter Fallback-Chain.

---

## Filesystem & skill plan

1. **Plan-Datei:** `plan.md` (diese Datei) zuerst → User review → approved.
2. **Build file:** Single self-contained `index.html` mit zwei `<section class="page">` Blocks.
   - CSS Block 1: Beyond925 `:root`-Tokens, Typography-Stack, Layout-Primitives, Page-Chrome, Scale-to-Fit
   - CSS Block 2: Per-Page Klassen (`.consequence-column`, `.misconception-tile`, `.step-ring`, `.cta-strip`, etc.)
   - JS Block: rough.js CDN Loader, Skizzen-Funktionen, Scale-to-Fit, Page-Navigation, Keyboard, localStorage, Print
3. **Kein Skill beyond Beyond925 gebunden.** Kein `slides` skill (ist ein Document, kein Deck). `ui-styling` mental model direkt anwenden.
4. **Keine externen Bilder** — alle Visuals sind computed SVG via rough.js. Parametrisch, reproduzierbar, später re-skizzierbar wenn echte Benchmark-Prozente eintreffen.

---

## Anti-ai-slop & brand self-check (vor Handoff)

- ☐ Kein Indigo `#6366f1`. **Ausschließlich Beyond925-Hex-Literale:** `#f6f5ef`, `#ffffff`, `#061026`, `#4a5878`, `#dbdbdb`, `#35d6de`, `#2299c4`, plus Navy `#2a508d`.
- ☐ Keine Emojis als Icons. Die Misconception-Tiles nutzen rough.js Doodles, keine 🚫 / 😬 / ✨.
- ☐ Keine rounded cards mit Left-Border-Accent. Cards nutzen 32-px Beyond925 Radius **oder** plain rectangles — nie beides zugleich.
- ☐ Keine erfundenen Metrics. Jede Zahl entweder aus Quelle oder explizit als „illustrativer Benchmark aus Beyond925-Kundenprojekten 2024–2026" markiert.
- ☐ Kein Inter/Roboto/Arial auf Display — Chillax mit dokumentiertem Fallback-Stack.
- ☐ Real German copy. Kein lorem ipsum, kein "Feature One/Two".
- ☐ Cream-Canvas `#f6f5ef`, niemals pures Weiß als Page-Background. CTA-Strip ist der einzige Navy-Fill.
- ☐ Eyebrow: Beyond925-Pill-Idiom (radius 9999px, 0.18em tracking, Teal-Dot links).
- ☐ Teal `#35d6de` erscheint max. 2× pro Seite.

---

## Open questions (nur wenn nötig — sonst gehe ich mit Defaults los)

1. **„50% AI-Agenten 2028"** — belegbare Quelle (Gartner o. ä.) oder alternative Formulierung? Default: Gartner-Attribution im Mono-Footnote.
2. **87.000 € Cost Figure** — Mittel des im Quelldokument angegebenen Bereichs, oder lieber „bis zu 90.000 €"? Default: Mittel, als „~" markiert.
3. **CTA-Destination** — mailto: stub with `hallo@beyond925.de`, oder echter Booking-Link wenn vorhanden? Default: mailto stub.
4. **3-Ring-Step-Labels** — exakt `01 Sichtbarkeit messbar machen / 02 Talent Journey Erlebnis bauen / 03 Beyond Score / Job-DNA`, oder alternative Step-Benennung? Default: diese drei, weil sie zur beyond925.de Storytelling-Kontinuität passen.
5. **Wording "Filter"** — der Begriff „persönlicher Filter" ist zentral; okay so, oder lieber „Bubble" / „Algorithmus-Filter" / „For-You-Layer"? Default: „Filter" — kurz, deutsch, ohne Anglizismus.

---

## Next step

Plan oben lesen, Änderungen markieren (`edit: …`) oder mit **approved** freigeben. Sobald approved:

1. Beyond925-Token an `:root` binden, rough.js per CDN laden.
2. Chrome-Navigation + Scale-to-Fit verdrahten (gleiches Pattern wie Deck-Framework, retargeted auf 1600×1180 + 2 Pages).
3. Page 1 bauen: filter-bubble Doodle (decisive flourish), 3 Consequence-Columns.
4. Page 2 bauen: dissolving-banknote visual, 5-misconception-Tiles (decisive flourish, jeweils mit `↔ C1/C2/C3` Tag), 3-Step-Ring-System, Navy-CTA-Strip.
5. Anti-ai-slop + Brand-Self-Check + 5-Dim-Critique durchführen.
6. `index.html` abgeben mit kurzem Summary: was drin ist, was illustrativ ist, wo der User später echte Benchmark-Prozente einsetzen kann.

## Provenance

Formalized by Open Design from candidate 97f43f47-b12b-4d09-9beb-07cf4f19e9d2.
