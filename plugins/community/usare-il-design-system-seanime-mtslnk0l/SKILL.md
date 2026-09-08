---
name: "seanime-design-system"
description: "Applicare il design system Seanime (dark-first, Geist, accento #9f92ff) a nuovi artifact HTML"
---

# Usare il design system Seanime

Sistema estratto da seanime.app. Valido per landing, dashboard, deck, email e UI kit del brand. Guida completa: `BRAND.md`; token: `brand.json`.

## Setup obligatorio

```html
<link rel="stylesheet" href="fonts/fonts.css">
```

```css
:root {
  --bg: #121212;        /* canvas pagina */
  --surface: #1c1c1c;   /* card, pannelli, code */
  --surface-hover: #282828;
  --fg: #ffffff;        /* heading e testo primario */
  --body: #e5e5e5;      /* testo corrente */
  --muted: #a3a3a3;     /* didascalie, placeholder */
  --border: #303030;    /* hairline 1px */
  --accent: #9f92ff;    /* accento — mai a wash */
  --ring: #c7c2ff;      /* focus ring */
  --accent-2: #5243cb;  /* secondario / gradienti */
  --radius: 16px; --radius-sm: 8px; --radius-lg: 24px; --radius-media: 12px;
  font-family: "Geist", system-ui, -apple-system, "Segoe UI", Roboto, "Helvetica Neue", Arial, sans-serif;
}
code, .mono { font-family: "Geist Mono", ui-monospace, SFMono-Regular, Menlo, Consolas, monospace; }
```

## Regole dure (violazione = consegna respinta)

1. Solo i colori sopra; derivati via `oklch()`/`color-mix()`. Mai wash viola su intere sezioni.
2. Accento max 2 momenti per schermo: link, focus ring, CTA primario.
3. Radius: 8px piccoli controlli, 16px default, 24px pannelli grandi, 12px media card.
4. Hairline sempre 1px `--border`; superfici su `--surface`, mai grigi inventati.
5. Geist Mono solo per codice, versioni, etichette tecniche.
6. Focus visibile: `outline: 2px solid var(--ring)` o shadow equivalente.
7. Body ≥16px, target touch ≥44px.

## Posture dark-first

- Glowi radiali viola solo agli angoli alti dell'hero (stop `#34268a`, `#0c1d48`).
- Bottoni: ghost sull'hero (white/10 + blur + bordo white/40), primario = accento solido, UNO per vista.
- Media card: `--surface`, bordo 1px, radius 12px, hover scale 1.03.
- Immagini: `imagery/` (screenshot reali del prodotto), `filter: saturate(1.2) contrast(1.05)`, alt descrittivo, `aspect-ratio` dichiarato.

## Voce

- Headline dichiarativa breve + payoff in una frase: "Your library updates while you sleep."
- Seconda persona, concreto (AniList, FFmpeg, Debrid), sicuro mai hype. Niente punti esclamativi.
- Usa: stream, track, manage, seamlessly, automated, self-hosted, library.
- Evita: gergo enterprise/cloud, "revolutionary", claim senza feature.

## Antipattern

- Sfondo nero puro `#000` al posto di `--bg`.
- Accento come sfondo di sezione o gradiente su più layer.
- Icone accanto a ogni heading; emoji funzionali.
- Foto stock di persone, illustrazioni, loghi di terzi come contenuto.

## Provenance

Formalized by OpenDesign from candidate 70a14b6d-309b-41a4-a1e2-f6386e0c27e5.
