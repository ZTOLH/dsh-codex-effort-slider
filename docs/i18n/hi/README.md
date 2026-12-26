[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# DSH Reasoning Effort Slider (Codex-शैली स्वतंत्र संस्करण)

DeepSeek Harness मॉडल मेन्यू में Codex-शैली reasoning effort स्लाइडर जोड़ता है। खींचते समय रंग, तारों की धूल और पूर्वावलोकन स्तर नॉब के साथ बदलते हैं, और छोड़ने पर केवल दिखाया गया स्तर लागू होता है। थीम, कण और ड्रैग अनुभव बदलने के लिए राइट-क्लिक करें। यह रेपो dsh-think-speed से अलग किया गया स्वतंत्र भाग है।

## मुख्य विशेषताएँ

- खींचते समय स्थिति, रंग, कण और पूर्वावलोकन स्तर साथ में बदलते हैं; छोड़ने पर ही कॉमिट, और इशारा रद्द होने पर रोलबैक
- Auto चुने जाने पर ड्रैग केवल सजावटी है और मॉडल द्वारा दिए Auto को कभी ओवरराइड नहीं करता; कोई निश्चित स्तर चुनने पर मैन्युअल नियंत्रण लौटता है
- 4 ड्रैग अनुभव (fast/clean/full/smooth snap), 3-रंग ग्रेडिएंट, 4 कण आकार और 4 ढेर लगाने योग्य प्रभाव
- कीबोर्ड सुलभ (एरो, Home/End); राइट-क्लिक सेटिंग्स तुरंत लागू होती हैं और वर्तमान क्लाइंट में सहेजी जाती हैं

## त्वरित आरंभ

DSH Desktop: Settings → Plugins → Add Plugin में `dsh-codex-effort-slider` दर्ज करें, फिर DSH पूर्णतः बंद कर पुनः खोलें।
Windows ZIP: रिलीज़ ZIP को स्थायी फ़ोल्डर में निकालें, `install.cmd` चलाएँ, फिर DSH खोलें।
CLI: `dsh plugin --profile tui add dsh-codex-effort-slider`; परीक्षण: `npm test` (Node 22+)।
सेटिंग्स के लिए स्लाइडर पर राइट-क्लिक; टच पर लॉन्ग-प्रेस या कीबोर्ड फ़ोकस में Shift+F10 भी काम करता है।

## सिस्टम आवश्यकताएँ

Reasoning efforts का समर्थन करने वाले मॉडल सहित DeepSeek Harness (Desktop या अन्य प्रोफ़ाइल); विकास के लिए Node.js 22+।

## नोट्स

- इंस्टॉल के बाद DSH को पूर्णतः बंद कर पुनः खोलें; स्लाइडर reasoning effort सहित मॉडलों के नीचे दिखता है।
- यह रेपो Microqian2th/dsh-codex-effort-slider (MIT) का फ़ोर्क / स्वतंत्र splitting है।

## लाइसेंस और श्रेय

[MIT](../../../LICENSE); अपस्ट्रीम Microqian2th/dsh-codex-effort-slider भी MIT है, देखें CONTRIBUTORS.md।

---

पूर्ण विवरण, स्क्रीनशॉट और तकनीकी जानकारी के लिए देखें [पूर्ण चीनी दस्तावेज़](../../../README.md)

