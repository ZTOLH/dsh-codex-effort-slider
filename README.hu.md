[简体中文](README.md) · [English](README.en.md) · [한국어](README.ko.md) · [日本語](README.ja.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Português](README.pt.md) · [Italiano](README.it.md) · [हिन्दी](README.hi.md) · [বাংলা](README.bn.md) · [Bahasa Indonesia](README.id.md) · [اردو](README.ur.md) · [Nigerian Pidgin](README.pcm.md) · [مصرى](README.ar.md) · [मराठी](README.mr.md) · [Tiếng Việt](README.vi.md) · [తెలుగు](README.te.md) · [Kiswahili](README.sw.md) · [Hausa](README.ha.md) · [Türkçe](README.tr.md) · [لہندا پنجابی](README.pa.md) · [தமிழ்](README.ta.md) · [粵語](README.yue.md) · [吳語](README.wuu.md) · [فارسی (ایران)](README.fa.md) · [ไทย](README.th.md) · [ગુજરાતી](README.gu.md) · [ಕನ್ನಡ](README.kn.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Українська](README.uk.md) · [Čeština](README.cs.md) · [Svenska](README.sv.md) · [Dansk](README.da.md) · [Suomi](README.fi.md) · [Norsk bokmål](README.nb.md) · [Ελληνικά](README.el.md) · [עברית](README.he.md) · [Română](README.ro.md) · **Magyar** · [Български](README.bg.md) · [Bahasa Melayu](README.ms.md) · [Filipino](README.tl.md) · [မြန်မာဘာသာ](README.my.md) · [ភាសាខ្មែរ](README.km.md) · [नेपाली](README.ne.md) · [മലയാളം](README.ml.md) · [Azərbaycan](README.az.md) · [Oʻzbekcha](README.uz.md) · [繁體中文](README.zh-TW.md)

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

[MIT](LICENSE); a upstream Microqian2th/dsh-codex-effort-slider szintén MIT, lásd CONTRIBUTORS.md.

---

A részletekért, képernyőképekért és műszaki megjegyzésekért lásd [Teljes kínai dokumentáció](README.md)

