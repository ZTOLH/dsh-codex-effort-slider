[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# DSH Reasoning Effort Slider (atsevišķs Codex stilam)

DeepSeek Harness modeļa izvēlnei pievieno Codex stila argumentācijas piepūles slīdni. Krāsas, zvaigžņu putekļi un priekšskatītais līmenis seko kloķim, velkot, un tikai parādītais līmenis tiek piemērots atlaišanas laikā. Ar peles labo pogu noklikšķiniet, lai pielāgotu motīvus, daļiņas un vilkšanas sajūtu. Šis repo satur savrupu sadalījumu no dsh-think-speed.

## Īpaši

- Pozīcija, krāsa, daļiņas un priekšskatījuma līmenis tiek atjaunināti kopā, velkot; tiek veikta tikai atbrīvošanas brīdī, ar atcelšanu, ja žests tiek atcelts
- Ja atlasīts Automātiski, vilkšana ir tikai dekoratīva un nekad neaizstāj modeļa nodrošināto automātisko; izvēloties betona līmeni, tiek atjaunota manuālā vadība
- 4 vilkšanas sajūtas (ātrs/tīrs/pilns/gluds), 3 krāsu gradienti, 4 daļiņu formas un 4 sakraujami efekti
- Pieejama tastatūra (bultiņas, Sākums/Beigas); ar peles labo pogu noklikšķiniet uz iestatījumiem, kas tiek piemēroti uzreiz un tiek saglabāti pašreizējā klientā

## Spiediet ātri

DSH darbvirsma: Iestatījumi → Spraudņi → Pievienot spraudni, ievadiet `dsh-codex-effort-slider`, pēc tam pilnībā aizveriet un atkārtoti atveriet DSH.
Windows ZIP: izņemiet izlaiduma ZIP failu pastāvīgā mapē, palaidiet `install.cmd` un pēc tam atkārtoti atveriet DSH.
CLI: `dsh plugin --profile tui add dsh-codex-effort-slider`; testi: `npm test` (Node 22+).
Ar peles labo pogu noklikšķiniet uz slīdņa iestatījumiem; darbojas arī ilgi nospiežot pieskārienu vai Shift+F10 ar tastatūras fokusu.

## Prasības

DeepSeek Harness (darbvirsma vai cits profils) ar modeli, kas atbalsta argumentācijas centienus; Node.js 22+ izstrādei.

## Piezīmes

- Pēc instalēšanas pilnībā aizveriet un atkārtoti atveriet DSH; slīdnis parādās zem modeļiem, kas atbalsta argumentācijas centienus.
- Šī repozitorija ir Microqian2th/dsh-codex-effort-slider (MIT) dakša/atsevišķs sadalījums.

## Licences & Kredīti

[MIT](../../../LICENSE); augšpus Microqian2th/dsh-codex-effort-slider ir arī MIT, skatiet CONTRIBUTORS.md.

---

Vairāk informācijas, ekrāna attēlus un pilnu dokumentāciju [Vispārējais vienkāršots ķīniešu skaitlis](../../../README.md)

