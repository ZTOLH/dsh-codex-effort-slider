[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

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

[MIT](../../../LICENSE); üst proje Microqian2th/dsh-codex-effort-slider de MIT'dir, bkz. CONTRIBUTORS.md.

---

Tüm ayrıntılar, ekran görüntüleri ve teknik notlar için bkz. [Tam Çince Belgeler](../../../README.md)

