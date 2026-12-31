[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# DSH põhjustatud arvutamise võimekuse sissejuhtum (Codexi tüüpiline täitmine)

Lisab Codexi tüüpilise arvutamise võimekuse sissejuhtum DeepSeek Harnessi mõõtmete menüüs. Värvused, tundlikud ja nähtav level järgivad külma kui liigutad, ning ainult nähtav level on rakendatud väljastamisel. Kliki parem külma, et kohandada teemaid, partikule ja liikumise tundlikkust. See repo sisaldab täisvõimekust dsh-think-speed-stiilist.

## Eesmärgid

- Asukoht, värv, partiklid ja nähtav level uuenduvad ühendatud viimel; kui liigutatakse, on see kohustuslikult kohandatud, kui liikumise käsk on tühistatud, toimub tagasivõtmine.
- Kui valitakse "Auto", siis liikumine on ainult dekoratiivne ja ei ületa modeli eelnevalt esitatud Auto; konkreetse leveli valiku kaudu tagasi saab manuaalset kontrolli.
- 4 liikumise tundlikkust (kiire, tühjus, täielik, lõhutav), 3 värvivahelus, 4 partikli vorm ja 4 kogu effekti
- Käsi kättesaadav (pildid, Home/End); parem külma seadete rakendamine toimub hetkel ja säilitab praeguse klienti.

## Kiire algus

DSH Desktop: Seaded → Pluginid → Lisada plugin, sisesta `dsh-codex-effort-slider`, siis täielikult sulge ja ava DSH uuesti.
Windows ZIP: väljastatud ZIP-t kohandatakse kohaliku kataloogi, käivita `install.cmd`, siis ava DSH uuesti.
Kliendil: `dsh plugin --profile tui add dsh-codex-effort-slider`; testid: `npm test` (Node 22+).
Kliki kursori sõltuvate seadete slideri; pikas vahetuses kõvasti või Shift+F10 klaviatuuri fookusiga toimib ka.

## Nõuded

DeepSeek Harness (põhivärvus või teine profiil), millel on toetust toetavate mõjudega; Node.js 22+ arendamiseks.

## Märkused

- Lõpeta täielikult DSH ja avada uuesti; slider ilmneb modelide hulgas, mis toetavad mõjusid.
- See repous on kohustuslik / tõhus põhjendus Microqian2th/dsh-codex-effort-slider (MIT).

## Litsents ja krediidid

[MIT](../../../LICENSE); üleminekuv Microqian2th/dsh-codex-effort-slider on ka MIT, vaata CONTRIBUTORS.md.

---

Täiendava teabe, ekraanilõpe ja täieliku dokumentaatsiooni saamiseks [Kinnakeelne lihtsustatud lugemine](../../../README.md)

