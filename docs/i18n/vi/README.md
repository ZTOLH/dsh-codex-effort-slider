[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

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

[MIT](../../../LICENSE); nguồn Microqian2th/dsh-codex-effort-slider cũng MIT, xem CONTRIBUTORS.md.

---

Để xem chi tiết, ảnh chụp màn hình và ghi chú kỹ thuật, hãy xem [Tài liệu đầy đủ bằng tiếng Trung](../../../README.md)

