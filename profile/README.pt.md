[EN](./README.md)  |  [PT](./README.pt.md)

[![License](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](LICENSE)
[![Maintenance](https://img.shields.io/badge/Maintained%3F-yes-green.svg)](https://github.com/AnchorPrice)

# AnchorPrice

**Laboratório de Pesquisa em Inteligência de Preços & Análise Dimensional de Consumo**

O **AnchorPrice** investiga a engenharia de sistemas automatizados para análise de preços — viabilizando a coleta, normalização e comparação dimensional de preços de produtos a partir de dados públicos e de varejo (etiquetas, embalagens, catálogos, APIs de e-commerce).

Esta é uma pesquisa independente focada em:
- 📊 **Inteligência de Preços (PRICEINT)**: Análise sistemática de como preços são apresentados, percebidos e distorcidos em contextos de consumo.
- 🏢 **Extração de dados de preço**: Coleta e normalização de preços, quantidades, unidades e embalagens a partir de fontes heterogêneas.
- 🔗 **Correlação dimensional**: Conversão de preços para unidades fundamentais (preço por ml, por g, por unidade) para permitir comparação real entre produtos.
- 🛡️ **Inteligência reproduzível**: Protocolos que garantem transparência, verificabilidade e rigor metodológico.
- ⚙️ **Pipelines resilientes**: Sistemas projetados para monitoramento de longo prazo apesar de mudanças de formato, limites de taxa ou medidas anti-scraping.

O resultado é duplo: ferramentas funcionais de código aberto para inteligência de preços e os insights científicos derivados de sua construção.

> *"O preço real só aparece quando a unidade é revelada."*

## :microscope: Questões de Pesquisa

As investigações atuais exploram:

- Como projetar abstrações unificadas para extração de dados de preço em fontes heterogêneas (APIs REST, scrapers HTML, feeds estruturados, catálogos em PDF, etiquetas físicas)?
- Como o marketing explora a percepção numérica humana (quantidades peculiares como 742 ml, 246 ml, preços ancorados, formatos fracionados) para dificultar a comparação real de preços?
- Qual é o custo real (acurácia, atualidade, detecção de viés, manutenção) de pipelines automatizados de inteligência de preços?
- Como converter preços para unidades fundamentais (regra de três dimensional) de forma confiável, incluindo unidades compostas, densidades e embalagens não padronizadas?
- Quais sinais de preço indicam tendências de mercado (inflação de gôndola, shrinkflation, âncoras promocionais, pressão de custo)?
- Sistemas de inteligência de preços conseguem sobreviver a falhas de fonte (mudanças de formato, restrições de acesso, remoções) por meio de degradação graciosa e mecanismos de fallback?
- Como os mercados regionais diferem em disponibilidade e estrutura de dados de preço, e quais adaptações as comparações entre economias exigem?

As linhas de pesquisa detalhadas estão documentadas no `RESEARCH.md` de cada repositório.

## :bulb: Projetos

**Status e roadmaps** são mantidos no [**AnchorPrice GitHub Projects**](https://github.com/orgs/AnchorPrice/projects).

Cada repositório é a **única fonte de verdade** para sua ferramenta:
- 📋 Documentação central e protocolos de inteligência
- 🔍 Matriz de cobertura de fontes (badges para varejistas, regiões, tipos de dados)
- 🗂️ Issues e discussões de pesquisa
- 🌐 Documentação multilíngue (`README.pt.md`, `README.es.md`, etc.)

## :handshake: Colaboração

Esta pesquisa se beneficia do engajamento com economistas, analistas de consumo, cientistas de dados, pesquisadores de defesa do consumidor e defensores de dados abertos.

| Recurso | Propósito |
|----------|---------|
| [**CONTRIBUTING.md da Organização**](CONTRIBUTING.md) | Diretrizes gerais para engajamento com o AnchorPrice |
| **CONTRIBUTING.md do Repositório** | Fluxos de colaboração específicos da ferramenta |
| **Issues com a tag `research`** | Discussões sobre metodologias de inteligência de preços |
| **Issues com a tag `good first issue`** | Pontos de entrada para novos contribuidores |

:globe_with_meridians: **Multilíngue**: A documentação principal está disponível em português, espanhol e inglês — procure arquivos `.pt.md`, `.es.md` ao lado das versões em inglês.

## :link: Iniciativas de Pesquisa Relacionadas

Estas organizações exploram aspectos complementares de engenharia de software e coleta de inteligência:

| Organização | Foco |
|--------------|-------|
| [**ValueScan**](https://github.com/ValueScan) | Aquisição de dados via scanner, câmera de celular e sensores — a camada de captura física que alimenta a análise dimensional de preços. |
| [**EconObs**](https://github.com/EconObs) | Inteligência Financeira & Observação Econômica — indicadores macrofinanceiros e correlação entre fontes. |

Juntas, elas formam uma investigação mais ampla sobre sistemas de inteligência resilientes e interdomínios, abrangendo **preços e consumo**, **mercados de trabalho**, **sistemas financeiros** e **automação de infraestrutura**.

## :pushpin: Ritmo & Contexto

Pesquisa independente, conduzida paralelamente ao trabalho profissional. As atualizações são pragmáticas, não performáticas. Contribuições alinhadas às questões de pesquisa são bem-vindas.

## :balance_scale: Licença

Código: Apache 2.0
Documentação: CC BY 4.0

<br />

---

<div align="center">
  <a href="https://github.com/AnchorPrice"><img alt="Static Badge" src="https://img.shields.io/badge/-GitHub?style=social&logo=github&logoSize=auto&label=AnchorPrice&link=https%3A%2F%2Fgithub.com%2FAnchorPrice"></a>
  <a href="https://gitlab.com/AnchorPrice"><img alt="Static Badge" src="https://img.shields.io/badge/-GitLab?style=social&logo=gitlab&logoSize=auto&label=AnchorPrice&link=https%3A%2F%2Fgitlab.com%2FAnchorPrice"></a>
</div>
