[简体中文](README.md) · [English](README.en.md) · [한국어](README.ko.md) · [日本語](README.ja.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Português](README.pt.md) · [Italiano](README.it.md) · [हिन्दी](README.hi.md) · [বাংলা](README.bn.md) · [Bahasa Indonesia](README.id.md) · [اردو](README.ur.md) · [Nigerian Pidgin](README.pcm.md) · [مصرى](README.ar.md) · [मराठी](README.mr.md) · [Tiếng Việt](README.vi.md) · [తెలుగు](README.te.md) · [Kiswahili](README.sw.md) · [Hausa](README.ha.md) · [Türkçe](README.tr.md) · [لہندا پنجابی](README.pa.md) · [தமிழ்](README.ta.md) · [粵語](README.yue.md) · [吳語](README.wuu.md) · [فارسی (ایران)](README.fa.md) · [ไทย](README.th.md) · [ગુજરાતી](README.gu.md) · [ಕನ್ನಡ](README.kn.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Українська](README.uk.md) · [Čeština](README.cs.md) · [Svenska](README.sv.md) · [Dansk](README.da.md) · [Suomi](README.fi.md) · [Norsk bokmål](README.nb.md) · **Ελληνικά** · [עברית](README.he.md) · [Română](README.ro.md) · [Magyar](README.hu.md) · [Български](README.bg.md) · [Bahasa Melayu](README.ms.md) · [Filipino](README.tl.md) · [မြန်မာဘာသာ](README.my.md) · [ភាសាខ្មែរ](README.km.md) · [नेपाली](README.ne.md) · [മലയാളം](README.ml.md) · [Azərbaycan](README.az.md) · [Oʻzbekcha](README.uz.md) · [繁體中文](README.zh-TW.md)

# Ρυθμιστής έντασης συλλογισμού DSH (στυλ Codex, αυτόνομος)

Προσθέτει έναν ρυθμιστή έντασης συλλογισμού στυλ Codex στο μενού μοντέλων του DeepSeek Harness. Τα χρώματα, η σκόνη άστρων και το προεπισκοπούμενο επίπεδο ακολουθούν το κουμπί κατά τη σύρση, και στο άφημα εφαρμόζεται μόνο το εμφανιζόμενο επίπεδο. Δεξί κλικ για θέματα, σωματίδια και αίσθηση σύρσης. Αυτό το repo περιέχει την αυτόνομη απόσχιση από το dsh-think-speed.

## Κύρια χαρακτηριστικά

- Θέση, χρώματα, σωματίδια και προεπισκοπούμενο επίπεδο ενημερώνονται μαζί κατά τη σύρση· επιβεβαίωση μόνο στο άφημα, με επαναφορά αν ακυρωθεί η κίνηση
- Όταν επιλεγεί Auto, η σύρση είναι διακοσμητική και δεν παρακάμπτει ποτέ το Auto του μοντέλου· η επιλογή συγκεκριμένου επιπέδου επαναφέρει τη χειροκίνητη ρύθμιση
- 4 αισθήσεις σύρσης (γρήγορο/καθαρό/πλήρες/μαλακό snap), 3χρωματικές διαβαθμίσεις, 4 σχήματα σωματιδίων και 4 στοιβαζόμενα εφέ
- Προσβάσιμο με πληκτρολόγιο (βέλη, Home/End)· οι ρυθμίσεις δεξιού κλικ εφαρμόζονται άμεσα και αποθηκεύονται στον τρέχοντα πελάτη

## Γρήγορη εκκίνηση

DSH Desktop: Ρυθμίσεις → Plugins → Προσθήκη plugin, πληκτρολογήστε `dsh-codex-effort-slider`, στη συνέχεια κλείστε εντελώς το DSH και ξανοίξτε.
Windows ZIP: αποσυμπιέστε το release ZIP σε μόνιμο φάκελο, εκτελέστε `install.cmd` και ξανοίξτε το DSH.
CLI: `dsh plugin --profile tui add dsh-codex-effort-slider`· δοκιμές: `npm test` (Node 22+).
Δεξί κλικ στον ρυθμιστή για ρυθμίσεις· σε οθόνη αφής λειτουργεί και το παρατεταμένο πάτημα ή Shift+F10 με εστίαση πληκτρολογίου.

## Απαιτήσεις συστήματος

DeepSeek Harness (Desktop ή άλλο προφίλ) με μοντέλο που υποστηρίζει ένταση συλλογισμού· Node.js 22+ για ανάπτυξη.

## Σημειώσεις

- Μετά την εγκατάσταση κλείστε εντελώς το DSH και ξανοίξτε· ο ρυθμιστής εμφανίζεται στα μοντέλα με υποστήριξη έντασης συλλογισμού.
- Αυτό το repo είναι fork / αυτόνομη απόσχιση του Microqian2th/dsh-codex-effort-slider (MIT).

## Άδεια και ευχαριστίες

[MIT](LICENSE)· το upstream Microqian2th/dsh-codex-effort-slider είναι επίσης MIT, δείτε CONTRIBUTORS.md.

---

Για όλες τις λεπτομέρειες, στιγμιότυπα και τεχνικές σημειώσεις, δείτε [Πλήρης τεκμηρίωση στα κινεζικά](README.md)

