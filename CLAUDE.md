# A vista — kontekst projektu dla Claude Code

## Co to jest
Aplikacja do treningu mówienia (klon idei unprompted.cool, po polsku).
Nazwa: „A vista" — muz. granie bez przygotowania / bank. wkład płatny na żądanie.
Losuje NIEBANALNE zjawisko — z ekonomii, finansów, księgowości, restrukturyzacji
oraz nauki/polityki/psychologii — i odlicza czas przygotowania oraz wypowiedzi.

## Architektura
- **Jeden plik: `index.html`** (HTML + CSS + vanilla JS, zero zależności, zero builda).
  Trzymaj się tego, dopóki właściciel nie poprosi o port na Next.js.
- Deploy: statyczny hosting na Vercel (`npx vercel --prod`). Bez vercel.json.

## Model danych (w <script> w index.html)
- `CATS` — słownik kategorii: teorie, makro, fin, ksieg, res, swiat.
- `TOPICS` — tablica obiektów `{c, t, h, p?, en?}`:
  - `c` klucz kategorii, `t` nazwa pojęcia (PL), `h` podpowiedź (1 zdanie),
  - `p` zadanie do wypowiedzi (opcjonalne; fallback = losowe z `GENERIC_TASKS`),
  - `en` hasło do wyszukiwarek EN (Wikipedia EN, Scholar, YouTube) — ważne dla trybu deep work.
- `MODES` — flash / prez / deep, każdy z `prepOpts`, `talkOpts` i bieżącymi `prep`, `talk` (sekundy).

## Zasady dla nowych pojęć
- ZERO podstaw (nie: „inflacja", „popyt i podaż"). Mają być szczegółowe zjawiska,
  paradoksy, teorie, eksperymenty — poziom: mieszanka klasyków (Coase, Minsky,
  krytyka Lucasa) i wyraźnie niszowych (paradoks Braessa, prawo Benforda).
- Proporcje całości: ~70% ekonomia/finanse/księgowość/restrukturyzacja, ~30% świat.
- Podpowiedź `h`: jedno gęste zdanie, po polsku, bez encyklopedycznej wody.
- Zadanie `p`: konkretne polecenie mówcze („wyjaśnij licealiście…", „zbuduj argument…").
- Zawsze dodawaj `en`, jeśli angielska nazwa różni się od polskiej.

## Konwencje UI
- Cały interfejs po polsku. Ton: zwięzły, bez marketingowej waty.
- Design tokens w `:root` (ciemna zieleń butelkowa + złoty akcent, motyw banknotowy;
  Spectral = display, IBM Plex Sans = body, IBM Plex Mono = timer/etykiety).
- Szanuj `prefers-reduced-motion`; focus-visible ma być widoczny.
- Skróty: Spacja (start/pauza), N (nowy temat) — nie psuj ich przy zmianach.

## Pomysły na później (nie rób bez pytania)
- Port na Next.js + TypeScript (stack właściciela: Next.js, React, TS, Supabase, Vercel).
- Historia sesji / statystyki (localStorage), nagrywanie wypowiedzi (MediaRecorder),
  tryb egzaminacyjny (seria 5 pojęć), import własnych list pojęć.
