[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# Gliso de esforro de razonamento DSH (estilo Codex)

Engade un gliso de esforro de razonamento de estilo Codex no menú do modelo DeepSeek Harness. Os cores, a estrela de areia e o nivel previsualizado actualizan se arrastra o gliso, e só o nivel mostrado se aplica na publicación. Clicando con o botón direito podes personalizar temas, partículas e o sentido do arrastre. Este repositorio contén a versión autónoma extraída de dsh-think-speed.

## Características

- A posición, cor, partículas e nivel previsualizado actualizan se arrastra; só se comiten na publicación, con rollback se o gesto se cancela.
- Cando se selecciona "Automático", o arrastre é meramente decorativo e nunca sobrescreve o "Automático" proporcionado polo modelo; a selección dun nivel concreto restablece o control manual.
- 4 sentidos de arrastre (rápido/limpo/completo/snap suave), 3 gradientes de cor, 4 formas de partículas e 4 efectos acumulables.
- Acesible mediante teclado (flechas, Home/End); as configuracións obtidas cun clic direito aplican instantáneamente e permanecen no cliente actual.

## Comezo rápido

DSH Desktop: Configuración → Plugins → Engadir Plugin, introduce `dsh-codex-effort-slider`, seguidamente ciña completamente e abre de novo DSH.
Windows ZIP: extrae o ZIP da versión a un directorio permanente, executa `install.cmd`, e abre de novo DSH.
CLI: `dsh plugin --profile tui add dsh-codex-effort-slider`; probas: `npm test` (Node 22+).
Clicade con o botón direito no deslizador de configuración; un long press en toque ou Shift+F10 cun foco de teclado tamén funciona.

## Requisitos

DeepSeek Harness (escritorio ou outro perfil) con un modelo que ten soporte para esforzos de raciocinio; Node.js 22+ para desenvolvemento.

## Notas

- Ciña completamente e abre de novo o DSH despois da instalación; o deslizador aparece entre os modelos que teñen soporte para esforzos de raciocinio.
- Este repositorio é un fork / división autónoma de Microqian2th/dsh-codex-effort-slider (MIT).

## Licencias e créditos

[MIT](../../../LICENSE); o Microqian2th/dsh-codex-effort-slider de orixe tamén é MIT, vea CONTRIBUTORS.md.

---

Para máis detalles, capturas de pantalla e documentación completa, consulte o [Completo README en chino simplificado](../../../README.md)

