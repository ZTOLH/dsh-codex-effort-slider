[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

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

[MIT](../../../LICENSE); upstream Microqian2th/dsh-codex-effort-slider również MIT, zob. CONTRIBUTORS.md.

---

Szczegóły, zrzuty ekranu i uwagi techniczne znajdziesz w [Pełna dokumentacja po chińsku](../../../README.md)

