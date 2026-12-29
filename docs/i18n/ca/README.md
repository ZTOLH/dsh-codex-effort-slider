[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# Fletxa d'esforç de raonament DSH (estil Codex)

Afegeix una fletxa d'esforç de raonament de tipus Codex al menú del model DeepSeek Harness. Els colors, la estrela i el nivell previst es synchronitzen amb el knob mentre es treu, i només el nivell mostrat es fa efectiu en l'enviament. Fes clic amb el botó dret per personalitzar temes, partícules i la sensació de treure. Aquest repositori conté la versió autònoma extraïda de dsh-think-speed.

## Característiques

- La posició, el color, les partícules i el nivell previst es mostren conjuntament mentre es treu; només es comenta en l'enviament, amb retroactivitat si es cancel·la la gestió.
- Quan s'escull "Automàtic", el treure és decoratiu i mai substitueix l'automàtic proporcionat per al model; escollir un nivell concret restaura el control manual.
- 4 estils de treure (ràpid, net, complet, arrastre suau), 3 gradients de color, 4 formes de partícules i 4 efectes acumulables.
- Accessible amb teclat (fletxes, Home/End); les opcions d'ajust amb clic dret es fan efectives immediatament i es mantenen al client actual.

## Un començament ràpid

DSH Desktop: Configuració → Plugins → Afegir Plugin, introdueix `dsh-codex-effort-slider`, després tanca completament i obre de nou DSH.
Windows ZIP: extrau el ZIP de la versió a un directori permanent, executa `install.cmd`, després obre de nou DSH.
Línia d'ordres (CLI): `dsh plugin --profile tui add dsh-codex-effort-slider`; proves: Z`npm test` (Node 22+).
Feu un clic amb el botó dret al controlador de configuració; fer un pressió llarga en dispositius de tocar o pressionar Shift+F10 amb foc de teclat també funciona.

## Requisits

DeepSeek Harness (per a la versió de escritori o un altre perfil) amb un model que suporti esforços de raonament; Node.js 22+ per al desenvolupament.

## Notes

- Tancar completament i obrir de nou DSH després de l'instal·lació; el controlador apareix sota els models que suporten esforços de raonament.
- Aquesta repòsita és una fork / separació autònoma de Microqian2th/dsh-codex-effort-slider (MIT).

## Licència i crèdits

[MIT](../../../LICENSE); el Microqian2th/dsh-codex-effort-slider original també és MIT, veure CONTRIBUTORS.md.

---

Per més detalls, captures d'escrí i documentació completa, consulteu el [Completa lectura simplificada xinesa](../../../README.md)

