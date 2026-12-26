[简体中文](README.md) · [English](README.en.md) · [한국어](README.ko.md) · [日本語](README.ja.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Português](README.pt.md) · [Italiano](README.it.md) · [हिन्दी](README.hi.md) · [বাংলা](README.bn.md) · [Bahasa Indonesia](README.id.md) · [اردو](README.ur.md) · [Nigerian Pidgin](README.pcm.md) · [مصرى](README.ar.md) · **मराठी** · [Tiếng Việt](README.vi.md) · [తెలుగు](README.te.md) · [Kiswahili](README.sw.md) · [Hausa](README.ha.md) · [Türkçe](README.tr.md) · [لہندا پنجابی](README.pa.md) · [தமிழ்](README.ta.md) · [粵語](README.yue.md) · [吳語](README.wuu.md) · [فارسی (ایران)](README.fa.md) · [ไทย](README.th.md) · [ગુજરાતી](README.gu.md) · [ಕನ್ನಡ](README.kn.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Українська](README.uk.md) · [Čeština](README.cs.md) · [Svenska](README.sv.md) · [Dansk](README.da.md) · [Suomi](README.fi.md) · [Norsk bokmål](README.nb.md) · [Ελληνικά](README.el.md) · [עברית](README.he.md) · [Română](README.ro.md) · [Magyar](README.hu.md) · [Български](README.bg.md) · [Bahasa Melayu](README.ms.md) · [Filipino](README.tl.md) · [မြန်မာဘာသာ](README.my.md) · [ភាសាខ្មែរ](README.km.md) · [नेपाली](README.ne.md) · [മലയാളം](README.ml.md) · [Azərbaycan](README.az.md) · [Oʻzbekcha](README.uz.md) · [繁體中文](README.zh-TW.md)

# DSH Reasoning Effort Slider (Codex-शैली स्वतंत्र आवृत्ती)

DeepSeek Harness मॉडल मेन्यूत Codex-शैली reasoning effort स्लाइडर जोडते. ओढताना रंग, ताऱ्यांची धूळ व प्रीव्ह्यू स्तर नॉबसोबत बदलतात, आणि सोडल्यावर फक्त दिसलेला स्तर लागू होतो. थीम, कण व ओढण्याचा अनुभव बदलण्यासाठी उजवा-क्लिक करा. हा रेपो dsh-think-speed मधून वेगळा केलेला स्वतंत्र भाग आहे.

## मुख्य वैशिष्ट्ये

- ओढताना स्थिती, रंग, कण व प्रीव्ह्यू स्तर एकत्र बदलतात; सोडल्यावरच कमिट, हावभाव रद्द झाल्यास रोलबॅक
- Auto निवडले असल्यास ओढणे केवळ सजावटीचे असते व मॉडलचे Auto कधीही ओव्हरराइड करत नाही; ठोस स्तर निवडल्यास मॅन्युअल नियंत्रण परत येते
- 4 ओढण्याचे अनुभव (fast/clean/full/smooth snap), 3-रंग ग्रेडियंट, 4 कण आकार व 4 थर लावता येणारे प्रभाव
- कीबोर्ड प्रवेशयोग्य (बाण, Home/End); उजवा-क्लिक सेटिंग्ज तात्काळ लागू होतात व सध्याच्या क्लायंटमध्ये जतन

## झटपट सुरुवात

DSH Desktop: Settings → Plugins → Add Plugin मध्ये `dsh-codex-effort-slider` टाका, मग DSH पूर्ण बंद करून पुन्हा उघडा.
Windows ZIP: रिलीज ZIP कायमस्वरूपी फोल्डरमध्ये काढा, `install.cmd` चालवा, मग DSH उघडा.
CLI: `dsh plugin --profile tui add dsh-codex-effort-slider`; चाचण्या: `npm test` (Node 22+).
सेटिंग्जसाठी स्लाइडरवर उजवा-क्लिक; टचवर लॉन्ग-प्रेस किंवा कीबोर्ड फोकसात Shift+F10 ही चालते.

## सिस्टम आवश्यकता

reasoning efforts ला समर्थन देणाऱ्या मॉडलसह DeepSeek Harness (Desktop किंवा अन्य प्रोफाइल); विकासासाठी Node.js 22+.

## टिपा

- इन्स्टॉल केल्यानंतर DSH पूर्ण बंद करून पुन्हा उघडा; स्लाइडर reasoning effort असलेल्या मॉडलखाली दिसतो.
- हा रेपो Microqian2th/dsh-codex-effort-slider (MIT) चा फोर्क / स्वतंत्र विभाजन आहे.

## परवाना व श्रेय

[MIT](LICENSE); अपस्ट्रीम Microqian2th/dsh-codex-effort-slider ही MIT, पहा CONTRIBUTORS.md.

---

संपूर्ण तपशील, स्क्रीनशॉट आणि तांत्रिक माहितीसाठी पहा [संपूर्ण चीनी दस्तऐवज](README.md)

