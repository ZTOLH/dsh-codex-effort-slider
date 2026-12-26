[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · **Português** · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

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

[MIT](../../../LICENSE); o projeto original Microqian2th/dsh-codex-effort-slider também é MIT, ver CONTRIBUTORS.md.

---

Para detalhes completos, capturas de tela e notas técnicas, consulte [Documentação completa em chinês](../../../README.md)
