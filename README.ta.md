[简体中文](README.md) · [English](README.en.md) · [한국어](README.ko.md) · [日本語](README.ja.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Português](README.pt.md) · [Italiano](README.it.md) · [हिन्दी](README.hi.md) · [বাংলা](README.bn.md) · [Bahasa Indonesia](README.id.md) · [اردو](README.ur.md) · [Nigerian Pidgin](README.pcm.md) · [مصرى](README.ar.md) · [मराठी](README.mr.md) · [Tiếng Việt](README.vi.md) · [తెలుగు](README.te.md) · [Kiswahili](README.sw.md) · [Hausa](README.ha.md) · [Türkçe](README.tr.md) · [لہندا پنجابی](README.pa.md) · **தமிழ்** · [粵語](README.yue.md) · [吳語](README.wuu.md) · [فارسی (ایران)](README.fa.md) · [ไทย](README.th.md) · [ગુજરાતી](README.gu.md) · [ಕನ್ನಡ](README.kn.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Українська](README.uk.md) · [Čeština](README.cs.md) · [Svenska](README.sv.md) · [Dansk](README.da.md) · [Suomi](README.fi.md) · [Norsk bokmål](README.nb.md) · [Ελληνικά](README.el.md) · [עברית](README.he.md) · [Română](README.ro.md) · [Magyar](README.hu.md) · [Български](README.bg.md) · [Bahasa Melayu](README.ms.md) · [Filipino](README.tl.md) · [မြန်မာဘာသာ](README.my.md) · [ភាសាខ្មែរ](README.km.md) · [नेपाली](README.ne.md) · [മലയാളം](README.ml.md) · [Azərbaycan](README.az.md) · [Oʻzbekcha](README.uz.md) · [繁體中文](README.zh-TW.md)

# DSH Reasoning Effort Slider (Codex பாணி தனிப்பட்ட பதிப்பு)

DeepSeek Harness மாதிரி பட்டியலில் Codex பாணி reasoning effort சாய்வுத்தண்டைச் சேர்க்கிறது. இழுக்கும்போது நிறங்கள், நட்சத்திரத் தூசி மற்றும் முன்னோட்ட நிலை குமிழியைப் பின்பற்றும்; விடும்போது காட்டப்பட்ட நிலை மட்டுமே பயன்படுத்தப்படும். தீம், துகள்கள், இழுக்கும் உணர்வை மாற்ற வலது கிளிக் செய்யவும். dsh-think-speed-லிருந்து பிரிக்கப்பட்ட தனிப்பட்ட பகுதி.

## முக்கிய அம்சங்கள்

- இழுக்கும்போது நிலை, நிறம், துகள்கள், முன்னோட்ட நிலை ஒன்றாகப் புதுப்பிக்கப்படும்; விடும்போதே உறுதி, செயல் ரத்தானால் திரும்புதல்
- Auto தேர்ந்தெடுக்கப்பட்டால் இழுப்பு அலங்காரம் மட்டுமே, மாதிரி வழங்கும் Auto-வை ஒருபோதும் மேலெழுதாது; குறிப்பிட்ட நிலை தேர்ந்தால் கைமுறை கட்டுப்பாடு திரும்பும்
- 4 இழுக்கும் உணர்வுகள் (fast/clean/full/smooth snap), 3-நிற சாய்வு, 4 துகள் வடிவங்கள், 4 அடுக்கக்கூடிய விளைவுகள்
- விசைப்பலகை அணுகல் (அம்புகள், Home/End); வலது கிளிக் அமைப்புகள் உடனே பயன்பட்டு தற்போதைய வாடிக்கையாளரில் சேமிக்கப்படும்

## விரைவுத் தொடக்கம்

DSH Desktop: Settings → Plugins → Add Plugin-இல் `dsh-codex-effort-slider` உள்ளிட்டு, DSH-ஐ முழுமையாக மூடி மீண்டும் திறக்கவும்.
Windows ZIP: வெளியீட்டு ZIP-ஐ நிரந்தர கோப்புறையில் பிரித்து `install.cmd` இயக்கி DSH-ஐத் திறக்கவும்.
CLI: `dsh plugin --profile tui add dsh-codex-effort-slider`; சோதனை: `npm test` (Node 22+).
அமைப்புகளுக்கு சாய்வுத்தண்டில் வலது கிளிக்; தொடுதிரையில் நீண்ட அழுத்தம் அல்லது விசைப்பலகை கவனத்தில் Shift+F10-உம் செயல்படும்.

## கணினி தேவைகள்

reasoning efforts ஆதரிக்கும் மாதிரியுடன் DeepSeek Harness (Desktop அல்லது பிற சுயவிவரம்); உருவாக்கத்திற்கு Node.js 22+.

## குறிப்புகள்

- நிறுவலுக்குப் பிறகு DSH-ஐ முழுமையாக மூடி மீண்டும் திறக்கவும்; reasoning effort ஆதரிக்கும் மாதிரிகளின் கீழ் சாய்வுத்தண்டு தோன்றும்.
- இந்தக் களஞ்சியம் Microqian2th/dsh-codex-effort-slider (MIT)-இன் கிளை / தனிப் பிரிவு.

## உரிமம் & நன்றி

[MIT](LICENSE); மேல்நிலை Microqian2th/dsh-codex-effort-slider-உம் MIT, காண்க CONTRIBUTORS.md.

---

முழு விவரங்கள், திரைச் சித்திரங்கள் மற்றும் தொழில்நுட்ப குறிப்புகளுக்கு பார்க்கவும் [முழு சீன ஆவணம்](README.md)

