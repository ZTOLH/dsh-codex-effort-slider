[简体中文](README.md) · [English](README.en.md) · [한국어](README.ko.md) · [日本語](README.ja.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Português](README.pt.md) · [Italiano](README.it.md) · [हिन्दी](README.hi.md) · [বাংলা](README.bn.md) · [Bahasa Indonesia](README.id.md) · [اردو](README.ur.md) · [Nigerian Pidgin](README.pcm.md) · [مصرى](README.ar.md) · [मराठी](README.mr.md) · [Tiếng Việt](README.vi.md) · [తెలుగు](README.te.md) · [Kiswahili](README.sw.md) · [Hausa](README.ha.md) · [Türkçe](README.tr.md) · [لہندا پنجابی](README.pa.md) · [தமிழ்](README.ta.md) · [粵語](README.yue.md) · [吳語](README.wuu.md) · [فارسی (ایران)](README.fa.md) · **ไทย** · [ગુજરાતી](README.gu.md) · [ಕನ್ನಡ](README.kn.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Українська](README.uk.md) · [Čeština](README.cs.md) · [Svenska](README.sv.md) · [Dansk](README.da.md) · [Suomi](README.fi.md) · [Norsk bokmål](README.nb.md) · [Ελληνικά](README.el.md) · [עברית](README.he.md) · [Română](README.ro.md) · [Magyar](README.hu.md) · [Български](README.bg.md) · [Bahasa Melayu](README.ms.md) · [Filipino](README.tl.md) · [မြန်မာဘာသာ](README.my.md) · [ភាសាខ្មែរ](README.km.md) · [नेपाली](README.ne.md) · [മലയാളം](README.ml.md) · [Azərbaycan](README.az.md) · [Oʻzbekcha](README.uz.md) · [繁體中文](README.zh-TW.md)

# DSH Reasoning Effort Slider (ฉบับแยกอิสระสไตล์ Codex)

เพิ่มแถบเลื่อน reasoning effort สไตล์ Codex ในเมนูโมเดล DeepSeek Harness ขณะลาก สี ฝุ่นดาว และระดับพรีวิวจะตามปุ่มหมุน และจะใช้เฉพาะระดับที่แสดงเมื่อปล่อย คลิกขวาเพื่อปรับธีม อนุภาค และสัมผัสการลาก รีโปนี้เป็นส่วนแยกอิสระจาก dsh-think-speed

## ฟีเจอร์หลัก

- ตำแหน่ง สี อนุภาค และระดับพรีวิวอัปเดตพร้อมกันขณะลาก ยืนยันเมื่อปล่อยเท่านั้น และrollback หากยกเลิกท่าทาง
- เมื่อเลือก Auto การลากเป็นเพียงการตกแต่งและไม่เขียนทับ Auto ของโมเดล การเลือกระดับเฉพาะจะคืนการควบคุมแบบแมนนวล
- สัมผัสการลาก 4 แบบ (fast/clean/full/smooth snap) เกรเดียนต์ 3 สี รูปอนุภาค 4 แบบ และเอฟเฟกต์ซ้อนได้ 4 แบบ
- ใช้งานด้วยคีย์บอร์ดได้ (ลูกศร, Home/End) ค่าจากคลิกขวามีผลทันทีและบันทึกในไคลเอนต์ปัจจุบัน

## เริ่มต้นอย่างรวดเร็ว

DSH Desktop: Settings → Plugins → Add Plugin ใส่ `dsh-codex-effort-slider` แล้วปิด DSH ทั้งหมดและเปิดใหม่
Windows ZIP: แตก ZIP รุ่นลงโฟลเดอร์ถาวร รัน `install.cmd` แล้วเปิด DSH ใหม่
CLI: `dsh plugin --profile tui add dsh-codex-effort-slider`; ทดสอบ: `npm test` (Node 22+)
คลิกขวาที่แถบเลื่อนเพื่อตั้งค่า กดค้างบนหน้าจอสัมผัสหรือ Shift+F10 เมื่อโฟกัสคีย์บอร์ดก็ใช้ได้

## ความต้องการของระบบ

DeepSeek Harness (Desktop หรือโปรไฟล์อื่น) ที่มีโมเดลรองรับ reasoning efforts; Node.js 22+ สำหรับพัฒนา

## ข้อควรระวัง

- ปิด DSH ทั้งหมดแล้วเปิดใหม่หลังติดตั้ง แถบเลื่อนจะปรากฏใต้โมเดลที่รองรับ reasoning effort
- รีโปนี้เป็น fork / ส่วนแยกอิสระของ Microqian2th/dsh-codex-effort-slider (MIT)

## ใบอนุญาตและเครดิต

[MIT](LICENSE); ต้นทาง Microqian2th/dsh-codex-effort-slider ก็เป็น MIT ดู CONTRIBUTORS.md

---

ดูรายละเอียด ภาพหน้าจอ และหมายเหตุทางเทคนิคได้ที่ [เอกสารภาษาจีนฉบับเต็ม](README.md)

