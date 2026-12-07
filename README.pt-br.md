[English](./README.md) | [Português](./README.pt-br.md)

# Heurísticas de Avaliação de Documentação Técnica de Software com Foco na Experiência de Desenvolvedor

Este repositório apresenta as **heurísticas de avaliação** — o **artefato** desenvolvido por meio da **Design Science Research (DSR)** em uma dissertação de Mestrado focada na qualidade da documentação técnica de software sob a perspectiva da **Developer Experience (DX)** — juntamente com uma **planilha operacional de avaliação** (disponível em inglês e português) para facilitar sua aplicação prática.

📄 **Artigo Completo da Pesquisa (DOI):** [https://doi.org/10.13140/RG.2.2.23631.52644](https://doi.org/10.13140/RG.2.2.23631.52644)  
📊 **Planilha de Avaliação (Português):** [Baixar `planilha-heuristicas-qualidade-documentacao.xlsx`](./planilha-heuristicas-qualidade-documentacao.xlsx)  
📊 **Assessment Spreadsheet (English):** [Download `quality-documentation-heuristics-spreadsheet.xlsx`](./quality-documentation-heuristics-spreadsheet.xlsx)

---

## Sobre o Artefato
A documentação técnica é um dos principais pontos de contato na jornada da pessoa desenvolvedora. Guiada pela abordagem **DSR**, esta pesquisa propôs e avaliou um artefato composto por **12 heurísticas práticas de avaliação (`DOCH1`–`DOCH12`)** e **93 critérios de verificação**, operacionalizados por meio de uma planilha automatizada. O instrumento foi projetado para diagnosticar gargalos, mensurar a conformidade e orientar melhorias contínuas em documentação de APIs, SDKs, bibliotecas e sistemas de software.

### Público-Alvo
- **Equipes de Engenharia e Technical Writers:** Para auditar, comparar (*benchmark*) e evoluir documentações técnicas existentes.
- **Líderes de Produto e Developer Relations (DevRel):** Para reduzir o atrito no *onboarding* e aprimorar a experiência geral em DX.
- **Pesquisadores e Estudantes:** Como artefato metodológico e instrumento de avaliação para estudos empíricos em Engenharia de Software, Interação Humano-Computador (IHC) e DSR.

---

## Visão Geral das Heurísticas (`DOCH1`–`DOCH12`)

O artefato estrutura a qualidade da documentação técnica em **12 heurísticas** categorizadas por prioridade (**Crítica** ou **Importante**) e mapeadas para fatores específicos de qualidade:

| ID | Heurística | Prioridade | Fator de Qualidade | Critérios |
| :--- | :--- | :--- | :--- | :---: |
| **DOCH1** | Torne a informação fácil de compreender. | Crítica | Legibilidade - Clareza | 5 |
| **DOCH2** | Evite explicações longas e foque no essencial. | Crítica | Legibilidade - Concisão | 4 |
| **DOCH3** | Entregue a jornada de integração e suporte completa. | Crítica | Completeza | 8 |
| **DOCH4** | Entregue a referência técnica e conceitual completa. | Crítica | Completeza | 8 |
| **DOCH5** | Elimine jargões e fale a língua do desenvolvedor. | Crítica | Compreensibilidade | 9 |
| **DOCH6** | Ilustre com exemplos de código e cenários reais. | Crítica | Exemplos de código e Suporte a múltiplos cenários | 11 |
| **DOCH7** | Mantenha o texto em sincronia com a evolução do código. | Crítica | Atualização e Rastreabilidade | 9 |
| **DOCH8** | Elimine barreiras de acesso e facilite o uso. | Crítica | Acessibilidade, Usabilidade, Facilidade de Uso e Formato | 9 |
| **DOCH9** | Estruture o conteúdo e forneça recursos de busca eficientes. | Crítica | Organização e Facilidade de encontrar | 12 |
| **DOCH10** | Enriqueça o aprendizado com recursos visuais e interativos. | Importante | Suporte gráfico e multimídia | 5 |
| **DOCH11** | Seja minucioso e foque nas necessidades reais do desenvolvedor. | Crítica | Precisão, Eficácia, Relevância de conteúdo e Utilidade | 8 |
| **DOCH12** | Mantenha a consistência de estilo. | Importante | Consistência | 5 |

---

## Como Utilizar a Planilha Operacional
1. Baixe o arquivo `.xlsx` no idioma de sua preferência (`planilha-heuristicas-qualidade-documentacao.xlsx` para Português ou `quality-documentation-heuristics-spreadsheet.xlsx` para Inglês).
2. Abra a aba **`Avaliacao_Checklist`** e selecione a documentação técnica alvo da avaliação (por exemplo: guia de início rápido, referência de API, documentação de SDK ou tutorial).
3. Para cada um dos **93 itens de verificação** (`Obrigatório`, `Obrigatório*`, `Desejável` ou `Para API`), selecione o status de conformidade no menu suspenso:
   - **`Sim`** (`1,0` ponto) — Totalmente atendido
   - **`Parcialmente`** (`0,5` ponto) — Parcialmente atendido
   - **`Não`** (`0,0` ponto) — Não atendido
   - **`N/A`** — Não aplicável à documentação avaliada
4. Abra a aba **`Dashboard`** para analisar os resultados automatizados do diagnóstico:
   - **Conformidade Essencial:** Percentual de itens obrigatórios atendidos e **Status de Maturidade** geral (`Inaceitável`, `Aceitável com Restrições` ou `Aprovada`).
   - **Conformidade Geral:** Total de itens aplicáveis, pontuação total obtida e detalhamento do percentual de conformidade por heurística (`DOCH1`–`DOCH12`).

---

## Como Citar Este Trabalho
Se você utilizar este artefato, as heurísticas ou a planilha operacional em artigos acadêmicos, relatórios técnicos ou projetos na indústria, por favor cite:

> **PARRACHO, Thiago**. *Heurísticas de Avaliação de Documentação Técnica de Software com Foco na Experiência de Desenvolvedor*. Dissertação de Mestrado — Universidade Federal do Estado do Rio de Janeiro (UNIRIO), 2026. DOI: `10.13140/RG.2.2.23631.52644`. Disponível em: https://doi.org/10.13140/RG.2.2.23631.52644
