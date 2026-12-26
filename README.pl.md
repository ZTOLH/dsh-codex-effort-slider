[简体中文](README.md) · [English](README.en.md) · [한국어](README.ko.md) · [日本語](README.ja.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Português](README.pt.md) · [Italiano](README.it.md) · [हिन्दी](README.hi.md) · [বাংলা](README.bn.md) · [Bahasa Indonesia](README.id.md) · [اردو](README.ur.md) · [Nigerian Pidgin](README.pcm.md) · [مصرى](README.ar.md) · [मराठी](README.mr.md) · [Tiếng Việt](README.vi.md) · [తెలుగు](README.te.md) · [Kiswahili](README.sw.md) · [Hausa](README.ha.md) · [Türkçe](README.tr.md) · [لہندا پنجابی](README.pa.md) · [தமிழ்](README.ta.md) · [粵語](README.yue.md) · [吳語](README.wuu.md) · [فارسی (ایران)](README.fa.md) · [ไทย](README.th.md) · [ગુજરાતી](README.gu.md) · [ಕನ್ನಡ](README.kn.md) · [Nederlands](README.nl.md) · **Polski** · [Українська](README.uk.md) · [Čeština](README.cs.md) · [Svenska](README.sv.md) · [Dansk](README.da.md) · [Suomi](README.fi.md) · [Norsk bokmål](README.nb.md) · [Ελληνικά](README.el.md) · [עברית](README.he.md) · [Română](README.ro.md) · [Magyar](README.hu.md) · [Български](README.bg.md) · [Bahasa Melayu](README.ms.md) · [Filipino](README.tl.md) · [မြန်မာဘာသာ](README.my.md) · [ភាសាខ្មែរ](README.km.md) · [नेपाली](README.ne.md) · [മലയാളം](README.ml.md) · [Azərbaycan](README.az.md) · [Oʻzbekcha](README.uz.md) · [繁體中文](README.zh-TW.md)

# Suwak poziomu rozumowania DSH (styl Codex, samodzielny)

Dodaje suwak poziomu rozumowania w stylu Codex do menu modeli DeepSeek Harness. Kolory, pył gwiazdowy i podglądany poziom podążają za pokrętłem podczas przeciągania, a po zwolnieniu stosowany jest tylko pokazany poziom. Prawy przycisk myszy pozwala dostosować motywy, cząsteczki i odczucie przeciągania. To repozytorium zawiera samodzielny podział z dsh-think-speed.

## Główne funkcje

- Pozycja, kolory, cząsteczki i poziom podglądu aktualizują się razem podczas przeciągania; zatwierdzenie dopiero po zwolnieniu, z wycofaniem przy anulowaniu gestu
- Gdy wybrano Auto, przeciąganie jest wyłącznie dekoracyjne i nigdy nie nadpisuje Auto dostarczonego przez model; wybór konkretnego poziomu przywraca sterowanie ręczne
- 4 odczucia przeciągania (szybkie/czyste/pełne/gładkie przyciąganie), gradienty 3-kolorowe, 4 kształty cząsteczek i 4 nakładalne efekty
- Dostępność klawiatury (strzałki, Home/End); ustawienia prawym przyciskiem działają natychmiast i są zapisywane w bieżącym kliencie

## Szybki start

DSH Desktop: Ustawienia → Wtyczki → Dodaj wtyczkę, wpisz `dsh-codex-effort-slider`, następnie całkowicie zamknij i otwórz DSH ponownie.
Windows ZIP: rozpakuj ZIP z wydania do stałego folderu, uruchom `install.cmd`, a potem otwórz DSH ponownie.
CLI: `dsh plugin --profile tui add dsh-codex-effort-slider`; testy: `npm test` (Node 22+).
Kliknij prawym przyciskiem suwak, aby otworzyć ustawienia; na dotyku długie przytrzymanie lub Shift+F10 przy fokusie klawiatury również działa.

## Wymagania systemowe

DeepSeek Harness (Desktop lub inny profil) z modelem obsługującym poziomy rozumowania; Node.js 22+ do rozwoju.

## Uwagi

- Po instalacji całkowicie zamknij i otwórz DSH ponownie; suwak pojawi się przy modelach obsługujących poziom rozumowania.
- To repozytorium jest forkiem / samodzielnym podziałem Microqian2th/dsh-codex-effort-slider (MIT).

## Licencja i autorstwo

[MIT](LICENSE); upstream Microqian2th/dsh-codex-effort-slider również MIT, zob. CONTRIBUTORS.md.

---

Szczegóły, zrzuty ekranu i uwagi techniczne znajdziesz w [Pełna dokumentacja po chińsku](README.md)

