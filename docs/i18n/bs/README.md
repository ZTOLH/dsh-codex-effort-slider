[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# Slajder za napornost razmišljanja DSH (stil Codex)

Dodaje slajder za napornost razmišljanja u stilu Codex u meni modela DeepSeek Harness. Boje, zvijezde i prikazana razina se mijenjaju sako kada ga pomerate, a samo prikazana razina se primjenjuje pri izlasku. Desno-kliknite za prilagođavanje tema, čestica i osjećaja pomaka. Ovaj repo sadrži samostalni dio iz dsh-think-speed.

## Karakteristike

- Pozicija, boja, čestice i prikazana razina se ažuriraju zajedno dok se pomaže; ažuriranje se vrši samo pri izlasku, s povratkom ako je gestura otkazana.
- Kada je odabran automatski, pomak je samo dekorativan i nikad ne preuzima automatsku vrijednost koju daje model; odabir konkretnog nivoa vraća ručnu kontrolu.
- 4 osjećaja pomaka (brz/čist/potpun/smooth snap), 3 bojne gradacije, 4 oblika čestica i 4 skladištena efekta
- Pristupno preko klavature (strelice, Home/End); postavke prilikom desnog klikanja se odmah primjenjuju i održavaju u trenutnom klijentu.

## Brz početak

DSH Desktop: Postavke → Plugini → Dodaj plugin, unesite `dsh-codex-effort-slider`, zatvori potpuno i ponovo otvori DSH.
Windows ZIP: izvučite izdavanje ZIP u trajni folder, pokrenite `install.cmd`, zatim ponovo otvori DSH.
CLI: `dsh plugin --profile tui add dsh-codex-effort-slider`; testiranja: `npm test` (Node.js 22+).
Desetite kliknite na glađa za postavke; dugmire pritisnute na dodir ili Shift+F10 s fokusom na tastaturi takođe funkcioniše.

## Zahtjevi

DeepSeek Harness (na računaru ili drugom profilu) sa modelom koji podržava razmišljanje; Node.js 22+ za razvoj.

## Uznake

- Potpuno izuzmite i ponovo otvorite DSH nakon instalacije; glađa se pojavljuje ispod modela koji podržava razmišljanje.
- Ova repozitorijum je fork / odvojena verzija Microqian2th/dsh-codex-effort-slider (MIT).

## Licencje i krediti

[MIT](../../../LICENSE); originalni Microqian2th/dsh-codex-effort-slider takođe ima MIT licencu, pogledajte CONTRIBUTORS.md.

---

Za više detalja, snimaka ekrana i kompletnu dokumentaciju pogledajte [Cjelokupna pojednostavljena kineska README](../../../README.md)

