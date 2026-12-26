[简体中文](README.md) · [English](README.en.md) · [한국어](README.ko.md) · [日本語](README.ja.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Português](README.pt.md) · [Italiano](README.it.md) · [हिन्दी](README.hi.md) · **বাংলা** · [Bahasa Indonesia](README.id.md) · [اردو](README.ur.md) · [Nigerian Pidgin](README.pcm.md) · [مصرى](README.ar.md) · [मराठी](README.mr.md) · [Tiếng Việt](README.vi.md) · [తెలుగు](README.te.md) · [Kiswahili](README.sw.md) · [Hausa](README.ha.md) · [Türkçe](README.tr.md) · [لہندا پنجابی](README.pa.md) · [தமிழ்](README.ta.md) · [粵語](README.yue.md) · [吳語](README.wuu.md) · [فارسی (ایران)](README.fa.md) · [ไทย](README.th.md) · [ગુજરાતી](README.gu.md) · [ಕನ್ನಡ](README.kn.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Українська](README.uk.md) · [Čeština](README.cs.md) · [Svenska](README.sv.md) · [Dansk](README.da.md) · [Suomi](README.fi.md) · [Norsk bokmål](README.nb.md) · [Ελληνικά](README.el.md) · [עברית](README.he.md) · [Română](README.ro.md) · [Magyar](README.hu.md) · [Български](README.bg.md) · [Bahasa Melayu](README.ms.md) · [Filipino](README.tl.md) · [မြန်မာဘာသာ](README.my.md) · [ភាសាខ្មែរ](README.km.md) · [नेपाली](README.ne.md) · [മലയാളം](README.ml.md) · [Azərbaycan](README.az.md) · [Oʻzbekcha](README.uz.md) · [繁體中文](README.zh-TW.md)

# DSH Reasoning Effort Slider (Codex-শৈলী স্বতন্ত্র সংস্করণ)

DeepSeek Harness মডেল মেনুতে Codex-শৈলীর reasoning effort স্লাইডার যোগ করে। টেনে নেওয়ার সময় রঙ, তারার ধুলো ও প্রিভিউ স্তর নবের সাথে বদলায় এবং ছেড়ে দেওয়ার পর কেবল দেখানো স্তর প্রয়োগ হয়। থিম, কণা ও ড্র্যাগ অনুভূতি বদলাতে রাইট-ক্লিক করুন। এটি dsh-think-speed থেকে আলাদা করা স্বতন্ত্র অংশ।

## মূল বৈশিষ্ট্য

- টানার সময় অবস্থান, রঙ, কণা ও প্রিভিউ স্তর একসাথে বদলায়; ছেড়ে দিলেই কমিট, এবং ইশারা বাতিল হলে রোলব্যাক
- Auto নির্বাচিত থাকলে ড্র্যাগ কেবল সাজসজ্জা এবং মডেল-প্রদত্ত Auto কখনো ওভাররাইড করে না; নির্দিষ্ট স্তর বেছে নিলে ম্যানুয়াল নিয়ন্ত্রণ ফিরে আসে
- 4 ড্র্যাগ অনুভূতি (fast/clean/full/smooth snap), 3-রঙ গ্রেডিয়েন্ট, 4 কণা আকার ও 4 স্তরযোগ্য প্রভাব
- কীবোর্ড সুলভ (অ্যারো, Home/End); রাইট-ক্লিক সেটিংস তাৎক্ষণিক প্রয়োগ হয় ও বর্তমান ক্লায়েন্টে সংরক্ষিত থাকে

## দ্রুত শুরু

DSH Desktop: Settings → Plugins → Add Plugin-এ `dsh-codex-effort-slider` লিখুন, তারপর DSH সম্পূর্ণ বন্ধ করে আবার খুলুন।
Windows ZIP: রিলিজ ZIP স্থায়ী ফোল্ডারে খুলুন, `install.cmd` চালান, তারপর DSH খুলুন।
CLI: `dsh plugin --profile tui add dsh-codex-effort-slider`; পরীক্ষা: `npm test` (Node 22+)।
সেটিংসের জন্য স্লাইডারে রাইট-ক্লিক; টাচে লং-প্রেস কিংবা কীবোর্ড ফোকাসে Shift+F10-ও কাজ করে।

## সিস্টেম প্রয়োজনীয়তা

Reasoning efforts সমর্থনকারী মডেলসহ DeepSeek Harness (Desktop বা অন্য প্রোফাইল); উন্নয়নে Node.js 22+।

## নোট

- ইনস্টলের পর DSH সম্পূর্ণ বন্ধ করে পুনরায় খুলুন; স্লাইডার reasoning effort-সমর্থিত মডেলের নিচে দেখা যায়।
- এই রেপো Microqian2th/dsh-codex-effort-slider (MIT)-এর ফর্ক / স্বতন্ত্র বিভাজন।

## লাইসেন্স ও কৃতিত্ব

[MIT](LICENSE); আপস্ট্রিম Microqian2th/dsh-codex-effort-slider-ও MIT, দেখুন CONTRIBUTORS.md।

---

বিস্তারিত, স্ক্রিনশট ও প্রযুক্তিগত তথ্যের জন্য দেখুন [সম্পূর্ণ চীনা ডকুমেন্টেশন](README.md)

