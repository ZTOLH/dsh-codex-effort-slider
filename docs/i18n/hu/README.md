[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# DSH Érvelési erőfeszítés-csúszka (Codex-stílus, önálló)

Codex-stílusú érvelési erőfeszítés-csúszkát ad a DeepSeek Harness modellmenüjéhez. A színek, a csillagpor és az előnézeti szint a húzás közben követik a gombot, és elengedéskor csak a megjelenített szint alkalmazódik. Jobb kattintással testreszabhatók a témák, részecskék és a húzás érzete. Ez a tároló a dsh-think-speed önálló különválasztása.

## Fő funkciók

- Pozíció, színek, részecskék és előnézeti szint együtt frissülnek húzás közben; csak elengedéskor rögzít, megszakított kézmozdulatnál visszaállít
- Auto választásakor a húzás csak dekoratív, és soha nem írja felül a modell Auto-ját; konkrét szint választása visszaállítja a kézi vezérlést
- 4 húzási érzet (gyors/tiszta/teljes/lágy bekapcsolás), 3színű átmenetek, 4 részecskeforma és 4 egymásra rakható effekt
- Billentyűzettel is elérhető (nyilak, Home/End); a jobb kattintásos beállítások azonnal érvénybe lépnek és megmaradnak az aktuális kliensben

## Gyors indítás

DSH Desktop: Beállítások → Bővítmények → Bővítmény hozzáadása, írja be: `dsh-codex-effort-slider`, majd teljesen lépjen ki a DSH-ból és nyissa meg újra.
Windows ZIP: csomagolja ki a kiadási ZIP-et állandó mappába, futtassa az `install.cmd` fájlt, majd nyissa meg újra a DSH-t.
CLI: `dsh plugin --profile tui add dsh-codex-effort-slider`; tesztek: `npm test` (Node 22+).
Jobb kattintás a csúszkán a beállításokhoz; érintőképernyőn hosszú nyomás, illetve billentyűzetfókussal a Shift+F10 is működik.

## Rendszerkövetelmények

DeepSeek Harness (Desktop vagy más profil) érvelési erőfeszítést támogató modellel; Node.js 22+ a fejlesztéshez.

## Megjegyzések

- Telepítés után teljesen lépjen ki a DSH-ból és nyissa meg újra; a csúszka az érvelési erőfeszítést támogató modellek alatt jelenik meg.
- Ez a tároló a Microqian2th/dsh-codex-effort-slider (MIT) forkja / önálló különválasztása.

## Licenc és köszönetnyilvánítás

[MIT](../../../LICENSE); a upstream Microqian2th/dsh-codex-effort-slider szintén MIT, lásd CONTRIBUTORS.md.

---

A részletekért, képernyőképekért és műszaki megjegyzésekért lásd [Teljes kínai dokumentáció](../../../README.md)

