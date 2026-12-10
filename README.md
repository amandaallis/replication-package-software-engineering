# Pacote de replicação --- Revisão rápida da literatura

## 1. Identificação do estudo

**Título:** Uma Revisão Rápida da Literatura sobre a Qualidade e a
Efetividade de Testes Unitários Gerados por LLMs em Comparação com
Testes Humanos

**Objetivo geral:** Analisar como a literatura científica compara testes
unitários gerados por Large Language Models (LLMs) e testes
desenvolvidos por seres humanos, identificando suas diferenças,
vantagens, limitações e os critérios utilizados para essa avaliação.

**Tipo de estudo:** Revisão rápida da literatura.

## 2. Fontes de busca

### 2.1 Busca exploratória

Antes da busca formal, foi realizada uma pesquisa exploratória e
informal na plataforma ScienceDirect (LeapSpace), com o objetivo de
identificar trabalhos potencialmente relevantes, conhecer a terminologia
utilizada na área e auxiliar na construção da string de busca.


### 2.2 Busca formal

-   **Base de dados:** Scopus.
-   **Quantidade de resultados retornados:** 337 registros.
-   **String de busca:**

``` text
( "unit test" OR "unit tests" OR "unit testing" OR "unit test generation" OR "test case generation" ) AND ( "large language model" OR "large language models" OR LLM OR LLMs OR GPT OR ChatGPT OR "AI-generated" OR "LLM-generated" OR "language model-based" ) AND ( human OR humans OR developer OR developers OR programmer OR programmers OR manual OR "human-written" OR "human-generated" OR "human-authored" OR "developer-written" OR "developer-written tests" OR "human baseline" OR "human-written tests" OR "manually written" )
```

**Como reproduzir:** acessar a Scopus, inserir a string acima no campo
de busca apropriado e executar a consulta. O número de resultados pode
variar ao longo do tempo em razão da atualização da base. Para uma
reprodução mais fiel, registrar a data da consulta e, se possível,
exportar os registros retornados.

## 3. Critérios de seleção

Foram considerados relevantes os estudos que investigam a geração de
testes unitários com LLMs e apresentam comparação com testes
desenvolvidos por pessoas ou uma referência humana pertinente à
avaliação.

### 3.1 Critérios de inclusão

-   Estudos que investigassem a geração de testes unitários utilizando Large Language Models;
-   Estudos que avaliassem algum aspecto da qualidade ou efetividade dos testes gerados, como cobertura de código,      detecção de defeitos, correção das asserções ou capacidade de execução;
-   Estudos que apresentaram comparação entre testes gerados por LLMs e testes desenvolvidos por seres humanos.


### 3.2 Critérios de exclusão

-   Estudos que não abordem testes unitários.
- Estudos que não utilizassem LLMs para a geração de testes;
- Estudos cujo texto completo não estivesse disponível;
- Estudos publicados em idiomas diferentes do inglês ou português;
- Estudos que não apresentaram comparação com testes desenvolvidos por seres humanos.


## 4. Estudos identificados

Para manter a rastreabilidade, os estudos estão separados conforme a
forma como foram identificados. A classificação abaixo registra as
informações fornecidas durante a elaboração do trabalho; ela não
substitui a conferência dos registros exportados da Scopus.

### 4.1 Estudos inicialmente identificados na pesquisa exploratória e que também retornaram na busca formal

1.  **On the Diffusion of Test Smells in LLM-Generated Unit Tests**
2.  **Impact of Code Context and Prompting Strategies on Automated Unit
    Test Generation with Modern General-Purpose Large Language Models**
3.  **Unit Testing Past vs. Present: Examining LLMs' Impact on Defect
    Detection and Efficiency**
4.  **How Students Use Generative AI for Software Testing: An
    Observational Study**
5.  **A Formal Trustworthiness Construct for Large Language Model-Based
    Test Generation: A Multidimensional Index Empirically Evaluated
    Through a Multi-Agent Study**

