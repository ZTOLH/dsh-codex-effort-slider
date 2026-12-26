[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · **Italiano** · [全部 149 种语言 →](../LANGUAGES.md)

# Cursore dello sforzo di ragionamento DSH (versione Codex autonoma)

Aggiunge un cursore dello sforzo di ragionamento in stile Codex al menu dei modelli di DeepSeek Harness. Durante il trascinamento colori, polvere di stelle e livello in anteprima cambiano insieme; viene applicato solo il livello visibile al rilascio. Tasto destro per temi, particelle e sensazione. Versione autonoma separata da dsh-think-speed.

## Funzionalità principali

- Posizione, colore, particelle e livello in anteprima sincronizzati; conferma al rilascio e annullamento se il gesto viene interrotto
- Con Auto selezionato il trascinamento è decorativo e non sovrascrive l'Auto del modello; scegliere un livello concreto ripristina il controllo manuale
- 4 sensazioni di trascinamento, gradienti a 3 colori, 4 forme di particelle e 4 effetti cumulabili
- Accessibile da tastiera (frecce, Home/End); impostazioni con tasto destro immediate e persistenti

## Avvio rapido

DSH Desktop: Impostazioni → Plugin → Aggiungi plugin, inserisci `dsh-codex-effort-slider`, poi chiudi e riapri completamente DSH.
Windows ZIP: estrai lo ZIP in una cartella permanente, esegui `install.cmd` e riapri DSH.
CLI: `dsh plugin --profile tui add dsh-codex-effort-slider`; test: `npm test` (Node 22+).
Tasto destro sul cursore apre le impostazioni; su touch pressione lunga, da tastiera Shift+F10.

## Requisiti

DeepSeek Harness con un modello che supporti livelli di sforzo di ragionamento; Node.js 22+ per lo sviluppo.

## Note

- Chiudi e riapri completamente DSH dopo l'installazione; il cursore compare nei modelli compatibili.
- Questo repository è un fork / versione autonoma di Microqian2th/dsh-codex-effort-slider (MIT).

## Licenza e crediti

[MIT](../../../LICENSE); l'upstream Microqian2th/dsh-codex-effort-slider è anch'esso MIT, vedi CONTRIBUTORS.md.

---

Per dettagli completi, screenshot e note tecniche, consultare [Documentazione completa in cinese](../../../README.md)
