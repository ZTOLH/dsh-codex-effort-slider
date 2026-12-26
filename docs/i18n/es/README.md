[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · **Español** · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# Deslizador de esfuerzo de razonamiento DSH (versión Codex independiente)

Añade un deslizador de esfuerzo de razonamiento estilo Codex al menú de modelos de DeepSeek Harness. Al arrastrar, colores, estrellas y nivel previsto cambian juntos; solo se aplica el nivel mostrado al soltar. Clic derecho para personalizar paleta, partículas y tacto. Versión independiente separada de dsh-think-speed.

## Funciones principales

- Posición, color, partículas y nivel previo sincronizados durante el arrastre; se confirma al soltar y se revierte si se cancela
- Con Auto seleccionado, arrastrar es decorativo y no sobrescribe el Auto del modelo; elegir un nivel concreto restaura el control manual
- 4 sensaciones de arrastre, gradientes de 3 colores, 4 formas de partículas y 4 efectos acumulables
- Accesible por teclado (flechas, Home/End); los ajustes con clic derecho se aplican al instante y se guardan

## Inicio rápido

DSH Desktop: Ajustes → Complementos → Añadir complemento, escribe `dsh-codex-effort-slider` y reinicia DSH por completo.
Windows ZIP: descomprime el ZIP en una carpeta permanente, ejecuta `install.cmd` y reinicia DSH.
CLI: `dsh plugin --profile tui add dsh-codex-effort-slider`; pruebas: `npm test` (Node 22+).
Clic derecho sobre el deslizador abre los ajustes; en táctil, mantener pulsado; con teclado, Shift+F10.

## Requisitos

DeepSeek Harness con un modelo que admita niveles de razonamiento; Node.js 22+ para desarrollo.

## Notas

- Sal y vuelve a abrir DSH por completo tras instalar; el deslizador aparece en modelos compatibles.
- Este repo es un fork / versión separada de Microqian2th/dsh-codex-effort-slider (MIT).

## Licencia y créditos

[MIT](../../../LICENSE); el proyecto original Microqian2th/dsh-codex-effort-slider también es MIT, véase CONTRIBUTORS.md.

---

Para detalles completos, capturas y notas técnicas, consulte [Documentación completa en chino](../../../README.md)
