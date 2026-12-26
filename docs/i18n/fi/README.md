[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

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

[MIT](../../../LICENSE); ylävirran Microqian2th/dsh-codex-effort-slider on myös MIT, katso CONTRIBUTORS.md.

---

Kaikki yksityiskohdat, kuvakaappaukset ja tekniset muistiinpanot löytyvät tiedostosta [Täydellinen kiinankielinen dokumentaatio](../../../README.md)

