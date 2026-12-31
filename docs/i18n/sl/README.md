[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# DSH Reasoning Effort Slider (samostojen v stilu Codex)

Dodaja drsnik za razmišljanje v stilu Codex v meniju DeepSeek Harness modela. Barve, zvezdni prah in predogledana raven sledijo gumbom, ko vlečete, in samo prikazana raven se uporablja pri sprostitvi. Desno kliknite, da prilagodite teme, delce in občutek vlečenja. Ta repo ima samostojno razdelitev od dsh-think-speed.

## Značilnosti

- Položaj, barva, delci in raven predogleda se posodabljajo skupaj med vlečenjem; obvezan le ob sprostitvi, z vrtenjem, če je gesta preklicana
- Ko je izbrano samodejno, je vlečenje le dekorativno in nikoli ne prekriva modela, ki ga zagotavlja samodejno; z izbiro konkretne ravni se ponovno uporabi ročno upravljanje
- 4 občutki za vlečenje (hitro/čisto/polno/hladno slikanje), 3-barvni gradienti, 4 oblike delcev in 4 efekti, ki se lahko zapišejo
- Priključljiva tipkovnica (strelice, Domov/Konec); nastavitve z desnim klikom se takoj uporabijo in ostanejo v trenutnem odjemalcu

## Hitro začetek

Namizje DSH: Nastavitve → Vtičniki → Dodajte vtičnik, vnesite `dsh-codex-effort-slider`, nato pa popolnoma zapustite in ponovno odprite DSH.
Windows ZIP: izvlečite ZIP za sprostitev v stalno mapo, zagnite `install.cmd` in ponovno odprite DSH.
CLI: `dsh plugin --profile tui add dsh-codex-effort-slider`; preskusi: `npm test` (vzglavnik 22+).
Desno kliknite drsnik za nastavitve; dolgo pritisnite na dotik ali Shift+F10 z osredotočenjem tipkovnice.

## Zahteve

DeepSeek Harness (desktop ali drug profil) z modelom, ki podpira prizadevanja za razlago; Node.js 22+ za razvoj.

## Opombe

- Po namestitvi v celoti zapustite in ponovno odprite DSH; drsnik se prikaže pod modeli, ki podpirajo prizadevanje za razmišljanje.
- Ta repozitorij je razdelitev Microqian2th/dsh-codex-effort-slider (MIT).

## Licenca in krediti

[MIT](../../../LICENSE); upstream Microqian2th/dsh-codex-effort-slider je tudi MIT, glej CONTRIBUTORS.md.

---

Za več podrobnosti, zaslone in celotno dokumentacijo glejte [Celotna preprosta kitajska README](../../../README.md)

