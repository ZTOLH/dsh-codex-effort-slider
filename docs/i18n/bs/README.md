[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# Slizanje razmatranog napora DSH (samostalno u stilu kodeksa)

Dodaje slider za razmatranje u stilu Kodeksa u meniju modela DeepSeek Harness. Boje, zvijezdana prašina i predviđeni nivo slijede dugme dok prevučeš, a samo prikazan nivo se primjenjuje prilikom izlaska. Desno kliknite da prilagodite teme, čestice i osećaj prevuca. Ova repo drži samostalan raspad od dsh-misli brzine.

## Karakteristike

- Postupak, boja, čestice i nivo pregleda ažuriraju se zajedno tokom prevušenja; obavezan je samo prilikom puštanja, sa povratkom ako se gest otkaže
- Kada se Auto izabere, povlačenje je samo dekorativno i nikada ne preuzima auto koji je obezbeđen modelom; odabir betonske razine vraća ručnu kontrolu
- 4 osjetila otpornosti (brz/čisti/pun/slatak snop), 3 boje gradijenata, 4 oblika čestica i 4 efekta koji se mogu sakupiti
- Dostupan na tastatu (stroke, početak/kraj); postavke desnog klikova se odmah primjenjuju i zadržavaju se u trenutnom klijentu

## Brz početak

DSH Desktop: Nastavke → Plugins → Dodajte plugin, unesite `dsh-codex-effort-slider`, zatim potpuno prekinite i ponovo otvorite DSH.
Windows ZIP: izvlači izlaz ZIP u stalnu mapi, pokrenite `install.cmd`, a zatim ponovo otvorite DSH.
CLI: `dsh plugin --profile tui add dsh-codex-effort-slider`; testovi: `npm test` (Node 22+).
Desno kliknite na gledalac za postavke; dug pritisak na dodir ili Shift+F10 sa fokusom klavijature takođe funkcioniše.

## Zahtjevi

DeepSeek Harness (Desktop ili drugi profil) sa modelom koji podržava razloge; Node.js 22+ za razvoj.

## Uznake

- Potpuno isključite i ponovo otvorite DSH nakon instalacije; slider se pojavljuje ispod modela koji podržavaju raspravljanje.
- Ovaj repozitorij je forkov / samostalni deljenje Microqian2th/dsh-codex-effort-slider (MIT).

## Licencje i krediti

[MIT](../../../LICENSE); upstream Microqian2th/dsh-codex-effort-slider je također MIT, gledajte CONTRIBUTORS.md.

---

Za više detalja, snimaka ekrana i kompletnu dokumentaciju pogledajte [Cjelokupna pojednostavljena kineska README](../../../README.md)

