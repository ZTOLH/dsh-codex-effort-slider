[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# Slajder za djelovanje razmišljanja DSH (stil Codex)

Dodaje slajder za djelovanje razmišljanja u stilu Codex u meniju modela DeepSeek Harness. Boje, zvijezde i prikazani nivo slijede kazaljku dok je pritisnuti, a samo prikazani nivo se primjenjuje pri izlasku. Desno-klik za prilagođavanje tema, čestica i osjećaja pomicanja. Ovaj repozitorij sadrži samostalni dio iz dsh-think-speed.

## Označenja

- Posisija, boja, čestice i prikazani nivo se ažuriraju zajedno dok je pritisnut; ažuriranje se vrši samo pri izlasku, s povratkom ako se gesto prekinuo
- Ako je odabran Automatski, pomicanje je samo vizuelno i nikad ne mijenja automatski nivo koji je dostupan modelom; odabir konkretnog nivoa vraća ručni kontrolu
- 4 osjećaja pomicanja (brzo/cijeli/potpun/široki snop), 3 bojne gradijente, 4 oblika čestica i 4 skladištena efekta
- Dostupno preko ključnice (strelice, Home/End); postavke s desno-klikom se odmah primjenjuju i održavaju u trenutnom korisniku

## Brz početak

DSH Desktop: Postavke → Plugini → Dodaj plugin, unesite `dsh-codex-effort-slider`, zatvori potpuno i ponovo otvori DSH.
Windows ZIP: izvučite izdanje ZIP u trajnu mapu, pokrenite `install.cmd`, zatim ponovno otvori DSH.
CLI: `dsh plugin --profile tui add dsh-codex-effort-slider`; testiranja: `npm test` (Node.js 22+).
Desetite kliknite na slajder za postavke; dugmalo pritisnite na dodir ili Shift+F10 s fokusom na tastaturi također funkcioniše.

## Zahtjevi

DeepSeek Harness (stolac ili druga profil) sa modelom koji podržava razmišljanje; Node.js 22+ za razvoj.

## Unimka

- Potpuno izuzmite i ponovno otvorite DSH nakon instalacije; slajder se pojavljuje ispod modela koji podržava razmišljanje.
- Ovaj repozitorij je fork / odvojena verzija Microqian2th/dsh-codex-effort-slider (MIT).

## Licencje i krediti

[MIT](../../../LICENSE); izvorni Microqian2th/dsh-codex-effort-slider također ima MIT, pogledajte CONTRIBUTORS.md.

---

Za više detalja, snimaka zaslona i potpune dokumentacije pogledajte [Potpuni pojednostavljeni kineski README](../../../README.md)

