# Projektna naloga 2 – HTML5 (PUMA logotip)

Projektna naloga prikazuje primerjavo in izris logotipa podjetja **PUMA** na spletni strani na tri različne načine: kot rastrsko sliko (PNG), vektorsko sliko (SVG) ter programsko izrisano grafiko na platnu (HTML5 Canvas).

## Opis naloge

Na spletni strani so predstavljeni trije prikazi istega znaka:
1. **Originalna PNG slika:** Rastrska slika, ki služi kot referenčni "načrt" oziroma predloga za izdelavo preostalih dveh različic.
2. **SVG slika:** Vektorska slika, ustvarjena z označevanjem robov originalne PNG slike in izvozom poti.
3. **HTML5 Canvas (`bezierCurveTo`):** Programski izris znaka s pomočjo kubičnih Bézierjevih krivulj v JavaScriptu.

## Postopek izdelave

1. **Priprava predloge in pridobivanje poti v programu GIMP:**
   - V program GIMP je bila naložena osnovna `.png` slika logotipa Nike.
   - Z orodjem **Poti (Paths Tool)** so bile po obrisu PNG slike ročno postavljene točke (sidrišča) in prilagojene kontrolne ročice Bézierjevih krivulj.
   - Ustvarjena pot je bila izvožena kot samostojna vektorska slika v formatu `.svg`.

2. **Pretvorba koordinat in izris z `bezierCurveTo`:**
   - Iz izvožene `.svg` datoteke so bile prebrane koordinate začetne točke (`M`) in vseh krivulj (`C`).
   - Začetna točka je bila prenesena v ukaz `ctx.moveTo()`, vsi odseki krivulj pa v funkcijo `ctx.bezierCurveTo(cp1x, cp1y, cp2x, cp2y, x, y)`.
   - Končna in začetna točka sta bili povezani, notranjost znaka pa zapolnjena z barvo (`ctx.fill()`).

3. **Vključitev v spletno stran:**
   - Vsi trije prikazi (originalni PNG, izvoženi SVG in Canvas izris) so bili združeni v enoten HTML5 dokument za neposredno primerjavo.

## Uporabljene tehnologije

* **HTML5** (`<img>`, `<svg>`, `<canvas>`)
* **JavaScript** (2D Context API – `moveTo`, `bezierCurveTo`, `fill`, `stroke`)
* **GIMP** (orodje *Poti / Paths* za ročno trasiranje PNG slike in izvoz v SVG)
