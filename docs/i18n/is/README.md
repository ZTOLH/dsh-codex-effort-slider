[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# DSH rökstuðningur Effort Slider (Codex-stíll sjálfstæður)

Bætir Codex-stíl rökhugsun áreynslu sveifara í DeepSeek Harness líkan valmynd. Litir, stjörnustykki og forskoðað stig fylgja hnappinn þegar þú dregur, og aðeins sýnt stig er beitt við lausn. Hægri smelltu til að sérsníða þemu, deildir og draga tilfinning. Þetta repo heldur sjálfstæðan skiptingu frá dsh-think-hraði.

## Líkleikar

- Staða, litur, deildir og forskoðunar stig uppfærsla saman meðan draga; aðeins skuldbundið á losun, með afturhaldi ef aðgerð er aflýst
- Þegar Auto er valið, draga er dekorative aðeins og aldrei yfirskrifar fyrirmynd-framlagður Auto; að velja steypu stigi endurreisnar handvirka stjórn
- 4 draga finnst (hraður / hreinn / fullur / slétt snapp), 3 lit gradients, 4 hluta lögun og 4 stackable áhrif
- Táknborð aðgengilegt (pylsur, Home/End); hægri smellinn stillingar eru beittar strax og halda áfram í núverandi viðskiptavinur

## Hraða byrjun

DSH skjáborð: Stillingar → Plugins → Bæta við Plugin, sláðu inn `dsh-codex-effort-slider`, þá alveg hætta og opna aftur DSH.
Windows ZIP: Útdráttur ZIP útgáfunnar í varanlega möppu, keyra `install.cmd` og opna síðan DSH aftur.
CLI: `dsh plugin --profile tui add dsh-codex-effort-slider`; prófanir: `npm test` (núður 22+).
Hægri smellið á skyndimanninn fyrir stillingar; langþrýsti á snertingu eða Shift+F10 með áherslu á lyklaborðið virkar einnig.

## Þörf

DeepSeek Harness (Desktop eða annað prófíl) með líkan sem styður rökhugsun; Node.js 22+ til þróunar.

## Viðskiptablaði

- Algerlega hætta og opna DSH eftir uppsetningu; sveifillinn birtist undir fyrirmyndum sem styðja rökhugsun áreynslu.
- Þetta geymsla er gaffli / sjálfstæður skipting af Microqian2th/dsh-codex-effort-slider (MIT).

## Leyfingar og lán

[MIT](../../../LICENSE); upp á móti Microqian2th/dsh-codex-effort-slider er einnig MIT, sjá CONTRIBUTORS.md.

---

Til að fá nánari upplýsingar, skjáskot og fullri heimildir sjá [Fullur einfaldur kínverski README](../../../README.md)

