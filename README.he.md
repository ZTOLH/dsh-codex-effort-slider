[简体中文](README.md) · [English](README.en.md) · [한국어](README.ko.md) · [日本語](README.ja.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Português](README.pt.md) · [Italiano](README.it.md) · [हिन्दी](README.hi.md) · [বাংলা](README.bn.md) · [Bahasa Indonesia](README.id.md) · [اردو](README.ur.md) · [Nigerian Pidgin](README.pcm.md) · [مصرى](README.ar.md) · [मराठी](README.mr.md) · [Tiếng Việt](README.vi.md) · [తెలుగు](README.te.md) · [Kiswahili](README.sw.md) · [Hausa](README.ha.md) · [Türkçe](README.tr.md) · [لہندا پنجابی](README.pa.md) · [தமிழ்](README.ta.md) · [粵語](README.yue.md) · [吳語](README.wuu.md) · [فارسی (ایران)](README.fa.md) · [ไทย](README.th.md) · [ગુજરાતી](README.gu.md) · [ಕನ್ನಡ](README.kn.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Українська](README.uk.md) · [Čeština](README.cs.md) · [Svenska](README.sv.md) · [Dansk](README.da.md) · [Suomi](README.fi.md) · [Norsk bokmål](README.nb.md) · [Ελληνικά](README.el.md) · **עברית** · [Română](README.ro.md) · [Magyar](README.hu.md) · [Български](README.bg.md) · [Bahasa Melayu](README.ms.md) · [Filipino](README.tl.md) · [မြန်မာဘာသာ](README.my.md) · [ភាសាខ្មែរ](README.km.md) · [नेपाली](README.ne.md) · [മലയാളം](README.ml.md) · [Azərbaycan](README.az.md) · [Oʻzbekcha](README.uz.md) · [繁體中文](README.zh-TW.md)

# מחוון עוצמת חשיבה DSH (סגנון Codex, גרסה עצמאית)

מוסיף מחוון עוצמת חשיבה בסגנון Codex לתפריט המודלים של DeepSeek Harness. צבעים, אבק כוכבים והרמה בתצוגה המקדימה נעים עם הכפתור בזמן הגרירה, ובשחרור מוחלת רק הרמה המוצגת. לחיצה ימנית מאפשרת התאמת ערכות נושא, חלקיקים ותחושת גרירה. מאגר זה מכיל את הפיצול העצמאי מ־dsh-think-speed.

## תכונות עיקריות

- מיקום, צבעים, חלקיקים ורמת תצוגה מקדימה מתעדכנים יחד בזמן גרירה; אישור רק בשחרור, עם ביטול אם המחווה בוטלה
- כשנבחר Auto, הגרירה דקורטיבית בלבד ואינה דורסת אתAuto של המודל; בחירת רמה ממשית מחזירה שליטה ידנית
- 4 תחושות גרירה (מהיר/נקי/מלא/ננעל בעדינות), מעברי 3 צבעים, 4 צורות חלקיקים ו־4 אפקטים ניתנים לערימה
- נגיש במקלדת (חצים, Home/End); הגדרות לחיצה ימנית חלות מיד ונשמרות בלקוח הנוכחי

## התחלה מהירה

DSH Desktop: הגדרות → תוספים → הוסף תוסף, הקלידו `dsh-codex-effort-slider`, then סגרו לחלוטין ופתחו מחדש את DSH.
Windows ZIP: חלצו את ה־ZIP מהמהדורה לתיקייה קבועה, הריצו `install.cmd`, ופתחו מחדש את DSH.
CLI: `dsh plugin --profile tui add dsh-codex-effort-slider`; בדיקות: `npm test` (Node 22+).
לחצו לחיצה ימנית על המחוון להגדרות; במסך מגע לחיצה ארוכה או Shift+F10 עם מיקוד מקלדת עובדים גם כן.

## דרישות מערכת

DeepSeek Harness (Desktop או פרופיל אחר) עם מודל התומך בעוצמת חשיבה; Node.js 22+ לפיתוח.

## הערות

- לאחר ההתקנה סגרו לחלוטין ופתחו מחדש את DSH; המחוון מופיע תחת מודלים התומכים בעוצמת חשיבה.
- מאגר זה הוא fork / פיצול עצמאי של Microqian2th/dsh-codex-effort-slider (MIT).

## רישיון וקרדיטים

[MIT](LICENSE); ה־upstream Microqian2th/dsh-codex-effort-slider הוא גם MIT, ראו CONTRIBUTORS.md.

---

לכל הפרטים, צילומי מסך והערות טכניות ראו ב [תיעוד מלא בסינית](README.md)

