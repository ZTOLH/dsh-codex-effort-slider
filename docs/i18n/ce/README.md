[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# DSH Reasoning Effort Slider (Codex-style standalone)

АбавIа а Codex- стили рaзмислящия усилия слайдер до DeepSeek Harness модел меню. Цветы, stardust и предварительно просмотренный уровень следуют за кнопкой при вытягивании, и только показанный уровень применяется на выпуске. Правый клик для изменения тем, частиц и перетаскивания чувства. Этот репо содержит автономную разбивку от dsh- think- speed.

## Функции

- Позиция, цвет, частицы и уровень предварительного просмотра обновляются вместе при перемещении; только после освобождения, с возвратом если жест отменяется
- When Auto is selected, dragging is decorative only and never overrides the model-provided Auto; choosing a concrete level restores manual control
- 4 drag feels (fast/clean/full/smooth snap), 3-color gradients, 4 particle shapes and 4 stackable effects
- Клавиатура доступна (arrows, Home/End); право-клик настройки применяются моментально и сохраняются в текущем клиенте

## Quick Start

DSH Desktop: Settings → Plugins → Add Plugin, enter `dsh-codex-effort-slider`, then fully quit and reopen DSH.
Windows ZIP: extract the release ZIP to a permanent folder, run `install.cmd`, then reopen DSH.
ЦЛИ: `dsh plugin --profile tui add dsh-codex-effort-slider`; тесташ: `npm test` (22+ узел).
Right-click the slider for settings; long-press on touch or Shift+F10 with keyboard focus also works.

## Рекомендации

DeepSeek Harness (Desktop o outro profil) cun un modelo ke suporta razonamiento esfuerzos; Node.js 22+ pa desarrollo.

## Ноты

- Fully quit and reopen DSH after installation; the slider appears under models that support reasoning effort.
- This repository is a fork / standalone split of Microqian2th/dsh-codex-effort-slider (MIT).

## Licence & Credits

[MIT](../../../LICENSE); upstream Microqian2th/dsh-codex-effort-slider is also MIT, see CONTRIBUTORS.md.

---

For more details, screenshots and full documentation, see the Detailed description of this page. [Simplified Chinese README](../../../README.md)

