[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# DSH Reasoning Effort Slider (Codex-style standalone)

Dodaje klizalo u stilu Codex-a za pokušaj razmatranja u meniju modela DeepSeek Harness. Boje, zvjezdana prašina i pregledani nivo prate dugme dok vučete, a samo prikazani nivo se primenjuje pri puštanju. Desnim klikom prilagodi teme, čestice i osjećaj vučenja. Ovaj repo drži samostalni podjel od dsh-think-speed.

## Karakteristike

- Pozicija, boja, čestice i nivo pregleda se zajedno ažuriraju dok se vuče; obavezuje se samo pri puštanju, s povratkom ako je gest otkazan
- Kada je izabran Auto, vučenje je samo dekorativno i nikada ne nadjačava model koji je obezbeđen Auto; odabir konkretnog nivoa vraća ručnu kontrolu
- 4 osjećaja otpora (brzo/čisto/potpuno/glatko pucanje), 3 boja gradijenta, 4 oblika čestica i 4 efekte koji se mogu složiti
- Klavira dostupna (strelice, Home/End); postavke desnim klikom se odmah primenjuju i ostaju u trenutnom klijentu

## Brz početak

DSH Desktop: Settings → Plugins → Add Plugin, unesite `dsh-codex-effort-slider`, zatim potpuno izađete i ponovo otvorite DSH.
Windows ZIP: izvadite ZIP za puštanje u stalnu fasciklu, pokrenite `install.cmd`, a zatim ponovo otvorite DSH.
CLI: `dsh plugin --profile tui add dsh-codex-effort-slider`; ispitivanja: `npm test` (čvor 22+).
Desnim klikom glisera za postavke; dug pritisak na dodir ili Shift+F10 sa fokusom tastature takođe radi.

## Zahtjevi

DeepSeek Harness (desktop ili drugi profil) sa modelom koji podržava napore razmatranja; Node.js 22+ za razvoj.

## Uznake

- U potpunosti isključite i ponovo otvorite DSH nakon instalacije; klizalo se pojavljuje ispod modela koji podržavaju napore razmatranja.
- Ovaj repozitorij je fork/standalone podela Microqian2th/dsh-codex-effort-slider (MIT).

## Licencje i krediti

[MIT](../../../LICENSE); upstream Microqian2th/dsh-codex-effort-slider je takođe MIT, pogledajte CONTRIBUTORS.md.

---

Za više detalja, snimaka ekrana i kompletnu dokumentaciju pogledajte [Cjelokupna pojednostavljena kineska README](../../../README.md)

