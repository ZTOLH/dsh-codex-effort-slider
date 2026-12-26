[简体中文](README.md) · [English](README.en.md) · [한국어](README.ko.md) · [日本語](README.ja.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Português](README.pt.md) · [Italiano](README.it.md) · [हिन्दी](README.hi.md) · [বাংলা](README.bn.md) · [Bahasa Indonesia](README.id.md) · [اردو](README.ur.md) · [Nigerian Pidgin](README.pcm.md) · [مصرى](README.ar.md) · [मराठी](README.mr.md) · [Tiếng Việt](README.vi.md) · [తెలుగు](README.te.md) · [Kiswahili](README.sw.md) · [Hausa](README.ha.md) · **Türkçe** · [لہندا پنجابی](README.pa.md) · [தமிழ்](README.ta.md) · [粵語](README.yue.md) · [吳語](README.wuu.md) · [فارسی (ایران)](README.fa.md) · [ไทย](README.th.md) · [ગુજરાતી](README.gu.md) · [ಕನ್ನಡ](README.kn.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Українська](README.uk.md) · [Čeština](README.cs.md) · [Svenska](README.sv.md) · [Dansk](README.da.md) · [Suomi](README.fi.md) · [Norsk bokmål](README.nb.md) · [Ελληνικά](README.el.md) · [עברית](README.he.md) · [Română](README.ro.md) · [Magyar](README.hu.md) · [Български](README.bg.md) · [Bahasa Melayu](README.ms.md) · [Filipino](README.tl.md) · [မြန်မာဘာသာ](README.my.md) · [ភាសាខ្មែរ](README.km.md) · [नेपाली](README.ne.md) · [മലയാളം](README.ml.md) · [Azərbaycan](README.az.md) · [Oʻzbekcha](README.uz.md) · [繁體中文](README.zh-TW.md)

# DSH Reasoning Effort Slider (Codex Tarzı Bağımsız Sürüm)

DeepSeek Harness model menüsüne Codex tarzı reasoning effort kaydırıcısı ekler. Sürüklerken renkler, yıldız tozu ve önizleme düzeyi düğmeyi takip eder; bırakıldığında yalnızca gösterilen düzey uygulanır. Tema, parçacık ve sürükleme hissini özelleştirmek için sağ tıklayın. Bu depo dsh-think-speed'ten ayrılmış bağımsız parçadır.

## Ana Özellikler

- Konum, renk, parçacıklar ve önizleme düzeyi sürüklerken birlikte güncellenir; yalnızca bırakıldığında onaylanır, hareket iptal edilirse geri alınır
- Auto seçiliyken sürükleme yalnızca dekoratiftir ve modelin Auto değerini asla geçersiz kılmaz; somut düzey seçmek manuel kontrolü geri getirir
- 4 sürükleme hissi (fast/clean/full/smooth snap), 3 renkli gradyan, 4 parçacık şekli ve 4 üst üste binebilen efekt
- Klavye erişilebilir (ok tuşları, Home/End); sağ tıklama ayarları anında uygulanır ve geçerli istemcide kalıcı olur

## Hızlı Başlangıç

DSH Desktop: Settings → Plugins → Add Plugin alanına `dsh-codex-effort-slider` yazın, ardından DSH'yi tamamen kapatıp yeniden açın.
Windows ZIP: sürüm ZIP'ini kalıcı bir klasöre çıkarın, `install.cmd` çalıştırın, sonra DSH'yi yeniden açın.
CLI: `dsh plugin --profile tui add dsh-codex-effort-slider`; testler: `npm test` (Node 22+).
Ayarlar için kaydırıcıya sağ tıklayın; dokunmatikte uzun basma veya klavye odağında Shift+F10 da çalışır.

## Sistem Gereksinimleri

Reasoning efforts destekleyen modelle DeepSeek Harness (Desktop veya başka profil); geliştirme için Node.js 22+.

## Notlar

- Kurulumdan sonra DSH'yi tamamen kapatıp yeniden açın; kaydırıcı reasoning effort destekleyen modellerin altında görünür.
- Bu depo Microqian2th/dsh-codex-effort-slider (MIT) projesinin çatalı / bağımsız ayrımıdır.

## Lisans ve Katkılar

[MIT](LICENSE); üst proje Microqian2th/dsh-codex-effort-slider de MIT'dir, bkz. CONTRIBUTORS.md.

---

Tüm ayrıntılar, ekran görüntüleri ve teknik notlar için bkz. [Tam Çince Belgeler](README.md)

