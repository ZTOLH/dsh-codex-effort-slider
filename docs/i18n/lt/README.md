[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# DSH motyvavimo pastangų skydiklis (vienas pagal kodeksą)

Į DeepSeek Harness modelio meniu pridedamas "Codex" stiliaus mąstymo pastangų sleidyklas. Žuvys, žvaigždžių dulkės ir matomas lygis sekasi šlapimo mygtuką, kai traukiate, o tik rodomas lygis yra taikomas išleidimo metu. Prašinio spustelėkite, kad pritaikytumėte temas, dalelus ir traukite jausmas. Šis repo laikosi atskirojo nuo dsh-mokslo greičio.

## Įvairūs požymiai

- Įstatymas, spalva, dalelės ir išankstinio lygio atnaujinimas kartu traukdami; atliekamas tik paleisti, su atkūrimu, jei žestą panaikinama
- Kai Auto yra pasirinktas, traukimas yra tik dekoratyvinis ir niekada nepasiverčia modelio pateikta Autom; pasirenkant betono lygį atkurti rankinį valdymą
- 4 traukinio jautrumo (greitas/valgus/pilnas/plaukas), 3 spalvų gradientų, 4 dalelių formos ir 4 įpilkinami efektyvimai
- Įstengiama klaviatūra (šlaptai, "Home/End"); dešinio spustelėjimo nustatymas taikomas iš karto ir lieka dabartiniame kliente

## Greitas pradžia

DSH Darbų kompiuteris: nustatymus → Plugins → Įsidėti Plugin, įvesti `dsh-codex-effort-slider`, tada visiškai atsisakyti ir vėl atidaryti DSH.
Windows ZIP: ištraukite išleidimo ZIP į nuolatinį laptelį, paleiskite `install.cmd` ir tada atverti DSH.
CLI: `dsh plugin --profile tui add dsh-codex-effort-slider`; bandymai: `npm test` (nodas 22+).
Pažvalgykite skydiklį dešiniu klaviatūroje, taip pat galite spausdinti "Touch" arba "Shift+F10" su klaviatūros fokusu.

## Reikalavimas

DeepSeek Harness (desktop arba kitas profilis) su modeliu, kuris palaiko mąstymo pastangas; Node.js 22+ plėtrai.

## Pastabos

- Visiškai nutraukti ir vėl atidaryti DSH po įrengimo; sleidinis langas pasirodo pagal modelius, kurie palaiko motyvavimo pastangas.
- Šis saugyklas yra Microqian2th/dsh-codex-effort-slider (MIT) "fork" / savarankiškas padalymas.

## Licencijos ir kreditai

[MIT](../../../LICENSE); į priekį išplaukiantis Microqian2th/dsh-codex-effort-slider taip pat yra MIT, žr. CONTRIBUTORS.md.

---

Daugiau informacijos, ekrano nuotraukų ir išsamios dokumentacijos galima rasti [Visas paprastesnis kinų kalbos skaitymas](../../../README.md)

