[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# Deslizador de esforzo de razoamento DSH (de estilo Codex)

Engade un control deslizante de esforzo de razoamento estilo Codex ao menú do modelo DeepSeek Harness. As cores, o po estelar e o nivel de vista previa seguen o botón mentres arrastra, e só se aplica o nivel mostrado á liberación. Fai clic dereito para personalizar temas, partículas e sensación de arrastre. Este repo mantén a división autónoma de dsh-think-speed.

## Características

- Posición, cor, partículas e nivel de vista previa actualizanse xuntos mentres se arrastra; só se compromete ao soltar, con rollback se o xesto é cancelado
- Cando se selecciona Auto, o arrastre é decorativo só e nunca anula o Auto proporcionado polo modelo; a elección dun nivel concreto restaura o control manual
- 4 sensacións de arrastre (rápido / limpo / completo / suave), 3 gradientes de cores, 4 formas de partículas e 4 efectos apilables
- Accesible por teclado (flechas, Inicio/Fim); os axustes de clic dereito aplícanse instantaneamente e persisten no cliente actual

## Comezo rápido

Desktop de DSH: Configuración → Plugins → Engadir Plugin, introduza `dsh-codex-effort-slider`, logo abandona completamente e reabre DSH.
Windows ZIP: extraer o ZIP de liberación a unha carpeta permanente, executar `install.cmd` e reabrir DSH.
CLI: `dsh plugin --profile tui add dsh-codex-effort-slider`; probas: `npm test` (Nodo 22+).
Fai clic co botón dereito do control deslizante para axustar; tamén funciona premendo durante moito tempo o toque ou Shift+F10 co foco no teclado.

## Requisitos

DeepSeek Harness (Desktop ou outro perfil) cun modelo que soporta esforzos de razoamento; Node.js 22+ para o desenvolvemento.

## Notas

- Apagar completamente e reabrir DSH despois da instalación; o control deslizante aparece baixo os modelos que soportan o esforzo de razoamento.
- Este repositorio é un fork / standalone split de Microqian2th/dsh-codex-effort-slider (MIT).

## Licencias e créditos

[MIT](../../../LICENSE); enriba Microqian2th/dsh-codex-effort-slider tamén é MIT, véxase CONTRIBUTORS.md.

---

Para máis detalles, capturas de pantalla e documentación completa, consulte o [Completo README en chino simplificado](../../../README.md)

