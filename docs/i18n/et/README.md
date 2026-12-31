[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# DSH Reasoning Effort Slider (koodeksi stiilis eraldiseisev)

Lisab DeepSeek Harnessi mudelimenüüsse Codex-stiilis arutluskäigu liuguri. Värvid, tähetolm ja eelvaate tase järgivad lohistamisel nuppu ning vabastamisel rakendatakse ainult näidatud taset. Teemade, osakeste ja lohistamistunde kohandamiseks paremklõpsake. See repo sisaldab eraldiseisvat jaotust dsh-think-speedist.

## Eesmärgid

- Asukoht, värv, osakesed ja eelvaate tase värskendatakse koos lohistamise ajal; tehakse ainult vabastamisel, tagasivõtmine, kui žest tühistatakse
- Kui on valitud Automaatne, on lohistamine ainult dekoratiivne ega alista kunagi mudeli pakutavat automaatset; betooni taseme valimine taastab käsitsi juhtimise
- 4 lohistamistunnet (kiire/puhas/täielik/sujuv klõps), 3-värviline gradient, 4 osakeste kuju ja 4 virnastatavat efekti
- Klaviatuurile juurdepääsetav (nooled, avaleht/lõpp); paremklõpsu sätted rakenduvad kohe ja jäävad praeguses kliendis alles

## Kiire algus

DSH töölaud: Seaded → Pluginad → Lisa plugin, sisestage `dsh-codex-effort-slider`, seejärel sulgege täielikult ja avage DSH uuesti.
Windows ZIP: ekstraheerige väljalaske ZIP püsivasse kausta, käivitage `install.cmd`, seejärel avage uuesti DSH.
CLI: `dsh plugin --profile tui add dsh-codex-effort-slider`; testid: `npm test` (sõlm 22+).
Seadete kuvamiseks paremklõpsake liugurit; toimib ka pikalt puutevajutusega või klaviatuuri fookusega Shift+F10.

## Nõuded

DeepSeek Harness (töölaua või muu profiil) mudeliga, mis toetab arutluskäike; Node.js 22+ arendamiseks.

## Märkused

- Lõpetage täielikult ja avage DSH pärast installimist uuesti; liugur kuvatakse arutlustööd toetavate mudelite all.
- See hoidla on Microqian2th/dsh-codex-effort-slider (MIT) kahvel / eraldiseisev pool.

## Litsents ja krediidid

[MIT](../../../LICENSE); ülesvoolu Microqian2th/dsh-codex-effort-slider on samuti MIT, vt CONTRIBUTORS.md.

---

Täiendava teabe, ekraanilõpe ja täieliku dokumentaatsiooni saamiseks [Kinnakeelne lihtsustatud lugemine](../../../README.md)

