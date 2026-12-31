[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# DSH motyvavimo pastangų slydiklis (Codex stiliaus savarankiškas)

"DeepSeek Harness" modelio meniu pridedamas Kodekso stiliaus mąstymo pastangų slydiklis. Spalvos, žvaigždžių dulkės ir išankstinis lygis seka mygtuką, kai traukiate, ir tik rodomas lygis taikomas paleistuvime. Dešiniuoju mygtuko mygtuvu galite pritaikyti temas, daleles ir traukti jausmą. Šis repo turi savarankišką atskyrimą nuo dsh-think-speed.

## Įvairūs požymiai

- Pozicija, spalva, dalelės ir išankstinio peržiūros lygis atnaujinami kartu traukiant; patvirtinamas tik paleistuvu, su grįžimu, jei gestas atšauktas
- Kai pasirinktas "Auto", vilkimas yra tik dekoratyvinis ir niekada nepakeičia modelio pateikto "Auto"; pasirenkant konkretų lygį atkuriamas rankinis valdymas
- 4 sukibimo pojūčiai (greitas / švarus / pilnas / sklandus paspaudimas), 3 spalvų gradientai, 4 dalelių formos ir 4 įtempti efektai
- Klaviatūra prieinama (strėlės, Home/End); dešiniojo mygtuko nustatymai taikomi iš karto ir išlieka dabartiniame kliente

## Greitas pradžia

DSH darbalaukio: nustatymai → įskiepiai → pridėti įskiepį, įveskite `dsh-codex-effort-slider`, tada visiškai išjunkite ir vėl atidarykite DSH.
Windows ZIP: ištraukti išleidimo ZIP į nuolatinį aplanką, paleisti `install.cmd`, tada vėl atidaryti DSH.
CLI: `dsh plugin --profile tui add dsh-codex-effort-slider`; bandymai: `npm test` (22+ mazgas).
Dešiniuoju mygtuku paspauskite slenkstinį, kad galėtumėte nustatyti nustatymus; taip pat veikia ilgą spausdinimą ant liesties arba Shift+F10 su klaviatūros fokusu.

## Reikalavimas

"DeepSeek Harness" (darbo kompiuteris ar kitas profilis) su modeliu, kuris palaiko argumentavimo pastangas; Node.js 22+ plėtrai.

## Pastabos

- Įdiegus DSH, visiškai išjunkite ir vėl atidarykite; slydiklis rodomas po modeliais, kurie palaiko argumentavimo pastangas.
- Ši duomenų saugykla yra "Microqian2th/dsh-codex-effort-slider" (MIT) junginys.

## Licencijos ir kreditai

[MIT](../../../LICENSE); "Microqian2th/dsh-codex-effort-slider" yra taip pat MIT, žr. CONTRIBUTORS.md.

---

Daugiau informacijos, ekrano nuotraukų ir išsamios dokumentacijos galima rasti [Visas paprastesnis kinų kalbos skaitymas](../../../README.md)

