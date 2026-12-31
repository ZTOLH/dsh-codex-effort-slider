[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# DSH Reasoning Effort Slider (samostalan u stilu Codexa)

Dodaje klizač za pokušaj zaključivanja u stilu Codexa u izbornik modela DeepSeek Harness. Boje, zvjezdana prašina i prikazana razina prate gumb dok povlačite, a samo prikazana razina primjenjuje se pri otpuštanju. Desnom tipkom miša prilagodite teme, čestice i osjećaj povlačenja. Ovaj repo sadrži samostalni split od dsh-think-speed.

## Označenja

- Položaj, boja, čestice i razina pregleda ažuriraju se zajedno tijekom povlačenja; počinje samo pri otpuštanju, s povratom ako se pokret otkaže
- Kada je odabrano Automatski, povlačenje je samo dekorativno i nikada ne poništava Automatski dostavljen modelom; odabir betonske razine vraća ručnu kontrolu
- 4 osjećaja povlačenja (brzo/čisto/puno/glatko snimanje), 3 gradijenta boja, 4 oblika čestica i 4 efekta koja se mogu složiti
- Dostupna tipkovnica (strelice, Home/End); Postavke desnog klika primjenjuju se trenutno i ostaju u trenutnom klijentu

## Brz početak

DSH Desktop: Postavke → Dodaci → Dodaj dodatak, unesite `dsh-codex-effort-slider`, zatim potpuno zatvorite i ponovno otvorite DSH.
Windows ZIP: izvucite ZIP izdanja u trajnu mapu, pokrenite `install.cmd`, zatim ponovno otvorite DSH.
CLI: `dsh plugin --profile tui add dsh-codex-effort-slider`; testovi: `npm test` (čvor 22+).
Desnom tipkom miša kliknite klizač za postavke; dugi pritisak na dodir ili Shift+F10 s fokusom tipkovnice također radi.

## Zahtjevi

DeepSeek Harness (Desktop ili neki drugi profil) s modelom koji podržava napore rasuđivanja; Node.js 22+ za razvoj.

## Unimka

- Potpuno zatvorite i ponovno otvorite DSH nakon instalacije; klizač se pojavljuje ispod modela koji podržavaju pokušaj razmišljanja.
- Ovo spremište je fork/samostalni split Microqian2th/dsh-codex-effort-slider (MIT).

## Licencje i krediti

[MIT](../../../LICENSE); uzvodno Microqian2th/dsh-codex-effort-slider također je MIT, pogledajte CONTRIBUTORS.md.

---

Za više detalja, snimaka zaslona i potpune dokumentacije pogledajte [Potpuni pojednostavljeni kineski README](../../../README.md)

