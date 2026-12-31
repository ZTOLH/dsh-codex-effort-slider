[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# DSH Zerbitzua Ezberdintasunaren Sartu (Codex-estilako)

Azaldu da Codex-estilako ezberdintasunaren sartu DSH-ko modelo menuan. Kolorak, estarduak eta ikusleak zeharkatzen dira zuzenean, eta bakarrik ikusleak aplikatu daitezke erabiltzean. Zerbitzua ezberdintasunak, partikulak eta zuzeneko gaitasuna aldatzeko klik egin daiteke. Hau da dsh-think-speedren zerbitzua.

## Berezitasunak

- Posizioa, kolora, partikulak eta ikusleak zuzenean egiten dira zuzenean; bakarrik erabiltzean komitatu daitezke, eta ordezkatu daiteke gaitasunak ez dagoela.
- "Automatikoa" aukeratuta, zuzenean ez dagoen, eta ez da modeloaren "Automatikoa" bidez ezberdintzeko; konkretua aukeratuz, kontrola manual bat dago.
- 4 zuzenean (hiztegia/lima/zuhaitz/suporta), 3 kolor-gradiente, 4 partikularen forma eta 4 ezberdintzeko efektua
- Keyboarda erabil daiteke (zirrak, Home/End); klik egin daiteke eta ez dagoen, eta ez dagoen aktibatuta.

## Azkar hasi

DSH Desktop: Eremuak → Pluginak → Plugin bat gehitu, `dsh-codex-effort-slider` sartu, ondoren DSHa heltzeko eta zehar ezartzeko.
Windows ZIP: ZIPa erabiltzen da, zehar zehar, `install.cmd`, ondoren DSHa hautatu.
CLI: `dsh plugin --profile tui add dsh-codex-effort-slider`; testea: `npm test` (Node 22+).
Zerbitzua sortu, zure modeloa "reasoning efforts" edo "effort" ondo ezarri duela; Node.js 22+ erabiltzen dugu.

## Beharrezkoak

DeepSeek Harness (Desktop edo bestelako profilak) modeloa bidez "reasoning efforts" ondo egingo duela; Node.js 22+ erabiltzen dugu.

## Oharrak

- DSHa heltzeko eta berriro hasi beharko duzun; zure modeloak "reasoning effort" ondo ezarri duela ikusten da.
- Horren arazoak Microqian2th/dsh-codex-effort-slider (MIT) bidez sortu dira.

## Lizentzia eta kredituak

[MIT](../../../LICENSE); Microqian2th/dsh-codex-effort-slider ezaugarri handiagoa da, MIT izan duela, ikusi nahi duzun CONTRIBUTORS.md.

---

Informazio gehiago, pantaila-irudiak eta dokumentazio osoa [Txinatar Hizkuntza Sinplifikatuaren Irakurketa](../../../README.md)

