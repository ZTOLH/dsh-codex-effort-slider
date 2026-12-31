[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# Posuvník DSH Reasoning Effort (samostatný v štýle Codex)

Do ponuky modelu DeepSeek Harness pridáva jazdec na uvažovanie v štýle Codex. Farby, hviezdny prach a zobrazená úroveň sa pri ťahaní riadia ovládačom a pri uvoľnení sa použije iba zobrazená úroveň. Kliknutím pravým tlačidlom myši prispôsobíte motívy, častice a ťahanie. Toto repo obsahuje samostatné rozdelenie od dsh-think-speed.

## Vytváranie

- Pozícia, farba, častice a úroveň náhľadu sa aktualizujú počas ťahania; vykonaná iba pri uvoľnení, s návratom späť, ak je gesto zrušené
- Keď je vybratá možnosť Auto, ťahanie je len dekoratívne a nikdy neprepíše režim Auto, ktorý poskytuje model; výber konkrétnej úrovne obnoví manuálne ovládanie
- 4 ťahy (rýchle/čisté/plné/hladké zachytenie), 3-farebné prechody, 4 tvary častíc a 4 stohovateľné efekty
- Prístupná klávesnica (šípky, Home/End); Nastavenia po kliknutí pravým tlačidlom myši sa použijú okamžite a zostanú v aktuálnom klientovi

## Rýchly začiatok

Pracovná plocha DSH: Nastavenia → Doplnky → Pridať doplnok, zadajte `dsh-codex-effort-slider`, potom úplne ukončite a znova otvorte DSH.
Windows ZIP: rozbaľte archív vydania do trvalého priečinka, spustite `install.cmd` a potom znova otvorte DSH.
CLI: `dsh plugin --profile tui add dsh-codex-effort-slider`; testy: `npm test` (Node 22+).
Kliknite pravým tlačidlom myši na posúvač pre nastavenia; funguje aj dlhé stlačenie dotyku alebo Shift+F10 so zameraním klávesnice.

## Požiadavky

DeepSeek Harness (Desktop alebo iný profil) s modelom, ktorý podporuje snahu o uvažovanie; Node.js 22+ pre vývoj.

## Poznámky

- Po inštalácii úplne zatvorte a znova otvorte DSH; posuvník sa zobrazí pod modelmi, ktoré podporujú snahu o uvažovanie.
- Toto úložisko je rozvetvené / samostatné rozdelenie Microqian2th/dsh-codex-effort-slider (MIT).

## Licencia a kreditné prostriedky

[MIT](../../../LICENSE); upstream Microqian2th/dsh-codex-effort-slider je tiež MIT, pozri CONTRIBUTORS.md.

---

Ďalšie podrobnosti, screenshoty a úplná dokumentácia nájdete v [Úplné zjednodušené čínske čítačky](../../../README.md)

