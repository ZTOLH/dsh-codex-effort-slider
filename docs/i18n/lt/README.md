[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# DSH Įtampa ir veikimo slidinys (Codex stilis)

Prideda Codex stilio įtampą ir veikimo slidinį į DeepSeek Harness modelio meniu. Spalvos, šviesos ir matomos lygmenų reakcijos seka slidinio judėjimą, o tik rodymo lygis pritaikomas išleidimo metu. Kairės spalvos naudojant žymės pakeitimo funkciją. Šis repozitorius turi atskirą versiją nuo dsh-think-speed.

## Įvairūs požymiai

- Posiscija, spalva, dažniai ir matomos lygos atnaujinamos kartu judant; atnaujinta tik išleidimo metu, su atgalinimu, jei veiksmas pašalinamas
- Kai pasirinkta „Automatinis“, judėjimas yra tik dekoratyvus ir niekada nesikeičia modelio įsijungusio automatinio režimo; pasirinkus konkrečią lygį, atgaunama rankinių valdymo galimybę
- 4 judėjimo šeimos (greitas / švarus / pilnas / švelnus įklijuojantis), 3 spalvų graduojantys, 4 dažnių formos ir 4 stebėjimo efektai
- Klaviatūros prieigos (arba, Pradžia/Galutinė); kairės spalvos nustatymai veikia iškart ir išsaugomi esamame kliente

## Greitas pradžia

DSH Desktop: Nustatymai → Pluginai → Pridėti pluginą, įveskite `dsh-codex-effort-slider`, tada pilnai išjunkite ir atidarykite DSH.
Windows ZIP: ištraukite išleidimo ZIP failą į nustatytą katalogą, paleiskite `install.cmd`, tada atidarykite DSH.
Klaviatūros komanda: `dsh plugin --profile tui add dsh-codex-effort-slider`; testai: `npm test` (Node 22+).
Paspausk į šoninį mygtuką slidinio nustatymams; ilgai paspausk, jei naudoji ekrano kontaktą arba spausk Shift+F10 su klaviatūros fokusu.

## Reikalavimas

DeepSeek Harness (kompiuterinis ar kitas profilių) su modeliu, kuris palaiko minties veiksmus; Node.js 22+ naudojamas kūrimui.

## Pastabos

- Pilnai išjunk ir atidaryk DSH po įdiegimo; slidinys pasirodo modelių sąraše, kurie palaiko minties veiksmus.
- Šis repositorius yra forkas / atskirta versija Microqian2th/dsh-codex-effort-slider (MIT).

## Licencijos ir kreditai

[MIT](../../../LICENSE); viršutinė Microqian2th/dsh-codex-effort-slider taip pat yra MIT, žiūrėk CONTRIBUTORS.md.

---

Daugiau informacijos, ekrano nuotraukų ir išsamios dokumentacijos galima rasti [Visas paprastesnis kinų kalbos skaitymas](../../../README.md)

