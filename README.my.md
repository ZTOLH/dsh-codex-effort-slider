[简体中文](README.md) · [English](README.en.md) · [한국어](README.ko.md) · [日本語](README.ja.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Português](README.pt.md) · [Italiano](README.it.md) · [हिन्दी](README.hi.md) · [বাংলা](README.bn.md) · [Bahasa Indonesia](README.id.md) · [اردو](README.ur.md) · [Nigerian Pidgin](README.pcm.md) · [مصرى](README.ar.md) · [मराठी](README.mr.md) · [Tiếng Việt](README.vi.md) · [తెలుగు](README.te.md) · [Kiswahili](README.sw.md) · [Hausa](README.ha.md) · [Türkçe](README.tr.md) · [لہندا پنجابی](README.pa.md) · [தமிழ்](README.ta.md) · [粵語](README.yue.md) · [吳語](README.wuu.md) · [فارسی (ایران)](README.fa.md) · [ไทย](README.th.md) · [ગુજરાતી](README.gu.md) · [ಕನ್ನಡ](README.kn.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Українська](README.uk.md) · [Čeština](README.cs.md) · [Svenska](README.sv.md) · [Dansk](README.da.md) · [Suomi](README.fi.md) · [Norsk bokmål](README.nb.md) · [Ελληνικά](README.el.md) · [עברית](README.he.md) · [Română](README.ro.md) · [Magyar](README.hu.md) · [Български](README.bg.md) · [Bahasa Melayu](README.ms.md) · [Filipino](README.tl.md) · **မြန်မာဘာသာ** · [ភាសាខ្មែរ](README.km.md) · [नेपाली](README.ne.md) · [മലയാളം](README.ml.md) · [Azərbaycan](README.az.md) · [Oʻzbekcha](README.uz.md) · [繁體中文](README.zh-TW.md)

# DSH တွေးခေါ်မှုအဆင့် ခလုတ်လျှော (Codex ပုံစံ၊ သီးခြားဗားရှင်း)

DeepSeek Harness မော်ဒယ်မီနူးသို့ Codex ပုံစံ တွေးခေါ်မှုအဆင့် ခလုတ်လျှော ထည့်ပေးသည်။ ဆွဲရာတွင် အရောင်များ၊ ကြယ်မှုန့်နှင့် အစမ်းကြည့်ရှုသည့် အဆင့်တို့ လိုက်ပါရွေ့လျားပြီး လက်လွှတ်ချိန်တွင် ပြသထားသော အဆင့်ကိုသာ အသုံးပြုသည်။ ညာကလစ်ဖြင့် အပြင်/အရောင်၊ အမှုန်များနှင့် ဆွဲရာခံစားမှုကို စိတ်ကြိုက်ပြုလုပ်နိုင်သည်။ ဤသိုက်မှတ်သည် dsh-think-speed မှ ခွဲထုတ်ထားသော သီးခြားဗားရှင်း ဖြစ်သည်။

## အဓိက လုပ်ဆောင်ချက်များ

- ဆွဲနေစဉ် ရာထူး၊ အရောင်၊ အမှုန်များနှင့် အစမ်းကြည့်အဆင့် တစ်ပြိုင်နက် ပြောင်းလဲသည်။ လက်လွှတ်မှသာ အတည်ပြုပြီး လှုပ်ရှားမှု ပယ်ဖျက်ပါက ပြန်လှန်သည်
- Auto ရွေးထားချိန်တွင် ဆွဲရာက အလှဆင်ရုံသာဖြစ်ပြီး မော်ဒယ်ပေးသော Auto ကို ဘယ်တော့မျှ မဖုံးလွှမ်းပါ။ တိကျသောအဆင့် ရွေးလျှင် ကိုယ်တိုင်ထိန်းချုပ်မှု ပြန်ရသည်
- ဆွဲရာခံစားမှု ၄ မျိုး (မြန်/သန့်/ပြည့်/နူးညံ့ snap)၊ အရောင် ၃ မျိုး ကူးပြောင်းမှု၊ အမှုန်ပုံ ၄ မျိုးနှင့် ထပ်ဆင့်နိုင်သော အကျိုးသက်ရောက်မှု ၄ မျိုး
- ကီးဘုတ်ဖြင့် သုံးနိုင်သည် (မြား၊ Home/End)။ ညာကလစ်ဆက်တင်များ ချက်ချင်း အကျိုးသက်ရောက်ပြီး လက်ရှိ client တွင် သိမ်းဆည်းသည်

## အမြန်စတင်ရန်

DSH Desktop: Settings → Plugins → Add Plugin တွင် `dsh-codex-effort-slider` ဟု ထည့်ပါ၊ ထို့နောက် DSH ကို လုံးဝပိတ်ပြီး ပြန်ဖွင့်ပါ။
Windows ZIP: release ZIP ကို တည်တံ့သော ဖိုလ်ဒါသို့ ဖြည်ပြီး `install.cmd` လုပ်ဆောင်ကာ DSH ကို ပြန်ဖွင့်ပါ။
CLI: `dsh plugin --profile tui add dsh-codex-effort-slider`; စမ်းသပ်ချက်: `npm test` (Node 22+)။
ဆက်တင်အတွက် ခလုတ်လျှောပေါ် ညာကလစ်နှိပ်ပါ။ ထိတွေ့မျက်နှာပြင်တွင် ကြာရှည်နှိပ်ခြင်း သို့မဟုတ် ကီးဘုတ်အာရုံစိုက်မှုဖြင့် Shift+F10 လည်း အလုပ်လုပ်သည်။

## စနစ်လိုအပ်ချက်များ

တွေးခေါ်မှုအဆင့်ကို ပံ့ပိုးသော မော်ဒယ်ပါသည့် DeepSeek Harness (Desktop သို့မဟုတ် အခြား profile)။ တီထွင်ရန် Node.js 22+။

## မှတ်ချက်များ

- တပ်ဆင်ပြီးနောက် DSH ကို လုံးဝပိတ်ပြီး ပြန်ဖွင့်ပါ။ တွေးခေါ်မှုအဆင့်ကို ပံ့ပိုးသော မော်ဒယ်များအောက်တွင် ခလုတ်လျှော ပေါ်လာမည်။
- ဤသိုက်မှတ်သည် Microqian2th/dsh-codex-effort-slider (MIT) ၏ fork / သီးခြားခွဲထုတ်မှု ဖြစ်သည်။

## လိုင်စင်နှင့် ကျေးဇူးတင်စကား

[MIT](LICENSE)။ upstream Microqian2th/dsh-codex-effort-slider လည်း MIT ဖြစ်သည်၊ CONTRIBUTORS.md ကို ကြည့်ပါ။

---

အသေးစိတ်၊ ဖန်သားပြင်ဓာတ်ပုံနှင့် နည်းပညာမှတ်ချက်များအတွက် ကြည့်ပါ [အပြည့်အစုံ တရုတ်စာရွက်စာတမ်း](README.md)