### 4.2 Estudos adicionados posteriormente

Os trabalhos abaixo foram adicionados depois da primeira identificação.
A origem específica de cada inclusão (busca exploratória, busca
complementar, referências de outros estudos ou outra fonte) deve ser
registrada na planilha de seleção.

6.  **PALM: Synergizing Program Analysis and LLMs to Enhance Rust Unit
    Test Coverage**
7.  **Correct According to Whom? Auditing What LLM-Generated Tests
    Actually Check**
8.  **Evaluating AI Reasoning and Prompt Engineering in Automated Test
    Case Generation: A Comparative Study of GPT-4o, O1 Models, and Human
    QA**
9.  **Understanding the Effect of Agentic Iteration on LLM-Based Unit
    Test Generation: A Comparison with Human-Written Tests Using
    Mutation Testing**


## 5. Informações extraídas dos estudos

Para cada artigo incluído, recomenda-se registrar as seguintes
informações:

  -----------------------------------------------------------------------
  Campo                               Informação a registrar
  ----------------------------------- -----------------------------------
  Título                              Título completo do estudo.

  Descrição do artigo                 Objetivo, problema investigado e
                                      desenho experimental.

  Métricas                            Métricas utilizadas para avaliar os
                                      testes, como cobertura, mutation
                                      score, compilação, detecção de
                                      defeitos e test smells.

  LLM adotada                         Modelos e versões utilizados.

  Forma de treinamento                Indicar se houve fine-tuning ou se
                                      foram utilizadas estratégias de
                                      prompting, contexto ou iteração.

  Base de dados                       Projetos, benchmarks, repositórios
                                      ou conjuntos de testes utilizados.

  Resultados detalhados               Resultados quantitativos e
                                      qualitativos, priorizando a
                                      comparação entre testes gerados por
                                      LLMs e testes humanos. Registrar
                                      também quantidade de testes,
                                      participantes ou desenvolvedores,
                                      quando informado.

  Limitações                          Limitações apontadas pelos autores
                                      e restrições observadas no
                                      experimento.
  -----------------------------------------------------------------------

## 6. Questões de pesquisa relacionadas à extração

A análise dos artigos deve fornecer evidências para responder às
seguintes questões:

1.  Quais estudos empíricos comparam testes unitários gerados por LLMs
    com testes desenvolvidos por seres humanos?
2.  Quais métricas são utilizadas para avaliar a qualidade e a
    efetividade dos testes?
3.  Quais evidências são apresentadas em relação à detecção de bugs e à
    correção das asserções?
4.  Qual é o esforço e o tempo envolvidos na criação, revisão e correção
    dos testes gerados por LLMs e desenvolvidos por humanos?
5.  Quais são as limitações identificadas no uso de LLMs e nos testes
    desenvolvidos por seres humanos, bem como as questões que permanecem
    em aberto?

## 8. Fluxo de replicação

Para reproduzir e auditar o estudo:

1.  Acessar a Scopus.
2.  Executar a string de busca registrada na Seção 2.2.
3.  Registrar a data da busca e a quantidade de resultados retornados.
4.  Exportar os registros recuperados, preservando os metadados
    disponíveis (título, autores, ano, DOI e resumo).
5.  Aplicar os critérios de inclusão e exclusão aos registros.
6.  Registrar cada decisão de inclusão ou exclusão e sua justificativa.
7.  Identificar separadamente os estudos encontrados por busca
    exploratória ou adicionados por outras estratégias.
8.  Obter e ler o texto completo dos estudos selecionados.
9.  Preencher a planilha de extração de dados descrita na Seção 5.
10. Sintetizar os resultados por questão de pesquisa, distinguindo
    comparações diretas com humanos de comparações indiretas ou de uso
    de benchmarks humanos.

## 9. Materiais para acompanhar:

-   `README.md` --- protocolo e instruções de replicação.
-   `scopus_results.csv` --- exportação dos 337 registros,
-   `Matriz de Extração de Dados dos Artigos`
