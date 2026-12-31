[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# DSH Reasoning Effort Slider (Codexový samostatný)

Pridáva posuvník úsilí v štýle Codex do menu modelu DeepSeek Harness. Farby, hviezdny prach a zobrazená úroveň sledujú gombík pri presúvaní a iba zobrazená hladina sa uplatní pri uvoľnení. Pravým kliknutím na tlačidlo prispôsobiť témy, častice a pocit presunu. Toto repo drží samostatný rozdelenie od dsh-think-speed.

## Vytváranie

- Pozícia, farba, častice a úroveň náhľadu sa aktualizujú spoločne počas presunu; je viazaný len pri uvoľnení, s spätným spustením, ak je gesto zrušené
- Keď je zvolené Auto, presúvanie je iba dekoratívne a nikdy nepripúšťa modelom poskytnuté Auto; výber konkrétnej úrovne obnovuje manuálne ovládanie
- 4 odtiahnutie (rýchle/čisté/plné/hladký snap), 3 farebné gradienty, 4 tvary častíc a 4 hromaditeľné efekty
- Prístup k klávesnici (streľky, Domov/Koniec); nastavenia kliknutím pravým tlačidlom sa uplatňujú okamžite a pretrvávajú v aktuálnom klientovi

## Rýchly začiatok

DSH Desktop: Settings → Plugins → Add Plugin, zadajte `dsh-codex-effort-slider`, potom úplne ukončiť a znovu otvoriť DSH.
Windows ZIP: extrahovať uvoľnenie ZIP do trvalého priečinka, spustiť `install.cmd` a potom znovu otvoriť DSH.
CLI: `dsh plugin --profile tui add dsh-codex-effort-slider`; skúšky: `npm test` (základ 22+).
Kliknite pravým tlačidlom na posuvník pre nastavenia; tiež funguje dlhé stlačenie na dotyk alebo Shift+F10 s klávesovým zameraním.

## Požiadavky

DeepSeek Harness (Desktop alebo iný profil) s modelom, ktorý podporuje úsilí o odôvodnenie; Node.js 22+ pre vývoj.

## Poznámky

- Po inštalácii úplne ukončite a znovu otvorte DSH; posuvník sa zobrazí pod modelmi, ktoré podporujú úsilí o odôvodnenie.
- Toto úložisko je rozdelenie Microqian2th/dsh-codex-effort-slider (MIT).

## Licencia a kreditné prostriedky

[MIT](../../../LICENSE); upstream Microqian2th/dsh-codex-effort-slider je tiež MIT, pozri CONTRIBUTORS.md.

---

Ďalšie podrobnosti, screenshoty a úplná dokumentácia nájdete v [Úplné zjednodušené čínske čítačky](../../../README.md)

