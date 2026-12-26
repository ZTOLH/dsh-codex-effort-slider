[简体中文](README.md) · [English](README.en.md) · [한국어](README.ko.md) · [日本語](README.ja.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Português](README.pt.md) · [Italiano](README.it.md) · [हिन्दी](README.hi.md) · [বাংলা](README.bn.md) · [Bahasa Indonesia](README.id.md) · [اردو](README.ur.md) · [Nigerian Pidgin](README.pcm.md) · [مصرى](README.ar.md) · [मराठी](README.mr.md) · [Tiếng Việt](README.vi.md) · [తెలుగు](README.te.md) · [Kiswahili](README.sw.md) · [Hausa](README.ha.md) · [Türkçe](README.tr.md) · [لہندا پنجابی](README.pa.md) · [தமிழ்](README.ta.md) · [粵語](README.yue.md) · [吳語](README.wuu.md) · [فارسی (ایران)](README.fa.md) · [ไทย](README.th.md) · [ગુજરાતી](README.gu.md) · [ಕನ್ನಡ](README.kn.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Українська](README.uk.md) · [Čeština](README.cs.md) · [Svenska](README.sv.md) · [Dansk](README.da.md) · **Suomi** · [Norsk bokmål](README.nb.md) · [Ελληνικά](README.el.md) · [עברית](README.he.md) · [Română](README.ro.md) · [Magyar](README.hu.md) · [Български](README.bg.md) · [Bahasa Melayu](README.ms.md) · [Filipino](README.tl.md) · [မြန်မာဘာသာ](README.my.md) · [ភាសាខ្មែរ](README.km.md) · [नेपाली](README.ne.md) · [മലയാളം](README.ml.md) · [Azərbaycan](README.az.md) · [Oʻzbekcha](README.uz.md) · [繁體中文](README.zh-TW.md)

# DSH Päättelypanoksen liukusäädin (Codex-tyyli, itsenäinen)

Lisää Codex-tyylisen päättelypanoksen liukusäätimen DeepSeek Harnessin mallivalikkoon. Värit, tähtipöly ja esikatseltu taso seuraavat nuppia vedettäessä, ja vapautettaessa käytetään vain näytettyä tasoa. Oikeaksi napsauttamalla muokkaat teemoja, hiukkasia ja vedon tuntumaa. Tämä repositorio on itsenäinen osa dsh-think-speedistä.

## Pääominaisuudet

- Sijainti, värit, hiukkaset ja esikatselutaso päivittyvät yhdessä vedettäessä; vahvistus vasta vapautettaessa, peruutuksella jos ele keskeytyy
- Kun Auto on valittuna, vetäminen on vain koristeellista eikä koskaan ohita mallin Autoa; konkreettisen tason valinta palauttaa käsin säädön
- 4 vedon tuntumaa (nopea/puhdas/täysi/pehmeä napsahdus), 3-väriliukumat, 4 hiukkasmuotoa ja 4 pinottavaa tehostetta
- Näppäimistösaavutettava (nuolet, Home/End); oikean napsautuksen asetukset astuvat voimaan heti ja tallentuvat nykyiseen asiakkaaseen

## Pikakäynnistys

DSH Desktop: Asetukset → Liitännäiset → Lisää liitännäinen, kirjoita `dsh-codex-effort-slider`, sulje DSH kokonaan ja avaa uudelleen.
Windows ZIP: pura julkaisu-ZIP pysyvään kansioon, aja `install.cmd` ja avaa DSH uudelleen.
CLI: `dsh plugin --profile tui add dsh-codex-effort-slider`; testit: `npm test` (Node 22+).
Oikeaksi napsauta liukusäädintä asetuksia varten; kosketusnäytöllä pitkä painallus tai Shift+F10 näppäimistöfokuksella toimii myös.

## Järjestelmävaatimukset

DeepSeek Harness (Desktop tai muu profiili) mallilla, joka tukee päättelypanosta; Node.js 22+ kehitykseen.

## Huomautukset

- Sulje DSH kokonaan ja avaa uudelleen asennuksen jälkeen; liukusäädin ilmestyy päättelypanosta tukevien mallien alle.
- Tämä repositorio on Microqian2th/dsh-codex-effort-sliderin (MIT) fork / itsenäinen osa.

## Lisenssi ja kiitokset

[MIT](LICENSE); ylävirran Microqian2th/dsh-codex-effort-slider on myös MIT, katso CONTRIBUTORS.md.

---

Kaikki yksityiskohdat, kuvakaappaukset ja tekniset muistiinpanot löytyvät tiedostosta [Täydellinen kiinankielinen dokumentaatio](README.md)

