[简体中文](README.md) · [English](README.en.md) · [한국어](README.ko.md) · [日本語](README.ja.md) · [Русский](README.ru.md) · **Español** · [Français](README.fr.md) · [Deutsch](README.de.md) · [Português](README.pt.md) · [Italiano](README.it.md) · [हिन्दी](README.hi.md) · [বাংলা](README.bn.md) · [Bahasa Indonesia](README.id.md) · [اردو](README.ur.md) · [Nigerian Pidgin](README.pcm.md) · [مصرى](README.ar.md) · [मराठी](README.mr.md) · [Tiếng Việt](README.vi.md) · [తెలుగు](README.te.md) · [Kiswahili](README.sw.md) · [Hausa](README.ha.md) · [Türkçe](README.tr.md) · [لہندا پنجابی](README.pa.md) · [தமிழ்](README.ta.md) · [粵語](README.yue.md) · [吳語](README.wuu.md) · [فارسی (ایران)](README.fa.md) · [ไทย](README.th.md) · [ગુજરાતી](README.gu.md) · [ಕನ್ನಡ](README.kn.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Українська](README.uk.md) · [Čeština](README.cs.md) · [Svenska](README.sv.md) · [Dansk](README.da.md) · [Suomi](README.fi.md) · [Norsk bokmål](README.nb.md) · [Ελληνικά](README.el.md) · [עברית](README.he.md) · [Română](README.ro.md) · [Magyar](README.hu.md) · [Български](README.bg.md) · [Bahasa Melayu](README.ms.md) · [Filipino](README.tl.md) · [မြန်မာဘာသာ](README.my.md) · [ភាសាខ្មែរ](README.km.md) · [नेपाली](README.ne.md) · [മലയാളം](README.ml.md) · [Azərbaycan](README.az.md) · [Oʻzbekcha](README.uz.md) · [繁體中文](README.zh-TW.md)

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

[MIT](LICENSE); el proyecto original Microqian2th/dsh-codex-effort-slider también es MIT, véase CONTRIBUTORS.md.

---

Para detalles completos, capturas y notas técnicas, consulte [Documentación completa en chino](README.md)
