[简体中文](README.md) · [English](README.en.md) · [한국어](README.ko.md) · [日本語](README.ja.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Português](README.pt.md) · [Italiano](README.it.md) · [हिन्दी](README.hi.md) · [বাংলা](README.bn.md) · [Bahasa Indonesia](README.id.md) · [اردو](README.ur.md) · [Nigerian Pidgin](README.pcm.md) · [مصرى](README.ar.md) · [मराठी](README.mr.md) · [Tiếng Việt](README.vi.md) · [తెలుగు](README.te.md) · [Kiswahili](README.sw.md) · [Hausa](README.ha.md) · [Türkçe](README.tr.md) · [لہندا پنجابی](README.pa.md) · [தமிழ்](README.ta.md) · [粵語](README.yue.md) · [吳語](README.wuu.md) · [فارسی (ایران)](README.fa.md) · [ไทย](README.th.md) · [ગુજરાતી](README.gu.md) · [ಕನ್ನಡ](README.kn.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Українська](README.uk.md) · [Čeština](README.cs.md) · [Svenska](README.sv.md) · [Dansk](README.da.md) · [Suomi](README.fi.md) · [Norsk bokmål](README.nb.md) · [Ελληνικά](README.el.md) · [עברית](README.he.md) · [Română](README.ro.md) · [Magyar](README.hu.md) · [Български](README.bg.md) · [Bahasa Melayu](README.ms.md) · [Filipino](README.tl.md) · [မြန်မာဘာသာ](README.my.md) · [ភាសាខ្មែរ](README.km.md) · [नेपाली](README.ne.md) · [മലയാളം](README.ml.md) · **Azərbaycan** · [Oʻzbekcha](README.uz.md) · [繁體中文](README.zh-TW.md)

# DSH Əql Səyi Sürgüsü (Codex üslubu, müstəqil)

DeepSeek Harness model menüsünə Codex üslubunda əql səyi sürgüsü əlavə edir. Sürükləyərkən rənglər, ulduz tozu və önizlənən səviyyə düyməni izləyir, buraxdıqda yalnız göstərilən səviyyə tətbiq edilir. Sağ kliklə mövzuları, hissəcikləri və sürükləmə hissini fərdiləşdirin. Bu repo dsh-think-speed-dən ayrılmış müstəqil hissədir.

## Əsas Xüsusiyyətlər

- Sürükləyərkən mövqe, rənglər, hissəciklər və önizləmə səviyyəsi birlikdə yenilənir; yalnız buraxdıqda təsdiqlənir, jest ləğv edilsə geri qaytarılır
- Auto seçildikdə sürükləmə yalnız dekorativdir və modelin Auto-nu heç vaxt əvəz etmir; konkret səviyyə seçimi əl idarəsini bərpa edir
- 4 sürükləmə hissi (sürətli/təmiz/tam/yumuşaq snap), 3 rəngli keçidlər, 4 hissəcik forması və 4 üst-üstə qoyula bilən effekt
- Klaviatura ilə əlçatan (oxlar, Home/End); sağ klik parametrləri dərhal tətbiq olunur və cari klientdə saxlanılır

## Sürətli Başlanğıc

DSH Desktop: Settings → Plugins → Add Plugin bölməsində `dsh-codex-effort-slider` yazın, sonra DSH-ni tam bağlayıb yenidən açın.
Windows ZIP: buraxılış ZIP faylını daimi qovluğa açın, `install.cmd` işə salın və DSH-ni yenidən açın.
CLI: `dsh plugin --profile tui add dsh-codex-effort-slider`; testlər: `npm test` (Node 22+).
Parametrlər üçün sürgüyə sağ klikləyin; toxunma ekranında uzun basma və ya klaviatura fokusunda Shift+F10 da işləyir.

## Sistem Tələbləri

Əql səviyyələrini dəstəkləyən modeli olan DeepSeek Harness (Desktop və ya digər profil); inkişaf üçün Node.js 22+.

## Qeydlər

- Quraşdırdıqdan sonra DSH-ni tam bağlayıb yenidən açın; sürgü əql səviyyəsini dəstəkləyən modellərin altında görünəcək.
- Bu repo Microqian2th/dsh-codex-effort-slider (MIT)-in fork / müstəqil ayrılmasıdır.

## Lisenziya və Kreditlər

[MIT](LICENSE); upstream Microqian2th/dsh-codex-effort-slider də MIT-dir, CONTRIBUTORS.md-ə baxın.

---

Bütün detallar, ekran görüntüləri və texniki qeydlər üçün baxın [Tam Çin sənədləri](README.md)

