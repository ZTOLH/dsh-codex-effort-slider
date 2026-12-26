[简体中文](README.md) · [English](README.en.md) · [한국어](README.ko.md) · [日本語](README.ja.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Português](README.pt.md) · [Italiano](README.it.md) · [हिन्दी](README.hi.md) · [বাংলা](README.bn.md) · [Bahasa Indonesia](README.id.md) · [اردو](README.ur.md) · [Nigerian Pidgin](README.pcm.md) · [مصرى](README.ar.md) · [मराठी](README.mr.md) · [Tiếng Việt](README.vi.md) · [తెలుగు](README.te.md) · [Kiswahili](README.sw.md) · [Hausa](README.ha.md) · [Türkçe](README.tr.md) · [لہندا پنجابی](README.pa.md) · [தமிழ்](README.ta.md) · [粵語](README.yue.md) · [吳語](README.wuu.md) · [فارسی (ایران)](README.fa.md) · [ไทย](README.th.md) · **ગુજરાતી** · [ಕನ್ನಡ](README.kn.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Українська](README.uk.md) · [Čeština](README.cs.md) · [Svenska](README.sv.md) · [Dansk](README.da.md) · [Suomi](README.fi.md) · [Norsk bokmål](README.nb.md) · [Ελληνικά](README.el.md) · [עברית](README.he.md) · [Română](README.ro.md) · [Magyar](README.hu.md) · [Български](README.bg.md) · [Bahasa Melayu](README.ms.md) · [Filipino](README.tl.md) · [မြန်မာဘာသာ](README.my.md) · [ភាសាខ្មែរ](README.km.md) · [नेपाली](README.ne.md) · [മലയാളം](README.ml.md) · [Azərbaycan](README.az.md) · [Oʻzbekcha](README.uz.md) · [繁體中文](README.zh-TW.md)

# DSH Reasoning Effort Slider (Codex-શૈલી સ્વતંત્ર આવૃત્તિ)

DeepSeek Harness મોડેલ મેન્યૂમાં Codex-શૈલી reasoning effort સ્લાઇડર ઉમેરે છે. ખેંચતી વખતે રંગ, તારાની ધૂળ અને પ્રિવ્યૂ સ્તર નોબ સાથે બદલાય છે, અને છોડ્યા પછી ફક્ત દેખાડેલું સ્તર લાગુ થાય છે. થીમ, કણ અને ખેંચવાની અનુભૂતિ બદલવા જમણું-ક્લિક કરો. આ રેપો dsh-think-speed થી અલગ કરેલો સ્વતંત્ર ભાગ છે.

## મુખ્ય સુવિધાઓ

- ખેંચતી વખતે સ્થિતિ, રંગ, કણ અને પ્રિવ્યૂ સ્તર સાથે અપડેટ; છોડ્યા પછી જ કમિટ, અને હાવભાવ રદ થાય તો રોલબૅક
- Auto પસંદ હોય તો ખેંચવું ફક્ત શણગાર છે અને મોડેલના Auto ને ક્યારેય ઓવરરાઇટ કરતું નથી; ચોક્કસ સ્તર પસંદ કરવાથી મેન્યુઅલ નિયંત્રણ પાછું આવે
- 4 ખેંચવાની અનુભૂતિ (fast/clean/full/smooth snap), 3-રંગ ગ્રેડિયન્ટ, 4 કણ આકાર અને 4 સ્ટેક કરી શકાય તેવી અસર
- કીબોર્ડથી સુલભ (તીર, Home/End); જમણું-ક્લિક સેટિંગ્સ તરત લાગુ થાય છે અને વર્તમાન ક્લાયન્ટમાં સાચવાય

## ઝડપી શરૂઆત

DSH Desktop: Settings → Plugins → Add Plugin માં `dsh-codex-effort-slider` દાખલ કરો, પછી DSH સંપૂર્ણ બંધ કરી ફરી ખોલો.
Windows ZIP: રિલીઝ ZIP કાયમી ફોલ્ડરમાં કાઢો, `install.cmd` ચલાવો, પછી DSH ખોલો.
CLI: `dsh plugin --profile tui add dsh-codex-effort-slider`; ટેસ્ટ: `npm test` (Node 22+).
સેટિંગ્સ માટે સ્લાઇડર પર જમણું-ક્લિક; ટચ પર લાંબું દબાણ કે કીબોર્ડ ફોકસમાં Shift+F10 પણ કામ કરે.

## સિસ્ટમ આવશ્યકતાઓ

reasoning efforts સપોર્ટ કરતા મોડેલ સાથે DeepSeek Harness (Desktop કે અન્ય પ્રોફાઇલ); વિકાસ માટે Node.js 22+.

## નોંધો

- ઇન્સ્ટોલ પછી DSH સંપૂર્ણ બંધ કરી ફરી ખોલો; સ્લાઇડર reasoning effort સપોર્ટ કરતા મોડેલ નીચે દેખાય છે.
- આ રેપો Microqian2th/dsh-codex-effort-slider (MIT) નો ફોર્ક / સ્વતંત્ર વિભાજન છે.

## લાઇસન્સ અને ક્રેડિટ

[MIT](LICENSE); અપસ્ટ્રીમ Microqian2th/dsh-codex-effort-slider પણ MIT, જુઓ CONTRIBUTORS.md.

---

સંપૂર્ણ વિગતો, સ્ક્રીનશોટ અને તકનીકી ટિપ્પણીઓ માટે જુઓ [સંપૂર્ણ ચીની દસ્તાવેજીકરણ](README.md)

