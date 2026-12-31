[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# DSH Reasoning Effort Slider (samostatný v štýle kódexu)

Pridaje k menu modelu DeepSeek Harness posunový nástroj na rozumu v štýle Codex. Farby, hviezdny prach a predbežná úroveň sledujú tlačidlo pri ťahaní a iba zobrazený úroveň sa uplatňuje pri uvoľnení. Pravý kliknite na prispôsobenie tém, častíc a pocit ťahania. Toto repo drží samostatný rozdelenie od dsh-think-speed.

## Vytváranie

- Pozícia, farba, častice a úroveň predbežného zobrazenia sa aktualizujú spolu počas ťahania; sú vykonané iba pri uvoľnení s spätným odbočením v prípade zrušenia gesta
- Keď je Auto vybrané, ťahanie je len dekoratívny a nikdy neprekonáva modelom poskytnutý Auto; výber betónovej úrovne obnovuje ručnú riadenie
- 4 pocity odtiahnutia (rýchly/čisté/plný/sladký zákrok), 3 farebné gradienty, 4 tvary častíc a 4 efekty hromaditeľné
- Prístupná klávesnica (strely, Home/End); nastavenia pravej tlačidla sa uplatňujú okamžite a pretrvávajú v aktuálnom klientovi

## Rýchly začiatok

DSH Desktop: Nastavenia → Pluginy → Pridať plugin, zadať `dsh-codex-effort-slider`, potom úplne ukončiť a znovu otvoriť DSH.
Windows ZIP: vytiahnite uvoľnenie ZIP do trvalého priečinku, spustite `install.cmd` a potom znovu otvorte DSH.
CLI: `dsh plugin --profile tui add dsh-codex-effort-slider`; skúšky: `npm test` (núdok 22+).
Po nastavení kliknite na posunák pravým tlačidlom; tiež funguje stlačenie dotyk alebo Shift+F10 s klavírovým zameraním.

## Požiadavky

DeepSeek Harness (desktop alebo iný profil) s modelom, ktorý podporuje úsilí o rozumu; Node.js 22+ pre vývoj.

## Poznámky

- Po inštalácii úplne vypnite a znovu otvorte DSH; prezerák sa zobrazí pod modelmi, ktoré podporujú úsilí o rozumu.
- Tento repository je rozdeľovanie Microqian2th/dsh-codex-effort-slider (MIT).

## Licencia a kreditné prostriedky

[MIT](../../../LICENSE); upstream Microqian2th/dsh-codex-effort-slider je tiež MIT, pozri CONTRIBUTORS.md.

---

Ďalšie podrobnosti, screenshoty a úplná dokumentácia nájdete v [Úplné zjednodušené čínske čítačky](../../../README.md)

