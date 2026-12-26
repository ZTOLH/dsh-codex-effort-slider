[简体中文](README.md) · [English](README.en.md) · [한국어](README.ko.md) · [日本語](README.ja.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Português](README.pt.md) · [Italiano](README.it.md) · [हिन्दी](README.hi.md) · [বাংলা](README.bn.md) · [Bahasa Indonesia](README.id.md) · [اردو](README.ur.md) · [Nigerian Pidgin](README.pcm.md) · [مصرى](README.ar.md) · [मराठी](README.mr.md) · [Tiếng Việt](README.vi.md) · [తెలుగు](README.te.md) · [Kiswahili](README.sw.md) · [Hausa](README.ha.md) · [Türkçe](README.tr.md) · [لہندا پنجابی](README.pa.md) · [தமிழ்](README.ta.md) · [粵語](README.yue.md) · [吳語](README.wuu.md) · [فارسی (ایران)](README.fa.md) · [ไทย](README.th.md) · [ગુજરાતી](README.gu.md) · [ಕನ್ನಡ](README.kn.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Українська](README.uk.md) · [Čeština](README.cs.md) · [Svenska](README.sv.md) · [Dansk](README.da.md) · [Suomi](README.fi.md) · [Norsk bokmål](README.nb.md) · [Ελληνικά](README.el.md) · [עברית](README.he.md) · [Română](README.ro.md) · [Magyar](README.hu.md) · [Български](README.bg.md) · [Bahasa Melayu](README.ms.md) · [Filipino](README.tl.md) · [မြန်မာဘာသာ](README.my.md) · [ភាសាខ្មែរ](README.km.md) · **नेपाली** · [മലയാളം](README.ml.md) · [Azərbaycan](README.az.md) · [Oʻzbekcha](README.uz.md) · [繁體中文](README.zh-TW.md)

# DSH तर्क प्रयास स्लाइडर (Codex-शैली, स्वतन्त्र)

DeepSeek Harness को मोडेल मेनुमा Codex-शैली तर्क प्रयास स्लाइडर थप्छ। तान्दा रङ, ताराधूलो र पूर्वावलोकन स्तर नबसँगै सर्छन्, र छोड्दा देखाइएको स्तर मात्र लागू हुन्छ। दायाँ-क्लिकले थिम, कण र तान्ने अनुभूति मिलाउन सकिन्छ। यो रिपो dsh-think-speed बाट अलग गरिएको स्वतन्त्र भाग हो।

## मुख्य विशेषताहरू

- तान्दा स्थिति, रङ, कण र पूर्वावलोकन स्तर सँगै अद्यावधिक; छोड्दा मात्र पुष्टि, इशारा रद्द भए पछाडि फर्काउँछ
- Auto छानिएको बेला तान्नु केवल सजावटी हो र मोडेलको Auto कहिल्यै ओभरराइट गर्दैन; ठोस स्तर छान्दा म्यानुअल नियन्त्रण फर्कन्छ
- 4 तान्ने अनुभूति (छिटो/सफा/पूर्ण/नरम snap), 3-रङ ग्रेडियन्ट, 4 कण आकार र 4 स्ट्याकयोग्य प्रभाव
- किबोर्ड पहुँचयोग्य (तीर, Home/End); दायाँ-क्लिक सेटिङ तुरन्त लागू हुन्छ र हालको क्लाइन्टमा सुरक्षित हुन्छ

## छिटो सुरुवात

DSH Desktop: Settings → Plugins → Add Plugin मा `dsh-codex-effort-slider` लेख्नुहोस्, त्यसपछि DSH पूर्णतया बन्द गरी फेरि खोल्नुहोस्।
Windows ZIP: रिलिज ZIP लाई स्थायी फोल्डरमा निकाली `install.cmd` चलाउनुहोस्, त्यसपछि DSH फेरि खोल्नुहोस्।
CLI: `dsh plugin --profile tui add dsh-codex-effort-slider`; परीक्षण: `npm test` (Node 22+)।
सेटिङका लागि स्लाइडरमा दायाँ-क्लिक गर्नुहोस्; टच स्क्रिनमा लामो थिचाइ वा किबोर्ड फोकसमा Shift+F10 पनि काम गर्छ।

## प्रणाली आवश्यकताहरू

तर्क प्रयास समर्थन गर्ने मोडेलसहितको DeepSeek Harness (Desktop वा अर्को प्रोफाइल); विकासका लागि Node.js 22+।

## नोटहरू

- इन्स्टलपछि DSH पूर्णतया बन्द गरी फेरि खोल्नुहोस्; तर्क प्रयास समर्थन गर्ने मोडेलमुनि स्लाइडर देखिन्छ।
- यो रिपो Microqian2th/dsh-codex-effort-slider (MIT) को fork / स्वतन्त्र विभाजन हो।

## इजाजतपत्र र श्रेय

[MIT](LICENSE); अपस्ट्रिम Microqian2th/dsh-codex-effort-slider पनि MIT हो, CONTRIBUTORS.md हेर्नुहोस्।

---

पूर्ण विवरण, स्क्रिनसट र प्राविधिक नोटहरूका लागि हेर्नुहोस् [पूर्ण चिनियाँ कागजात](README.md)

