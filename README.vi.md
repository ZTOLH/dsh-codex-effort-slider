[简体中文](README.md) · [English](README.en.md) · [한국어](README.ko.md) · [日本語](README.ja.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Português](README.pt.md) · [Italiano](README.it.md) · [हिन्दी](README.hi.md) · [বাংলা](README.bn.md) · [Bahasa Indonesia](README.id.md) · [اردو](README.ur.md) · [Nigerian Pidgin](README.pcm.md) · [مصرى](README.ar.md) · [मराठी](README.mr.md) · **Tiếng Việt** · [తెలుగు](README.te.md) · [Kiswahili](README.sw.md) · [Hausa](README.ha.md) · [Türkçe](README.tr.md) · [لہندا پنجابی](README.pa.md) · [தமிழ்](README.ta.md) · [粵語](README.yue.md) · [吳語](README.wuu.md) · [فارسی (ایران)](README.fa.md) · [ไทย](README.th.md) · [ગુજરાતી](README.gu.md) · [ಕನ್ನಡ](README.kn.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Українська](README.uk.md) · [Čeština](README.cs.md) · [Svenska](README.sv.md) · [Dansk](README.da.md) · [Suomi](README.fi.md) · [Norsk bokmål](README.nb.md) · [Ελληνικά](README.el.md) · [עברית](README.he.md) · [Română](README.ro.md) · [Magyar](README.hu.md) · [Български](README.bg.md) · [Bahasa Melayu](README.ms.md) · [Filipino](README.tl.md) · [မြန်မာဘာသာ](README.my.md) · [ភាសាខ្មែរ](README.km.md) · [नेपाली](README.ne.md) · [മലയാളം](README.ml.md) · [Azərbaycan](README.az.md) · [Oʻzbekcha](README.uz.md) · [繁體中文](README.zh-TW.md)

# DSH Reasoning Effort Slider (Bản độc lập kiểu Codex)

Thêm thanh trượt reasoning effort kiểu Codex vào menu mô hình DeepSeek Harness. Khi kéo, màu sắc, bụi sao và mức xem trước đi theo núm; chỉ mức hiển thị được áp dụng khi thả. Nhấp chuột phải để tùy chỉnh chủ đề, hạt và cảm giác kéo. Đây là bản tách độc lập từ dsh-think-speed.

## Tính năng chính

- Vị trí, màu, hạt và mức xem trước cập nhật cùng nhau khi kéo; chỉ xác nhận khi thả, có hoàn tác nếu cử chỉ bị hủy
- Khi chọn Auto, việc kéo chỉ mang tính trang trí và không bao giờ ghi đè Auto của mô hình; chọn mức cụ thể sẽ khôi phục điều khiển thủ công
- 4 cảm giác kéo (fast/clean/full/smooth snap), chuyển sắc 3 màu, 4 hình hạt và 4 hiệu ứng xếp chồng
- Hỗ trợ bàn phím (phím mũi tên, Home/End); cài đặt chuột phải áp dụng ngay và lưu trong khách hàng hiện tại

## Bắt đầu nhanh

DSH Desktop: Settings → Plugins → Add Plugin, nhập `dsh-codex-effort-slider`, rồi thoát hẳn và mở lại DSH.
Windows ZIP: giải nén ZIP bản phát hành vào thư mục cố định, chạy `install.cmd`, rồi mở lại DSH.
CLI: `dsh plugin --profile tui add dsh-codex-effort-slider`; kiểm thử: `npm test` (Node 22+).
Nhấp chuột phải vào thanh trượt để cài đặt; nhấn giữ trên cảm ứng hoặc Shift+F10 khi có tiêu điểm bàn phím cũng được.

## Yêu cầu hệ thống

DeepSeek Harness (Desktop hoặc cấu hình khác) với mô hình hỗ trợ reasoning efforts; Node.js 22+ để phát triển.

## Lưu ý

- Thoát hẳn và mở lại DSH sau khi cài; thanh trượt xuất hiện dưới các mô hình hỗ trợ reasoning effort.
- Kho này là fork / bản tách độc lập của Microqian2th/dsh-codex-effort-slider (MIT).

## Giấy phép & Ghi công

[MIT](LICENSE); nguồn Microqian2th/dsh-codex-effort-slider cũng MIT, xem CONTRIBUTORS.md.

---

Để xem chi tiết, ảnh chụp màn hình và ghi chú kỹ thuật, hãy xem [Tài liệu đầy đủ bằng tiếng Trung](README.md)

