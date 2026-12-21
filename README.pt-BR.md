# Guia de Diagnóstico Industrial

![JavaScript](https://img.shields.io/badge/JavaScript-16324F?style=flat-square) ![PWA](https://img.shields.io/badge/PWA-096B66?style=flat-square) ![Web Speech API](https://img.shields.io/badge/Web_Speech_API-365B89?style=flat-square)

**Demonstração:** PWA local com catálogo sintético.

[English](README.md) · [GitHub Actions](https://github.com/pedrodenadai29/industrial-troubleshooting-guide/actions)

## Visão geral

Progressive Web App (PWA) de demonstração para consulta de orientações genéricas de diagnóstico e solução de problemas em ambientes industriais. O catálogo público contém oito exemplos sintéticos, distribuídos em oito famílias.

## Exemplo ilustrativo

Equipes diferentes podem usar nomes distintos para o mesmo sintoma. O guia oferece dois caminhos para chegar ao roteiro de diagnóstico.

| Situação | Como interpretar |
| --- | --- |
| Família do equipamento conhecida | Abra a família e compare os cartões disponíveis. |
| Apenas um termo do relato disponível | Pesquise o fragmento e confira o contexto dos resultados antes de seguir as perguntas. |

## Demonstração visual

![Prévia de Guia de Diagnóstico Industrial](https://raw.githubusercontent.com/pedrodenadai29/pedrodenadai29/f6f7206f326c75eed7453d5fefc416accbfad204/docs/previews/guia-de-diagnostico.jpg)

## Como investigar um sintoma?

1. Comece pela família do equipamento ou escreva parte do sintoma. A busca considera fragmentos e sinônimos para ordenar os cartões.
2. Abra o cartão que melhor descreve o caso e siga as perguntas do roteiro conforme as observações disponíveis.
3. Se o caso divergir do exemplo, volte à lista e refine a busca. Os exemplos sintéticos servem para explorar o método de diagnóstico.

## Fluxo de trabalho

```mermaid
flowchart TD
    A["Família"] --> C["Cartões"]
    B["Termo de busca"] --> C
    C --> D["Roteiro"]
    E["Observações"] --> D
```

**Para explorar o código** · [index.html](index.html)

## Funcionalidades

- Catálogo de diagnósticos e fluxos de orientação.
- Navegação por famílias e cartões.
- Busca por fragmentos e sinônimos, com classificação dos resultados.
- Reconhecimento de voz pela Web Speech API, quando suportado.
- Temas claro/escuro e interface responsiva.
- PWA com manifesto, Service Worker, cache do app shell e atualização controlada.

## Tecnologias

HTML5, CSS3, JavaScript, Service Worker, Cache API, Web App Manifest, Web Speech API e biblioteca Lucide local. Não há backend ou banco de dados dedicado.

## Execução local

Requer navegador moderno e Python instalado. No Windows, execute `iniciar-servidor-facchini-multissistemas.bat`. O servidor utiliza somente `127.0.0.1`. Para testar a instalação PWA e o Service Worker, utilize `localhost` ou HTTPS.

## Segurança e privacidade

O catálogo foi substituído por exemplos sintéticos. Não inclua nomes de sistemas internos, códigos de máquinas, ordens de produção, endereços de rede, SSIDs, senhas, chamados corporativos ou dados pessoais. As orientações são exemplos de demonstração e não substituem procedimentos oficiais, análise técnica ou autorização operacional.

## Estrutura

- `index.html`: estrutura e inicialização.
- `style.css`: identidade visual, temas e responsividade.
- `script.js`: catálogo sintético, busca, filtros e interações.
- `sw.js`: cache e ciclo de vida da PWA.
- `manifest.json`: metadados de instalação.
- `favicon.svg`: ícone genérico.
- `lucide.min.js`: biblioteca de ícones local.
