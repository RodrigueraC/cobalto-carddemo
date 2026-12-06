# Cobalto · diagnóstico do CardDemo

> **Cobalto** é um pipeline de diagnóstico de sistemas COBOL para migração. Ele lê o fonte exportado
> do mainframe e entrega um diagnóstico em que **cada afirmação aponta para arquivo e linha** e foi
> **conferida automaticamente contra o fonte**.

Este repositório mostra o resultado do Cobalto sobre o
[CardDemo](https://github.com/aws-samples/aws-mainframe-modernization-carddemo), o sistema COBOL
de referência da AWS para modernização de mainframe. O diagnóstico completo está em
[`diagnostico/report.md`](diagnostico/report.md).

|   |   |
|---|---|
| **Programas COBOL analisados** | 44 (22.904 linhas + 9.573 em copybooks) |
| **Regras de negócio documentadas** | 824, todas verificadas no fonte |
| **Citações ao fonte** | 2.368, 100% conferidas |
| **Parágrafos explicados** | 871 de 871 (100%) |
| **Linhas do mapa de risco explicadas** | 180 de 180 (100%) |
| **Layouts conferidos com IDCAMS/DBD** | 89 de 89, sem divergência |

---

## Sumário

- [O problema](#o-problema)
- [O que o Cobalto faz](#o-que-o-cobalto-faz)
- [Como funciona](#como-funciona)
- [Resultados no CardDemo](#resultados-no-carddemo)
- [O futuro do projeto](#o-futuro-do-projeto)
- [Conteúdo deste repositório](#conteúdo-deste-repositório)
- [Créditos e licença](#créditos-e-licença)

---

## O problema

Sistemas COBOL ainda processam boa parte das transações de bancos, seguradoras e governo. Migrá-los
é caro e arriscado, e o risco começa antes da primeira linha convertida: **ninguém sabe ao certo o
que o sistema faz**. A documentação está desatualizada, quem escreveu o código já saiu, e as regras
de negócio estão espalhadas em milhares de parágrafos, copybooks, jobs e transações.

A fase de assessment, em que uma consultoria mapeia o sistema antes de migrar, costuma levar meses
de trabalho manual. Ferramentas de IA aceleram, mas trazem outro problema: **como confiar no que a
IA escreveu sobre um sistema crítico?**

## O que o Cobalto faz

O Cobalto produz o diagnóstico da Fase 1 de uma migração, de forma reproduzível e verificável:

- **Tudo é rastreável.** Cada número, dependência, risco e regra aponta para arquivo e linha do
  fonte.
- **A IA não tem a última palavra.** A IA é usada para uma única tarefa, descrever as regras de
  negócio. Todo o resto vem de análise estática, e cada regra escrita pela IA passa por uma
  verificação determinística: a citação precisa existir no fonte, literalmente, nas linhas
  indicadas, e os campos e parágrafos mencionados precisam existir.
- **Nada fica de fora.** Cobertura de 100% não é uma meta, é uma checagem: todo parágrafo e toda
  linha de risco tem uma regra verificada, uma classificação técnica feita sem IA ou uma
  justificativa com citação conferida dentro do próprio trecho. O que não fecha aparece como
  pendência, não some.
- **O que falta é dito.** O que não está no fonte (opções de compilação, programas sem fonte,
  acesso a ambiente de teste) vira uma lista de pedidos ao cliente, com o motivo de cada um.

## Como funciona

```
 fonte do mainframe
        │
        ▼
 ┌──────────────┐   ┌──────────────┐   ┌──────────────┐   ┌──────────────┐
 │ 1. Inventário│──▶│ 2. Fatos     │──▶│ 3. Grafo de  │──▶│ 4. Mapa de   │
 │ tipos, EBCDIC│   │ definições e │   │ dependências │   │ risco        │
 │ duplicados   │   │ referências  │   │ e análises   │   │              │
 └──────────────┘   └──────────────┘   └──────────────┘   └──────────────┘
                                                                 │
        ┌────────────────────────────────────────────────────────┘
        ▼
 ┌──────────────┐   ┌───────────────────────────────┐   ┌──────────────┐
 │ 5. Dicionário│──▶│ 6. Regras de negócio          │──▶│ Relatório    │
 │ de dados     │   │ IA ──▶ verificação sem IA     │   │ consolidado  │
 │ (IDCAMS/DBD) │   │ lacunas ──▶ complemento       │   │              │
 └──────────────┘   └───────────────────────────────┘   └──────────────┘
```

| Etapa | O que produz |
|---|---|
| **1. Inventário** | cada arquivo classificado (programa, copybook, JCL, BMS, CSD, DDL, DBD, PSB, dados...), codificação (ASCII/EBCDIC/binário), duplicados e extensões que mentem sobre o conteúdo |
| **2. Fatos** | definições e referências com arquivo e linha: CALL, XCTL/LINK, COPY, EXEC SQL, DL/I, MQ, arquivos, DDs, transações |
| **3. Grafo** | dependências entre programas, jobs, transações e dados; quem grava cada arquivo; ilhas; lacunas do agendador; ondas de migração por dependência |
| **4. Risco** | nota por programa a partir de fatores medidos (COMP-3 com aritmética, REDEFINES, GO TO, SQL dinâmico, tamanho, acoplamento...), cada fator com o local no fonte |
| **5. Dicionário de dados** | layouts com posição e tamanho de cada campo, conferidos com o `DEFINE CLUSTER` do IDCAMS, com os DBDs do IMS e com o catálogo (LISTCAT) quando existe |
| **6. Regras de negócio** | a IA lê cada programa com seus copybooks e devolve regras com citação literal; a verificação confere cada citação e mede a cobertura; as lacunas passam por uma rodada de complemento, até cada trecho estar explicado |
| **Relatório** | sumário executivo, arquitetura, riscos, dados, regras, plano de migração em ondas e pendências para a Fase 2 |

A verificação é o que diferencia o Cobalto. Uma regra só recebe o status **verificada** se toda
citação conferir com o fonte. Citação deslocada ou campo inexistente gera **ressalva**, e citação
que não existe gera **rejeição**. Uma resposta da IA com erro é descartada e refeita, nunca
corrigida à mão. No CardDemo a verificação pegou, por exemplo, uma citação que apontava para a
linha 23 com o texto da linha 24. A resposta foi refeita e passou.

## Resultados no CardDemo

O relatório completo está em [`diagnostico/report.md`](diagnostico/report.md). Alguns destaques:

**O sistema.** 325 arquivos: 44 programas COBOL (16 batch, 25 online CICS, 2 subprogramas), 2
programas Assembler, 56 jobs, 25 transações CICS, 21 mapas BMS, 16 arquivos VSAM, 3 tabelas DB2
e 3 segmentos IMS. Integrações com CICS, DB2, IMS DL/I e MQ.

**Regras de negócio.**

| Métrica | Resultado |
|---|---|
| Regras documentadas | 824, todas com status *verificada* (0 com ressalvas, 0 rejeitadas) |
| Citações literais ao fonte | 2.368 de 2.368 conferidas |
| Parágrafos | 871: 531 com regra verificada, 261 técnicos (classificados sem IA), 79 com justificativa verificada, **0 sem explicação** |
| Linhas apontadas pelo mapa de risco | 180: 109 citadas por regras, 71 justificadas, **0 sem explicação** |

**Riscos.**

| Crítico | Alto | Médio | Baixo |
|:---:|:---:|:---:|:---:|
| 3 | 9 | 19 | 15 |

Os 3 críticos (COACTUPC, COTRTLIC, COTRTUPC) concentram a revisão humana. Quatro arquivos são
gravados por mais de um programa, e os programas que gravam neles precisam migrar juntos.

**Dados.** 90 layouts no dicionário, com 89 de 89 conferências contra IDCAMS e DBD sem divergência
(2 com efeito de truncamento que a conversão precisa reproduzir). O catálogo VSAM confirma chaves e
tamanhos.

**Plano.** Ondas de migração por dependência, com um piloto sugerido de 13 programas batch sem
dependências e com regras já verificadas.

**Pendências para a Fase 2**, identificadas pelo próprio diagnóstico:

- **Opções de compilação** (TRUNC, ARITH, NUMPROC): ausentes do fonte. Em 21 programas o
  resultado da aritmética decimal depende delas.
- **Fonte ausente**: o programa COCRDSEC é referenciado, mas não veio no fonte.
- **Ambiente de teste (LPAR)**: necessário para capturar as saídas de referência que vão provar a
  equivalência da versão convertida.

## O futuro do projeto

O diagnóstico é a Fase 1. O objetivo do Cobalto é levar a mesma ideia de **verificação antes de
confiança** para a migração inteira:

- **Fase 2: conversão COBOL → Java guiada pelas regras.** Cada regra verificada vira uma
  especificação rastreável até o fonte, e o código gerado é rastreável até a regra.
- **Equivalência comprovada.** Saídas de referência capturadas no ambiente original funcionam como
  oráculo, e a versão convertida só é aceita se reproduzir o mesmo resultado, byte a byte nos
  arquivos e centavo a centavo nos cálculos.
- **Aritmética e dados fiéis.** Tratamento explícito de COMP-3, binário, REDEFINES, truncamento e
  arredondamento conforme as opções de compilação, e conversão EBCDIC → relacional com
  reconciliação.
- **Migração em ondas.** O piloto começa pelos programas batch de menor risco, com cada onda
  dependendo só das anteriores.
- **Confidencialidade.** O pipeline pode rodar no ambiente do cliente, com a IA acessada pela nuvem
  que ele já usa, sem o fonte sair do perímetro.

O projeto está em desenvolvimento ativo. Consultorias e equipes de modernização interessadas em
um piloto podem entrar em contato pelas issues deste repositório.

## Conteúdo deste repositório

```
diagnostico/
  report.md     relatório de diagnóstico gerado pelo Cobalto
carddemo/       fonte do CardDemo analisado (cópia sem alterações; ver abaixo)
```

Os caminhos citados no relatório (por exemplo `app/cbl/CBACT04C.cbl:212`) são relativos à pasta
`carddemo/`. O relatório também menciona anexos (JSON de apoio e um documento detalhado por
programa) que não estão publicados aqui. Eles podem ser enviados sob demanda.

O código do pipeline Cobalto não faz parte deste repositório.

## Créditos e licença

O CardDemo é um projeto da Amazon Web Services, distribuído sob a
[Apache License 2.0](carddemo/LICENSE). A pasta `carddemo/` é uma cópia sem alterações do
repositório oficial
[aws-samples/aws-mainframe-modernization-carddemo](https://github.com/aws-samples/aws-mainframe-modernization-carddemo),
no commit `59cc6c2`, e mantém o [LICENSE](carddemo/LICENSE) e o [NOTICE](carddemo/NOTICE)
originais.

O relatório em `diagnostico/` foi gerado pelo Cobalto. Todos os direitos reservados.
