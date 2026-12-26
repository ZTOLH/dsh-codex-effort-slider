[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# DSH Reasoning Effort Slider (selfstandige in Kodeksstyl)

Voeg 'n Codex-styl redenering moeite glisbord na die DeepSeek Harness model spyskaart. Kleure, sterre stof en die voorskou vlak volg die knoppie as jy sleep, en net die aangedui vlak word toegepas op vrystelling. Regs kliek om temas te pas, deeltjies en sleep gevoel. Hierdie repo hou die standalone skeiding van dsh-dink-spoed.

## Kenmerke

- Posisie, kleur, deeltjies en voorskouvlak saam bygewerk tydens sleep; slegs op vrystelling gemaak, met terugkeer indien die gebaar gekanselleer word
- Wanneer Auto gekies word, sleep dit slegs dekoratief en nooit die model-gegewe Auto oorskry nie; die keuse van 'n betonvlak herstel die handleiding
- 4 sleep sensasies (vinnige/skoon/vol/slank snap), 3-kleur gradiente, 4 deeltjievorms en 4 stapelbare effekte
- Sleutelbord toeganklik (pieke, Home / End); regsklik instellings onmiddellik en bly in die huidige kliënt

## Vinnige begin

DSH Desktop: Instellings → Plugins → Voeg Plugin, voer `dsh-codex-effort-slider` in, dan heeltemal stop en weer oop te maak DSH.
Windows ZIP: haal die vrystelling ZIP na 'n permanente gids, hardloop `install.cmd`, dan weer oop DSH.
CLI: `dsh plugin --profile tui add dsh-codex-effort-slider`; toetse: `npm test` (Node 22+).
Regs kliek op die skuif vir instellings; druk lank op touch of Shift + F10 met sleutelbord fokus ook werk.

## Vereistes

DeepSeek Harness (Desktop of ander profiel) met 'n model wat redenasie pogings ondersteun; Node.js 22+ vir ontwikkeling.

## Notas

- Volledige stop en heropen DSH na installasie; die skuif verskyn onder modelle wat redensering inspanning ondersteun.
- Hierdie bewaarplek is 'n vork / standalone split van Microqian2th/dsh-codex-effort-slider (MIT).

## Lisensie en krediete

[MIT](../../../LICENSE); voorstroom Microqian2th/dsh-codex-effort-slider is ook MIT, sien CONTRIBUTORS.md.

---

Vir meer besonderhede, skermkiekies en volledige dokumentasie, sien die [Volledige vereenvoudigde Chinese LEES](../../../README.md)

