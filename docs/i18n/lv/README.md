[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# DSH Reasoning Effort Slider (Codex stils standalone)

Pievienoja Kodeksa veida pamatojumu centienu pārskats DeepSeek Harness modeļa menu. Smalki, zvaigžņu putekļi un iepriekšējais līmenis seko uz spūku, kamēr jūs izsludināt, un tikai parādīts līmenis tiek piemērots atlaišanas brīdī. Parātais klikšķiniet, lai pielāgotos temas, daļiņas un izsludinātu sajūtu. Šis repo uztur neatkarīgu sadalījumu no dsh-mēsla ātruma.

## Īpaši

- Pievēršana, krāsa, daļiņas un priekšizrāde kopā atjaunina, kad tos izkrauj; tas ir veikts tikai pēc atlaišanas, ar atpakaļuzgriešanu, ja gesta tiek anulēta
- Ja Auto ir izvēlēts, sleipšana ir tikai dekorācija un nekad neatbilst modeļa sniegtajai Auto; konkrēta līmeņa izvēle atjaunina manuālo vadības sistēmu
- 4 izkraušanas sajūtas (lielo/smalzīgs/pilns/milds), 3 krāsas gradienti, 4 daļiņu formas un 4 uzglabājami efekti
- Klaviatūra pieejama (piekras, Home/End); palaišanas ar kreisējo klikšanu tiek piemēroti uzreiz un saglabājas pašreizējā klientā

## Spiediet ātri

DSH Desktop: Parādījumi → Plugins → Pievienojiet Plugin, ievietojiet `dsh-codex-effort-slider`, tad pilnībā pārtrauc un atvērt DSH.
Windows ZIP: izvadi izdošanas ZIP uz pastāvīgu mapju, vadīt `install.cmd` un tad atvērt DSH.
CLI: `dsh plugin --profile tui add dsh-codex-effort-slider`; testi: `npm test` (nods 22+).
Par iestatījumiem palikt pie leņķīņa ar kreisām klēpēm; tik ilgi stūres uz saspiesti vai Shift+F10 ar klaviaturas fokusu arī darbojas.

## Prasības

DeepSeek Harness (desktop vai cits profils) ar modeli, kas atbalsta domāšanas centienus; Node.js 22+ attīstībai.

## Piezīmes

- Pēc uzstādīšanas pilnībā pārtrauc un atvērt DSH; pārskats parādās modeļos, kas atbalsta domāšanas centienus.
- Šis uzglabāšanas centrs ir Microqian2th/dsh-codex-effort-slider (MIT) forks / standalone split.

## Licences & Kredīti

[MIT](../../../LICENSE); upstream Microqian2th/dsh-codex-effort-slider ir arī MIT, skatīt CONTRIBUTORS.md.

---

Vairāk informācijas, ekrāna attēlus un pilnu dokumentāciju [Vispārējais vienkāršots ķīniešu skaitlis](../../../README.md)

