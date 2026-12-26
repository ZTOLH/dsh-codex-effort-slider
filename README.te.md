[简体中文](README.md) · [English](README.en.md) · [한국어](README.ko.md) · [日本語](README.ja.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Português](README.pt.md) · [Italiano](README.it.md) · [हिन्दी](README.hi.md) · [বাংলা](README.bn.md) · [Bahasa Indonesia](README.id.md) · [اردو](README.ur.md) · [Nigerian Pidgin](README.pcm.md) · [مصرى](README.ar.md) · [मराठी](README.mr.md) · [Tiếng Việt](README.vi.md) · **తెలుగు** · [Kiswahili](README.sw.md) · [Hausa](README.ha.md) · [Türkçe](README.tr.md) · [لہندا پنجابی](README.pa.md) · [தமிழ்](README.ta.md) · [粵語](README.yue.md) · [吳語](README.wuu.md) · [فارسی (ایران)](README.fa.md) · [ไทย](README.th.md) · [ગુજરાતી](README.gu.md) · [ಕನ್ನಡ](README.kn.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Українська](README.uk.md) · [Čeština](README.cs.md) · [Svenska](README.sv.md) · [Dansk](README.da.md) · [Suomi](README.fi.md) · [Norsk bokmål](README.nb.md) · [Ελληνικά](README.el.md) · [עברית](README.he.md) · [Română](README.ro.md) · [Magyar](README.hu.md) · [Български](README.bg.md) · [Bahasa Melayu](README.ms.md) · [Filipino](README.tl.md) · [မြန်မာဘာသာ](README.my.md) · [ភាសាខ្មែរ](README.km.md) · [नेपाली](README.ne.md) · [മലയാളം](README.ml.md) · [Azərbaycan](README.az.md) · [Oʻzbekcha](README.uz.md) · [繁體中文](README.zh-TW.md)

# DSH Reasoning Effort Slider (Codex-శైలి స్వతంత్ర ఎడిషన్)

DeepSeek Harness మోడల్ మెనూకు Codex-శైలి reasoning effort స్లైడర్ జోడిస్తుంది. లాగుతున్నప్పుడు రంగులు, నక్షత్ర ధూళి, ప్రివ్యూ స్థాయి నాబ్‍ను అనుసరిస్తాయి, వదిలినప్పుడు చూపించిన స్థాయి మాత్రమే వర్తిస్తుంది. థీమ్‍లు, కణాలు, లాగే అనుభూతి మార్చుకోవడానికి కుడి-క్లిక్ చేయండి. ఇది dsh-think-speed నుండి వేరు చేసిన స్వతంత్ర భాగం.

## ముఖ్య లక్షణాలు

- లాగుతున్నప్పుడు స్థానం, రంగు, కణాలు, ప్రివ్యూ స్థాయి కలిసి మారుతాయి; వదిలినప్పుడే కమిట్, జెస్చర్ రద్దైతే రోల్‍బ్యాక్
- Auto ఎంచుకుంటే లాగడం కేవలం అలంకరణ, మోడల్ ఇచ్చిన Auto ని ఎప్పుడూ ఓవర్‍రైడ్ చేయదు; నిర్దిష్ట స్థాయి ఎంచుకుంటే మాన్యువల్ నియంత్రణ తిరిగి వస్తుంది
- 4 లాగే అనుభూతులు (fast/clean/full/smooth snap), 3-రంగు గ్రేడియెంట్లు, 4 కణ ఆకారాలు, 4 పేర్చదగిన ప్రభావాలు
- కీబోర్డ్ అందుబాటులో ఉంది (బాణాలు, Home/End); కుడి-క్లిక్ సెట్టింగ్‍లు వెంటనే వర్తించి ప్రస్తుత క్లయింట్‍లో భద్రపరచబడతాయి

## త్వరిత ప్రారంభం

DSH Desktop: Settings → Plugins → Add Plugin లో `dsh-codex-effort-slider` నమోదు చేసి, DSH ని పూర్తిగా మూసి మళ్లీ తెరవండి.
Windows ZIP: రిలీజ్ ZIP ని శాశ్వత ఫోల్డర్‍లో విప్పి `install.cmd` నడపండి, తర్వాత DSH తెరవండి.
CLI: `dsh plugin --profile tui add dsh-codex-effort-slider`; పరీక్షలు: `npm test` (Node 22+).
సెట్టింగ్‍ల కోసం స్లైడర్‍పై కుడి-క్లిక్; టచ్‍పై లాంగ్-ప్రెస్ లేదా కీబోర్డ్ ఫోకస్‍లో Shift+F10 కూడా పనిచేస్తుంది.

## సిస్టమ్ అవసరాలు

reasoning efforts కి మద్దతిచ్చే మోడల్‍తో DeepSeek Harness (Desktop లేదా ఇతర ప్రొఫైల్); అభివృద్ధికి Node.js 22+.

## గమనికలు

- ఇన్‍స్టాల్ తర్వాత DSH ని పూర్తిగా మూసి మళ్లీ తెరవండి; reasoning effort ఉన్న మోడల్ల కింద స్లైడర్ కనిపిస్తుంది.
- ఈ రెపో Microqian2th/dsh-codex-effort-slider (MIT) కి ఫోర్క్ / స్వతంత్ర విభజన.

## లైసెన్స్ & కృతజ్ఞతలు

[MIT](LICENSE); అప్‍స్ట్రీమ్ Microqian2th/dsh-codex-effort-slider కూడా MIT, చూడండి CONTRIBUTORS.md.

---

పూర్తి వివరాలు, స్క్రీన్‌షాట్లు మరియు సాంకేతిక గమనికల కోసం చూడండి [పూర్తి చైనీస్ డాక్యుమెంటేషన్](README.md)

