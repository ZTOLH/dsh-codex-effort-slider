[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# Control deslizante de esforzo de razoamento DSH (estilo Codex autónomo)

Engade un control deslizante de esforzo de razoamento estilo Codex ao menú do modelo DeepSeek Harness. As cores, o po de estrelas e o nivel de vista previa seguen a perilla mentres arrastras, e só se aplica o nivel mostrado ao soltar. Fai clic co botón dereito para personalizar temas, partículas e sensación de arrastre. Este repositorio mantén a división independente de dsh-think-speed.

## Características

- A posición, a cor, as partículas e o nivel de vista previa actualízanse xuntos ao arrastrar; só se compromete ao lanzamento, con reversión se o xesto se cancela
- Cando se selecciona Automático, o arrastre é só decorativo e nunca anula o Auto proporcionado polo modelo; a elección dun nivel de formigón restablece o control manual
- 4 sensacións de arrastre (rápido/limpo/completo/suave), degradados de 3 cores, 4 formas de partículas e 4 efectos apilables
- Accesible ao teclado (frechas, Inicio/Fin); A configuración do clic co botón dereito aplícase ao instante e persiste no cliente actual

## Comezo rápido

Escritorio DSH: Configuración → Complementos → Engadir complemento, introduza `dsh-codex-effort-slider`, despois saia por completo e volve abrir DSH.
Windows ZIP: extrae o ZIP de lanzamento nun cartafol permanente, executa `install.cmd` e volve abrir DSH.
CLI: `dsh plugin --profile tui add dsh-codex-effort-slider`; probas: `npm test` (Nodo 22+).
Fai clic co botón dereito no control deslizante para a configuración; Manter presionado o toque ou Shift+F10 co enfoque do teclado tamén funciona.

## Requisitos

Arnés DeepSeek (escritorio ou outro perfil) cun modelo que admita os esforzos de razoamento; Node.js 22+ para desenvolvemento.

## Notas

- Saia completamente e reabre DSH despois da instalación; o control deslizante aparece baixo modelos que admiten o esforzo de razoamento.
- Este repositorio é unha división fork/autónomo de Microqian2th/dsh-codex-effort-slider (MIT).

## Licencias e créditos

[MIT](../../../LICENSE); Microqian2th/dsh-codex-effort-slider tamén é MIT, consulte CONTRIBUTORS.md.

---

Para máis detalles, capturas de pantalla e documentación completa, consulte o [Completo README en chino simplificado](../../../README.md)

