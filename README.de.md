[简体中文](README.md) · [English](README.en.md) · [한국어](README.ko.md) · [日本語](README.ja.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Français](README.fr.md) · **Deutsch** · [Português](README.pt.md) · [Italiano](README.it.md) · [हिन्दी](README.hi.md) · [বাংলা](README.bn.md) · [Bahasa Indonesia](README.id.md) · [اردو](README.ur.md) · [Nigerian Pidgin](README.pcm.md) · [مصرى](README.ar.md) · [मराठी](README.mr.md) · [Tiếng Việt](README.vi.md) · [తెలుగు](README.te.md) · [Kiswahili](README.sw.md) · [Hausa](README.ha.md) · [Türkçe](README.tr.md) · [لہندا پنجابی](README.pa.md) · [தமிழ்](README.ta.md) · [粵語](README.yue.md) · [吳語](README.wuu.md) · [فارسی (ایران)](README.fa.md) · [ไทย](README.th.md) · [ગુજરાતી](README.gu.md) · [ಕನ್ನಡ](README.kn.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Українська](README.uk.md) · [Čeština](README.cs.md) · [Svenska](README.sv.md) · [Dansk](README.da.md) · [Suomi](README.fi.md) · [Norsk bokmål](README.nb.md) · [Ελληνικά](README.el.md) · [עברית](README.he.md) · [Română](README.ro.md) · [Magyar](README.hu.md) · [Български](README.bg.md) · [Bahasa Melayu](README.ms.md) · [Filipino](README.tl.md) · [မြန်မာဘာသာ](README.my.md) · [ភាសាខ្មែរ](README.km.md) · [नेपाली](README.ne.md) · [മലയാളം](README.ml.md) · [Azərbaycan](README.az.md) · [Oʻzbekcha](README.uz.md) · [繁體中文](README.zh-TW.md)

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

[MIT](LICENSE); Upstream Microqian2th/dsh-codex-effort-slider ist ebenfalls MIT, siehe CONTRIBUTORS.md.

---

Alle Details, Screenshots und technische Hinweise finden Sie in [Vollständige chinesische Dokumentation](README.md)
