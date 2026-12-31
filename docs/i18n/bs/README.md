[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# DSH Reasoning Effort Slider (samostalno u stilu Codexa)

Dodaje klizač napora za razmišljanje u stilu Codexa u meni modela DeepSeek Harness. Boje, zvjezdana prašina i prikazani nivo prate dugme dok prevlačite, a samo prikazani nivo se primenjuje pri otpuštanju. Kliknite desnim tasterom miša da prilagodite teme, čestice i osećaj povlačenja. Ovaj repo drži samostalni odvojak od dsh-think-speed.

## Karakteristike

- Položaj, boja, čestice i nivo pregleda se ažuriraju zajedno tokom prevlačenja; predaje se samo pri puštanju, s vraćanjem unatrag ako je pokret otkazan
- Kada je odabrano Auto, prevlačenje je samo dekorativno i nikada ne poništava automatski model; odabir nivoa betona vraća ručnu kontrolu
- 4 osjećaja povlačenja (brzo/čisto/potpuno/glatko snimanje), gradijenti u 3 boje, 4 oblika čestica i 4 efekta koji se mogu slagati
- Pristup tastaturi (strelice, Početna/Kraj); Postavke desnog klika primjenjuju se trenutno i ostaju u trenutnom klijentu

## Brz početak

DSH Desktop: Postavke → Dodaci → Dodaj dodatak, unesite `dsh-codex-effort-slider`, zatim potpuno zatvorite i ponovo otvorite DSH.
Windows ZIP: izvucite ZIP izdanja u trajnu fasciklu, pokrenite `install.cmd`, a zatim ponovo otvorite DSH.
CLI: `dsh plugin --profile tui add dsh-codex-effort-slider`; testovi: `npm test` (čvor 22+).
Kliknite desnim tasterom miša na klizač za podešavanja; dugi pritisak na dodir ili Shift+F10 sa fokusom tastature takođe radi.

## Zahtjevi

DeepSeek Harness (Desktop ili neki drugi profil) sa modelom koji podržava napore u zaključivanju; Node.js 22+ za razvoj.

## Uznake

- Potpuno zatvorite i ponovo otvorite DSH nakon instalacije; klizač se pojavljuje ispod modela koji podržavaju napore razmišljanja.
- Ovo spremište je fork/samostalna podjela Microqian2th/dsh-codex-effort-slider (MIT).

## Licencje i krediti

[MIT](../../../LICENSE); upstream Microqian2th/dsh-codex-effort-slider je takođe MIT, pogledajte CONTRIBUTORS.md.

---

Za više detalja, snimaka ekrana i kompletnu dokumentaciju pogledajte [Cjelokupna pojednostavljena kineska README](../../../README.md)

