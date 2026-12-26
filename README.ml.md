[简体中文](README.md) · [English](README.en.md) · [한국어](README.ko.md) · [日本語](README.ja.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Português](README.pt.md) · [Italiano](README.it.md) · [हिन्दी](README.hi.md) · [বাংলা](README.bn.md) · [Bahasa Indonesia](README.id.md) · [اردو](README.ur.md) · [Nigerian Pidgin](README.pcm.md) · [مصرى](README.ar.md) · [मराठी](README.mr.md) · [Tiếng Việt](README.vi.md) · [తెలుగు](README.te.md) · [Kiswahili](README.sw.md) · [Hausa](README.ha.md) · [Türkçe](README.tr.md) · [لہندا پنجابی](README.pa.md) · [தமிழ்](README.ta.md) · [粵語](README.yue.md) · [吳語](README.wuu.md) · [فارسی (ایران)](README.fa.md) · [ไทย](README.th.md) · [ગુજરાતી](README.gu.md) · [ಕನ್ನಡ](README.kn.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Українська](README.uk.md) · [Čeština](README.cs.md) · [Svenska](README.sv.md) · [Dansk](README.da.md) · [Suomi](README.fi.md) · [Norsk bokmål](README.nb.md) · [Ελληνικά](README.el.md) · [עברית](README.he.md) · [Română](README.ro.md) · [Magyar](README.hu.md) · [Български](README.bg.md) · [Bahasa Melayu](README.ms.md) · [Filipino](README.tl.md) · [မြန်မာဘာသာ](README.my.md) · [ភាសាខ្មែរ](README.km.md) · [नेपाली](README.ne.md) · **മലയാളം** · [Azərbaycan](README.az.md) · [Oʻzbekcha](README.uz.md) · [繁體中文](README.zh-TW.md)

# DSH ചിന്താ ശ്രമ സ്ലൈഡർ (Codex ശൈലി, സ്വതന്ത്രം)

DeepSeek Harness-ന്റെ മോഡൽ മെനുവിൽ Codex ശൈലിയിലുള്ള ചിന്താ ശ്രമ സ്ലൈഡർ ചേർക്കുന്നു. വലിക്കുമ്പോൾ നിറങ്ങൾ, നക്ഷത്രപ്പൊടി, പ്രിവ്യൂ നില എന്നിവ നോബിനെ.p്പിന്തുടരുന്നു, വിടുമ്പോൾ കാണിക്കുന്ന നില മാത്രം പ്രയോഗിക്കുന്നു. വലത് ക്ലിക്ക് ഉപയോഗിച്ച് തീം, കണികകൾ, വലിക്കുന്ന അനുഭവം എന്നിവ ഇഷ്ടാനുസൃതമാക്കാം. dsh-think-speed-ൽ നിന്ന് വേർതിരിച്ച സ്വതന്ത്ര ഭാഗമാണ് ഈ റിപ്പോ.

## പ്രധാന സവിശേഷതകൾ

- വലിക്കുമ്പോൾ സ്ഥാനം, നിറങ്ങൾ, കണികകൾ, പ്രിവ്യൂ നില എന്നിവ ഒരുമിച്ച് പുതുക്കുന്നു; വിടുമ്പോൾ മാത്രം സ്ഥിരീകരിക്കുകയും ആംഗ്യം റദ്ദാക്കിയാൽ തിരിച്ചെടുക്കുകയും ചെയ്യുന്നു
- Auto തിരഞ്ഞെടുത്തിരിക്കുമ്പോൾ വലിക്കൽ അലങ്കാരം മാത്രമാണ്, മോഡലിന്റെ Auto ഒരിക്കലും മറികടക്കുന്നില്ല; കൃത്യമായ നില തിരഞ്ഞെടുത്താൽ മാനുവൽ നിയന്ത്രണം തിരിച്ചെടുക്കുന്നു
- 4 വലിക്കൽ അനുഭവങ്ങൾ (വേഗം/വൃത്തി/പൂർണ്ണം/മൃദു snap), 3-നിറ ഗ്രേഡിയന്റുകൾ, 4 കണികാ രൂപങ്ങൾ, 4 അടുക്കാവുന്ന ഇഫക്റ്റുകൾ
- കീബോർഡ് ആക്സസിബിൾ (അമ്പുകൾ, Home/End); വലത് ക്ലിക്ക് ക്രമീകരണങ്ങൾ ഉടനടി പ്രയോഗിക്കുകയും നിലവിലെ ക്ലയന്റിൽ സംരക്ഷിക്കുകയും ചെയ്യുന്നു

## വേഗത്തിലുള്ള തുടക്കം

DSH Desktop: Settings → Plugins → Add Plugin-ൽ `dsh-codex-effort-slider` നൽകി DSH പൂർണ്ണമായി അടച്ച് വീണ്ടും തുറക്കുക.
Windows ZIP: റിലീസ് ZIP ഒരു സ്ഥിര ഫോൾഡറിൽ എക്സ്ട്രാക്റ്റ് ചെയ്ത് `install.cmd` പ്രവർത്തിപ്പിച്ച് DSH വീണ്ടും തുറക്കുക.
CLI: `dsh plugin --profile tui add dsh-codex-effort-slider`; പരിശോധന: `npm test` (Node 22+).
ക്രമീകരണത്തിന് സ്ലൈഡറിൽ വലത് ക്ലിക്ക് ചെയ്യുക; ടച്ച് സ്ക്രീനിൽ ദീർഘനേരം അമർത്തുകയോ കീബോർഡ് ഫോക്കസിൽ Shift+F10-ഉം പ്രവർത്തിക്കും.

## സിസ്റ്റം ആവശ്യകതകൾ

ചിന്താ ശ്രമം പിന്തുണയ്ക്കുന്ന മോഡലുള്ള DeepSeek Harness (Desktop അല്ലെങ്കിൽ മറ്റ് പ്രൊഫൈൽ); വികസനത്തിന് Node.js 22+.

## കുറിപ്പുകൾ

- ഇൻസ്റ്റാളിന് ശേഷം DSH പൂർണ്ണമായി അടച്ച് വീണ്ടും തുറക്കുക; ചിന്താ ശ്രമം പിന്തുണയ്ക്കുന്ന മോഡലുകൾക്ക് കീഴിൽ സ്ലൈഡർ ദൃശ്യമാകും.
- ഈ റിപ്പോ Microqian2th/dsh-codex-effort-slider (MIT)-ന്റെ fork / സ്വതന്ത്ര വേർതിരിവാണ്.

## ലൈസൻസും അംഗീകാരവും

[MIT](LICENSE); upstream Microqian2th/dsh-codex-effort-slider ഉം MIT ആണ്, CONTRIBUTORS.md കാണുക.

---

പൂർണ്ണ വിവരങ്ങൾ, സ്ക്രീൻഷോട്ടുകൾ, സാങ്കേതിക കുറിപ്പുകൾ എന്നിവയ്ക്കായി കാണുക [പൂർണ്ണ ചൈനീസ് ഡോക്യുമെന്റേഷൻ](README.md)

