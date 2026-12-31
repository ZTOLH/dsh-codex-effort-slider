[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# Control lliscant d'esforç de raonament DSH (autònom d'estil Codex)

Afegeix un control lliscant d'esforç de raonament d'estil Codex al menú del model DeepSeek Harness. Els colors, la pols d'estrelles i el nivell de vista prèvia segueixen el botó mentre arrossegueu, i només s'aplica el nivell mostrat en llançar-lo. Feu clic amb el botó dret per personalitzar els temes, les partícules i la sensació d'arrossegament. Aquest repo manté la divisió autònoma de dsh-think-speed.

## Característiques

- La posició, el color, les partícules i el nivell de vista prèvia s'actualitzen junts mentre arrossegueu; només es compromet a l'alliberament, amb rollback si el gest es cancel·la
- Quan se selecciona Automàtic, arrossegar només és decoratiu i mai no anul·la l'Automàtic proporcionat pel model; l'elecció d'un nivell de formigó restableix el control manual
- 4 sensacions d'arrossegament (ràpid / net / complet / suau), degradats de 3 colors, 4 formes de partícules i 4 efectes apilables
- Teclat accessible (fletxes, Inici/Fi); La configuració del clic dret s'aplica a l'instant i persisteix al client actual

## Un començament ràpid

DSH Desktop: Configuració → Connectors → Afegeix un connector, introduïu `dsh-codex-effort-slider` i, a continuació, tanqueu completament i torneu a obrir DSH.
Windows ZIP: extreu el ZIP de la versió a una carpeta permanent, executeu `install.cmd` i torneu a obrir DSH.
CLI: `dsh plugin --profile tui add dsh-codex-effort-slider`; proves: `npm test` (Node 22+).
Feu clic amb el botó dret al control lliscant per a la configuració; Premeu llargament el toc o Maj+F10 amb el focus del teclat també funciona.

## Requisits

Arnès DeepSeek (escriptori o un altre perfil) amb un model que admeti els esforços de raonament; Node.js 22+ per al desenvolupament.

## Notes

- Tanqueu completament i torneu a obrir DSH després de la instal·lació; el control lliscant apareix sota els models que admeten l'esforç de raonament.
- Aquest repositori és una divisió fork/autònoma de Microqian2th/dsh-codex-effort-slider (MIT).

## Licència i crèdits

[MIT](../../../LICENSE); Microqian2th/dsh-codex-effort-slider també és MIT, vegeu CONTRIBUTORS.md.

---

Per més detalls, captures d'escrí i documentació completa, consulteu el [Completa lectura simplificada xinesa](../../../README.md)

