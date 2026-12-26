[简体中文](README.md) · [English](README.en.md) · [한국어](README.ko.md) · [日本語](README.ja.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · **Português** · [Italiano](README.it.md) · [हिन्दी](README.hi.md) · [বাংলা](README.bn.md) · [Bahasa Indonesia](README.id.md) · [اردو](README.ur.md) · [Nigerian Pidgin](README.pcm.md) · [مصرى](README.ar.md) · [मराठी](README.mr.md) · [Tiếng Việt](README.vi.md) · [తెలుగు](README.te.md) · [Kiswahili](README.sw.md) · [Hausa](README.ha.md) · [Türkçe](README.tr.md) · [لہندا پنجابی](README.pa.md) · [தமிழ்](README.ta.md) · [粵語](README.yue.md) · [吳語](README.wuu.md) · [فارسی (ایران)](README.fa.md) · [ไทย](README.th.md) · [ગુજરાતી](README.gu.md) · [ಕನ್ನಡ](README.kn.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Українська](README.uk.md) · [Čeština](README.cs.md) · [Svenska](README.sv.md) · [Dansk](README.da.md) · [Suomi](README.fi.md) · [Norsk bokmål](README.nb.md) · [Ελληνικά](README.el.md) · [עברית](README.he.md) · [Română](README.ro.md) · [Magyar](README.hu.md) · [Български](README.bg.md) · [Bahasa Melayu](README.ms.md) · [Filipino](README.tl.md) · [မြန်မာဘာသာ](README.my.md) · [ភាសាខ្មែរ](README.km.md) · [नेपाली](README.ne.md) · [മലയാളം](README.ml.md) · [Azərbaycan](README.az.md) · [Oʻzbekcha](README.uz.md) · [繁體中文](README.zh-TW.md)

# Controle de esforço de raciocínio DSH (versão Codex independente)

Adiciona um controle deslizante de esforço de raciocínio estilo Codex ao menu de modelos do DeepSeek Harness. Ao arrastar, cores, poeira estelar e nível pré-visualizado mudam juntos; só o nível visível é aplicado ao soltar. Botão direito personaliza paleta, partículas e sensação. Versão separada do dsh-think-speed.

## Recursos principais

- Posição, cor, partículas e nível prévio sincronizados ao arrastar; confirma só ao soltar e desfaz se o gesto for cancelado
- Com Auto selecionado, arrastar é apenas decorativo e não sobrescreve o Auto do modelo; escolher um nível concreto restaura o ajuste manual
- 4 sensações de arraste, gradientes de 3 cores, 4 formatos de partículas e 4 efeitos acumuláveis
- Acessível por teclado (setas, Home/End); ajustes por botão direito aplicam-se na hora e persistem

## Início rápido

DSH Desktop: Configurações → Plugins → Adicionar plugin, digite `dsh-codex-effort-slider` e reinicie o DSH por completo.
Windows ZIP: extraia o ZIP numa pasta permanente, execute `install.cmd` e reinicie o DSH.
CLI: `dsh plugin --profile tui add dsh-codex-effort-slider`; testes: `npm test` (Node 22+).
Botão direito no controle abre ajustes; toque prolongado ou Shift+F10 no teclado também funcionam.

## Requisitos

DeepSeek Harness com modelo que suporte níveis de esforço de raciocínio; Node.js 22+ para desenvolvimento.

## Observações

- Encerre e reabra o DSH por completo após instalar; o controle aparece em modelos compatíveis.
- Este repositório é um fork / versão separada de Microqian2th/dsh-codex-effort-slider (MIT).

## Licença e créditos

[MIT](LICENSE); o projeto original Microqian2th/dsh-codex-effort-slider também é MIT, ver CONTRIBUTORS.md.

---

Para detalhes completos, capturas de tela e notas técnicas, consulte [Documentação completa em chinês](README.md)
