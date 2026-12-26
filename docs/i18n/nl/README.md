[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# DSH Redeneerinspanningsschuif (Codex-stijl, losse versie)

Voegt een Codex-stijl schuifregelaar voor redeneerinspanning toe aan het modelmenu van DeepSeek Harness. Kleuren, sterrenstof en het voorbeeldniveau bewegen mee met de knop tijdens het slepen, en bij loslaten wordt alleen het getoonde niveau toegepast. Rechtsklik voor thema's, deeltjes en sleepgevoel. Deze repo bevat de losse afsplitsing van dsh-think-speed.

## Belangrijkste functies

- Positie, kleuren, deeltjes en voorbeeldniveau werken tijdens het slepen synchroon; pas bij loslaten vastgelegd, met terugdraaien bij geannuleerde geste
- Bij Auto is slepen alleen decoratief en overschrijft het nooit de door het model geleverde Auto; een concreet niveau herstelt handmatige bediening
- 4 sleepgevoelens (snel/schoon/vol/zacht snap), 3-kleurenverlopen, 4 deeltjesvormen en 4 stapelbare effecten
- Toetsenbordtoegankelijk (pijltjestoetsen, Home/End); rechtsklik-instellingen werken direct en blijven bewaard in de huidige client

## Snel aan de slag

DSH Desktop: Instellingen → Plugins → Plugin toevoegen, voer `dsh-codex-effort-slider` in, sluit DSH volledig en open opnieuw.
Windows ZIP: pak de release-ZIP uit in een vaste map, voer `install.cmd` uit en open DSH opnieuw.
CLI: `dsh plugin --profile tui add dsh-codex-effort-slider`; tests: `npm test` (Node 22+).
Rechtsklik op de schuif voor instellingen; op touchscreen lang indrukken of Shift+F10 met toetsenbordfocus werkt ook.

## Systeemvereisten

DeepSeek Harness (Desktop of ander profiel) met een model dat redeneerinspanning ondersteunt; Node.js 22+ voor ontwikkeling.

## Opmerkingen

- Sluit DSH na installatie volledig af en open het opnieuw; de schuif verschijnt bij modellen die redeneerinspanning ondersteunen.
- Deze repository is een fork / losse afsplitsing van Microqian2th/dsh-codex-effort-slider (MIT).

## Licentie & bronvermelding

[MIT](../../../LICENSE); upstream Microqian2th/dsh-codex-effort-slider is eveneens MIT, zie CONTRIBUTORS.md.

---

Alle details, schermafbeeldingen en technische notities vindt u in [Volledige Chinese documentatie](../../../README.md)

