[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# DSH Reasoning Effort Slider (Codex-style standalone)

Dodaje klizalo za pokušaj razmišljanja u stilu Codex-a u meniju modela DeepSeek Harness. Boje, zvijezdana prašina i pregledani nivo prate gumb dok vučete, a samo prikazani nivo primjenjuje se pri puštanju. Desnim klikom prilagodite teme, čestice i osjećaj vučenja. Ovaj repo drži samostalni podjela od dsh-think-speed.

## Označenja

- Pozicija, boja, čestice i razina pregleda zajedno se ažuriraju tijekom vučenja; obvezuju samo pri puštanju, s povratkom ako je gesta otkazana
- Kada je odabrano Auto, vučenje je samo dekorativno i nikada ne preovlađuje model koji je obezbeđen Auto; izbor konkretne razine vraća ručnu kontrolu
- 4 osjećaja otpora (brzo/čisto/potpuno/glatko pucanje), 3 boja gradijenta, 4 oblika čestica i 4 efekte koji se mogu složiti
- Klavira dostupna (strelice, Home/End); postavke desnim klikom se odmah primjenjuju i ostaju u trenutnom klijentu

## Brz početak

DSH Desktop: Settings → Plugins → Add Plugin, unesite `dsh-codex-effort-slider`, zatim potpuno izađite i ponovno otvorite DSH.
Windows ZIP: izvadite ZIP za puštanje u stalnu fasciklu, pokrenite `install.cmd`, a zatim ponovno otvorite DSH.
CLI: `dsh plugin --profile tui add dsh-codex-effort-slider`; ispitivanja: `npm test` (čvor 22+).
Kliknite desnim klikom glisera za postavke; dug pritisak na dodir ili Shift+F10 s fokusom tipkovnice također radi.

## Zahtjevi

DeepSeek Harness (desktop ili drugi profil) s modelom koji podržava napore razmatranja; Node.js 22+ za razvoj.

## Unimka

- Potpuno isključite i ponovno otvorite DSH nakon instalacije; klizač se pojavljuje ispod modela koji podržavaju napore razmatranja.
- Ovaj repozitorij je fork/standalone podjela Microqian2th/dsh-codex-effort-slider (MIT).

## Licencje i krediti

[MIT](../../../LICENSE); upstream Microqian2th/dsh-codex-effort-slider je također MIT, vidi CONTRIBUTORS.md.

---

Za više detalja, snimaka zaslona i potpune dokumentacije pogledajte [Potpuni pojednostavljeni kineski README](../../../README.md)

