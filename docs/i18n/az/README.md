[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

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

[MIT](../../../LICENSE); upstream Microqian2th/dsh-codex-effort-slider də MIT-dir, CONTRIBUTORS.md-ə baxın.

---

Bütün detallar, ekran görüntüləri və texniki qeydlər üçün baxın [Tam Çin sənədləri](../../../README.md)

