[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# Posuvník míry uvažování DSH (styl Codex, samostatná verze)

Přidává posuvník míry uvažování ve stylu Codex do nabídky modelů DeepSeek Harness. Barvy, jiskry a náhledovaná úroveň se při tažení pohybují spolu s knoflíkem a po uvolnění se použije pouze zobrazená úroveň. Kliknutím pravým tlačítkem přizpůsobíte motivy, částice a citlivost tažení. Tento repozitář obsahuje samostatné oddělení z dsh-think-speed.

## Hlavní funkce

- Pozice, barvy, částice a náhledová úroveň se aktualizují společně při tažení; potvrzení až po uvolnění, s vrácením při zrušeném gestu
- Je-li zvoleno Auto, tažení je pouze dekorativní a nikdy nepřepíše Auto od modelu; výběr konkrétní úrovně obnoví ruční ovládání
- 4 režimy tažení (rychlý/čistý/plný/jemné zaskočení), 3barevné přechody, 4 tvary částic a 4 skládatelné efekty
- Ovládání klávesnicí (šipky, Home/End); nastavení pravým tlačítkem funguje okamžitě a ukládá se v aktuálním klientovi

## Rychlý start

DSH Desktop: Nastavení → Pluginy → Přidat plugin, zadejte `dsh-codex-effort-slider`, poté DSH úplně ukončete a znovu otevřete.
Windows ZIP: rozbalte ZIP z vydání do trvalé složky, spusťte `install.cmd` a znovu otevřete DSH.
CLI: `dsh plugin --profile tui add dsh-codex-effort-slider`; testy: `npm test` (Node 22+).
Klikněte pravým tlačítkem na posuvník pro nastavení; na dotykové obrazovce dlouhé podržení nebo Shift+F10 s fokusem klávesnice rovněž funguje.

## Systémové požadavky

DeepSeek Harness (Desktop nebo jiný profil) s modelem podporujícím míru uvažování; Node.js 22+ pro vývoj.

## Poznámky

- Po instalaci DSH úplně ukončete a znovu otevřete; posuvník se zobrazí u modelů s podporou míry uvažování.
- Tento repozitář je fork / samostatné oddělení Microqian2th/dsh-codex-effort-slider (MIT).

## Licence a poděkování

[MIT](../../../LICENSE); upstream Microqian2th/dsh-codex-effort-slider je rovněž MIT, viz CONTRIBUTORS.md.

---

Podrobnosti, snímky obrazovky a technické poznámky najdete v [Úplná čínská dokumentace](../../../README.md)

