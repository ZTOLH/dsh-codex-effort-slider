[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · **Deutsch** · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# DSH-Regler für Denkaufwand (eigenständige Codex-Version)

Fügt dem Modellmenü von DeepSeek Harness einen Regler für den Denkaufwand im Codex-Stil hinzu. Beim Ziehen ändern sich Farben, Sternenstaub und Vorschau-Stufe gemeinsam; erst beim Loslassen wird die angezeigte Stufe übernommen. Rechtsklick für Farben, Partikel und Ziehgefühl. Eigenständig aus dsh-think-speed abgetrennt.

## Hauptfunktionen

- Position, Farbe, Partikel und Vorschau-Stufe synchron beim Ziehen; Commit erst beim Loslassen, Rollback bei Abbruch
- Bei Auto bleibt das Ziehen rein dekorativ und überschreibt kein modellseitiges Auto; Auswahl einer konkreten Stufe stellt manuelle Steuerung wieder her
- 4 Ziehgefühle, 3-Farben-Verläufe, 4 Partikelformen und 4 kombinierbare Effekte
- Tastaturbediensbar (Pfeiltasten, Home/End); Rechtsklick-Einstellungen wirken sofort und werden gespeichert

## Schnellstart

DSH Desktop: Einstellungen → Plugins → Plugin hinzufügen, `dsh-codex-effort-slider` eingeben, DSH vollständig beenden und neu starten.
Windows-ZIP: ZIP in einen dauerhaften Ordner entpacken, `install.cmd` ausführen und DSH neu starten.
CLI: `dsh plugin --profile tui add dsh-codex-effort-slider`; Tests: `npm test` (Node 22+).
Rechtsklick auf den Regler öffnet Einstellungen; auf Touch lang drücken, per Tastatur Shift+F10.

## Systemanforderungen

DeepSeek Harness mit einem Modell, das Denkaufwandsstufen unterstützt; Node.js 22+ zur Entwicklung.

## Hinweise

- Nach der Installation DSH vollständig neu starten; der Regler erscheint bei kompatiblen Modellen.
- Dieses Repository ist ein Fork / eigenständige Abspaltung von Microqian2th/dsh-codex-effort-slider (MIT).

## Lizenz und Nachweise

[MIT](../../../LICENSE); Upstream Microqian2th/dsh-codex-effort-slider ist ebenfalls MIT, siehe CONTRIBUTORS.md.

---

Alle Details, Screenshots und technische Hinweise finden Sie in [Vollständige chinesische Dokumentation](../../../README.md)
