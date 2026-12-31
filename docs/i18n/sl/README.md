[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# DSH Reasoning Effort Slider (samostojen v slogu Codexa)

V meni modela DeepSeek Harness doda drsnik za razmišljanje v slogu Codexa. Barve, zvezdni prah in predogledna raven sledijo gumbu, ko povlečete, in ob sprostitvi se uporabi samo prikazana raven. Z desnim klikom prilagodite teme, delce in občutek vlečenja. Ta repo vsebuje samostojno ločitev od dsh-think-speed.

## Značilnosti

- Položaj, barva, delci in raven predogleda se posodabljajo skupaj med vlečenjem; potrjen samo ob sprostitvi, s povrnitvijo, če je poteza preklicana
- Ko je izbrano Samodejno, je vlečenje samo okrasno in nikoli ne preglasi Samodejno, ki je na voljo v modelu; izbira betonskega nivoja obnovi ročni nadzor
- 4 občutki vlečenja (hiter/čist/poln/gladek posnetek), 3-barvni prelivi, 4 oblike delcev in 4 učinki, ki jih je mogoče zlagati
- Dostopna tipkovnica (puščice, Home/End); nastavitve z desnim klikom veljajo takoj in ostanejo v trenutnem odjemalcu

## Hitro začetek

Namizje DSH: Nastavitve → Vtičniki → Dodaj vtičnik, vnesite `dsh-codex-effort-slider`, nato popolnoma zaprite in znova odprite DSH.
Windows ZIP: ekstrahirajte izdajo ZIP v trajno mapo, zaženite `install.cmd` in nato znova odprite DSH.
CLI: `dsh plugin --profile tui add dsh-codex-effort-slider`; testi: `npm test` (vozlišče 22+).
Z desno miškino tipko kliknite drsnik za nastavitve; deluje tudi dolg pritisk na dotik ali Shift+F10 s fokusom tipkovnice.

## Zahteve

DeepSeek Harness (namizni ali drug profil) z modelom, ki podpira poskuse razmišljanja; Node.js 22+ za razvoj.

## Opombe

- Po namestitvi popolnoma zaprite in znova odprite DSH; drsnik se prikaže pod modeli, ki podpirajo razmišljanje.
- To skladišče je fork/samostojna razdelitev Microqian2th/dsh-codex-effort-slider (MIT).

## Licenca in krediti

[MIT](../../../LICENSE); upstream Microqian2th/dsh-codex-effort-slider je tudi MIT, glejte CONTRIBUTORS.md.

---

Za več podrobnosti, zaslone in celotno dokumentacijo glejte [Celotna preprosta kitajska README](../../../README.md)

