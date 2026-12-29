[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# DSH Vzorek sprostitev (v stilu Codex)

Dodaja vzorek sprostitev v stilu Codex v meniju modela DeepSeek Harness. Barve, zvezdice in predvideno nivoj izpostavijo se skupaj, ko se premikate, in le pri izvajanju se uporabi pokazano nivoj. Z desno klikom lahko prilagodite teme, čestice in občutek premikanja. Tega repozitorija vsebuje samostojni del iz dsh-think-speed.

## Značilnosti

- Posisacija, barva, čestice in predvideno nivoj se posodobijo skupaj med premikanjem; posodobitev se izvede le pri izvajanju, z vrnitvijo, če je gesto prekinjeno
- Ko je izbrano "Avto", premikanje ni funkcionalno in nikoli ne nadomesti Avta, ki ga ponuja model; izbor konkretnega nivoja obnovi ročno upravljanje
- 4 občutek premikanja (hitro/cisti/polno/široko), 3 barvne gradnje, 4 oblike čestic in 4 skladiščne vplive
- Dostopno z ključi (strele, Dom/End); nastavitve s desno klikom se odražajo neposredno in ohranjajo v trenutnem klientu

## Hitro začetek

DSH Desktop: Nastavitve → Plugini → Dodaj plugin, vnesite `dsh-codex-effort-slider`, nato popolnoma izključite in ponovno odprite DSH.
Windows ZIP: izvlečite ZIP datoteko izvornega izvora v stalni mapo, izvedite `install.cmd`, nato ponovno odprite DSH.
CLI: `dsh plugin --profile tui add dsh-codex-effort-slider`; testi: `npm test` (Node.js 22+).
Zadnji klik na glavni glasovnik za nastavitve; dolgo pritiskanje s dotikom ali Shift+F10 s ključem tudi deluje.

## Zahteve

DeepSeek Harness (na računalniku ali drugem profilu) z modelom, ki podpira razmišljanje; Node.js 22+ za razvoj.

## Opombe

- Popolnoma izključite in ponovno odprite DSH po namestitvi; glasovnik se pojavi med modeli, ki podpirajo razmišljanje.
- To repozitorij je razdelitev / samostojna različica Microqian2th/dsh-codex-effort-slider (MIT).

## Licenca in krediti

[MIT](../../../LICENSE); izvorni Microqian2th/dsh-codex-effort-slider je tudi MIT, glej CONTRIBUTORS.md.

---

Za več podrobnosti, zaslone in celotno dokumentacijo glejte [Celotna preprosta kitajska README](../../../README.md)

