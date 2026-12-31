[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# Slider pre úsilie rozvoja (štýl Codex, samostatný)

Pridá slider pre úsilie rozvoja v štýle Codex do menu modelu DeepSeek Harness. Barvy, zrúdené častice a zobrazený úroveň sa aktualizujú pri pohybe ovládacej kôlky a len zobrazená úroveň sa používa pri vydaní. Pravý klik umožní prispôsobenie tém, častíc a pohybového vzhľadu. Tento repo obsahuje samostatnú verziu od dsh-think-speed.

## Vytváranie

- Pozícia, farba, častice a zobrazená úroveň sa aktualizujú spolu pri pohybe; aktualizujú sa iba pri vydaní, s vrátením stavu v prípade odmietnutia gestu.
- Keď je vybraná možnosť „Automaticky“, pohyb je len dekoratívny a nikdy nezastupuje automatickú hodnotu poskytnutú modelom; výber konkrétnej úrovne obnoví ručnú kontrolu.
- 4 druhy pohybov (rychle, čisté, plné, hladké zatiahnutie), 3 farbové gradienty, 4 tvarov častíc a 4 zložiteľné efekty
- Prijateľná pre klávesnicu (šípky, Domov/Koniec); nastavenia pravého kliknutia sa prihlásia okamžite a udržia v aktuálnom kliente.

## Rýchly začiatok

DSH Desktop: Nastavenia → Pluginy → Pridať plugin, zadajte `dsh-codex-effort-slider`, potom úplne ukončite a znovu spustite DSH.
Windows ZIP: extrahujte ZIP súbor pre výstup do trvalého adresára, spustite `install.cmd`, potom znovu otvoríte DSH.
Priklad: `dsh plugin --profile tui add dsh-codex-effort-slider`; testy: `npm test` (Node.js 22+).
Kliknite pravý tlačidlo na škálu pre nastavenia; dlhý stlačenie pri dotyku alebo Shift+F10 s fokusom klávesnice funguje aj tak.

## Požiadavky

Profil DeepSeek Harness (stolový alebo iný profil) s modelom, ktorý podporuje úsilie výpočtu; Node.js 22+ pre vývoj.

## Poznámky

- Zavriete DSH úplne a znova ho otvoríte po inštalácii; škála sa objaví medzi modelmi, ktoré podporujú úsilie výpočtu.
- Táto repozitária je odvodená / samostatná verzia Microqian2th/dsh-codex-effort-slider (MIT).

## Licencia a kreditné prostriedky

[MIT](../../../LICENSE); pôvodný Microqian2th/dsh-codex-effort-slider je tiež MIT, pozrite si CONTRIBUTORS.md.

---

Ďalšie podrobnosti, screenshoty a úplná dokumentácia nájdete v [Úplné zjednodušené čínske čítačky](../../../README.md)

