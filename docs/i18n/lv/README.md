[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# DSH Reasoning Effort Slider (Codex stila atsevišķs)

DeepSeek Harness modeļa izvēlnē tiek pievienots Codex stila argumentācijas sliders. Spēles, zvaigžņu putekļi un iepriekš redzamais līmenis seko kustībai, kad jūs vilkāt, un tikai parādītais līmenis tiek piemērots izlaišanas laikā. Ar labāko ekrāna klavieru klikšķiniet, lai pielāgotu temas, daļiņas un vilkšanas sajūtu. Šis repo saglabā neatkarīgo sadalījumu no dsh-think-speed.

## Īpaši

- Pozīcija, krāsa, daļiņas un priekšroku līmenis tiek atjaunināti kopā, vilcinot; tas tiek veikts tikai pēc atlaišanas, ar atgriešanos atpakaļ, ja žests ir atsaukts
- Kad ir izvēlēta Auto, vilkšana ir tikai dekoratīva un nekad neietekmē modeļa sniegto Auto; konkrēta līmeņa izvēle atjaunina manuālo kontroli
- 4 slodzes sajūta (sāciet ātri, tīri, pilni un lēti), 3 krāsu gradienti, 4 daļiņu formas un 4 uzstājamie efekti
- Klaviatūras pieejamība (stūres, Sākums/Beigums); ar labāko ekrāna klikšķa iestatījumi tiek piemēroti uzreiz un saglabājas pašreizējā klientā

## Spiediet ātri

DSH Desktop: Settings → Plugins → Add Plugin, ievadiet `dsh-codex-effort-slider`, pēc tam pilnībā izslēgties un atvērt DSH.
Windows ZIP: izvilkt atlaišanas ZIP uz pastāvīgu mapē, iesākt `install.cmd`, tad atvērt DSH.
CLI: `dsh plugin --profile tui add dsh-codex-effort-slider`; testi: `npm test` (nods 22+).
Ar labāko ekrāna klaviatūru klikšķiniet uz slaideri, lai iegūtu iestatījumus. Tas ir iespējams arī ar ilgām nospiedumiem uz piestiprinājuma vai Shift+F10 ar klaviatūras fokusu.

## Prasības

DeepSeek Harness (Desktop vai cits profils) ar modeli, kas atbalsta sapratnes centienus; Node.js 22+ attīstībai.

## Piezīmes

- Pilnīgi izslēgt un atvērt DSH pēc uzstādīšanas; slaiders parādās zem modeļiem, kas atbalsta sapratnes centienus.
- Šis repozitorijs ir Microqian2th/dsh-codex-effort-slider (MIT) nodalījums.

## Licences & Kredīti

[MIT](../../../LICENSE); augšup Microqian2th/dsh-codex-effort-slider ir arī MIT, sk. CONTRIBUTORS.md.

---

Vairāk informācijas, ekrāna attēlus un pilnu dokumentāciju [Vispārējais vienkāršots ķīniešu skaitlis](../../../README.md)

