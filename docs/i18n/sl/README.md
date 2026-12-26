[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# Slikač razumnih naporov DSH (samostalno v načinu kodexa)

Dodaja posnetnik razloge v obliki Kodeksa v meniju modela DeepSeek Harness. Barve, zvezdični prah in predhodno prikazana raven sledejo gumb, ko vlečete, in se na sproščanje uporablja samo prikazana raven. Desni klik za prilagoditev tematik, delcev in občutka pritegniti. Ta repo drži samostojno razdelitev od dsh-mislitvene hitrosti.

## Značilnosti

- Posest, barva, delci in pregledovna raven se med potezanjem posodabljajo skupaj; obveščeni le ob odpuščenju z vračanjem nazaj, če je žesto preklicano
- Ko je izbrano Auto, vlečenje je samo dekorativno in nikoli ne prekorači modelu za dodeljeno Auto; izbira betonske ravni obnovuje ročno upravljanje
- 4 občutki odtisa (hitro/čisto/polno/sladko izlomek), 3-barvni gradienti, 4 oblika delcev in 4 efektov, ki se lahko zapirajo
- Dostupna tipkovnica (strele, Home/End); nastavitve desnega klikovanja se uporabljajo takoj in ostanejo v trenutnem stranku

## Hitro začetek

DSH Desktop: Nastavitve → Vtičniki → Dodaj vtičnik, vnes `dsh-codex-effort-slider`, nato popolnoma zapusti in ponovno odprite DSH.
Windows ZIP: izvleči izhodni ZIP v stalno mapko, zagnali `install.cmd` in nato ponovno odprli DSH.
CLI: `dsh plugin --profile tui add dsh-codex-effort-slider`; preskusi: `npm test` (node 22+).
Desno kliknite na slezalnik za nastavitve; dolgo pritisnite na dodatek ali Shift+F10 z fokusom tipkebord deluje tudi.

## Zahteve

DeepSeek Harness (desktop ali drugi profil) z modelom, ki podpira razloge; Node.js 22+ za razvoj.

## Opombe

- Popolnoma prenehajte in ponovno odprite DSH po namestitvi; sledilo se pojavi pod modeli, ki podpirajo razloge.
- Ta repozitorij je forkovka / samostojna razdelitev Microqian2th/dsh-codex-effort-slider (MIT).

## Licenca in krediti

[MIT](../../../LICENSE); na vzhodni poti Microqian2th/dsh-codex-effort-slider je tudi MIT, glej CONTRIBUTORS.md.

---

Za več podrobnosti, zaslone in celotno dokumentacijo glejte [Celotna preprosta kitajska README](../../../README.md)

