# Diagnóstico do sistema `carddemo`

|  |  |
|---|---|
| Fonte analisado | 325 arquivos |
| Impressão digital do fonte | `087659d8c201a2db` (SHA-256 de caminhos e conteúdos) |
| Gerado em | 2026-12-06T22:56:00+00:00 |
| Ferramenta | pipeline_cobol 0.1.0 |

Todos os números deste relatório saem da análise estática do fonte e trazem arquivo e linha nos anexos. A única parte feita com IA é a documentação das regras de negócio (seção 7), e cada regra passou por verificação automática contra o fonte.

## 1. Sumário executivo

O sistema tem **44 programas COBOL** (22.904 linhas de código, mais 9.573 em 65 copybooks): 16 batch, 25 online (CICS) e 2 subprogramas. Há 2 programas Assembler, 56 jobs, 25 transações CICS, 21 mapas BMS, 16 arquivos VSAM, 3 tabelas DB2 e 3 segmentos IMS. Integrações: CICS em 25, DB2 (SQL) em 4, IMS DL/I em 7, MQ em 3.

**Achados principais**

- 3 programas em risco crítico (COACTUPC, COTRTLIC, COTRTUPC); concentram a revisão humana.
- 4 arquivos/tabelas gravados por mais de um programa (AWS.M2.CARDDEMO.ACCTDATA.VSAM.KSDS, AWS.M2.CARDDEMO.TRANSACT.VSAM.KSDS, AWS.M2.CARDDEMO.USRSEC.VSAM.KSDS, ...): os escritores migram juntos ou com operação paralela.
- Programa referenciado sem fonte: COCRDSEC.
- Opções de compilação ausentes nos fontes: o resultado da aritmética decimal depende delas.
- Dicionário de dados: 90 layouts; 89 de 89 conferências com IDCAMS/DBD sem divergência (2 com efeito de truncamento a reproduzir).
- Catálogo VSAM (LISTCAT de 09/01/22): 697 registros em 10 clusters; chaves e tamanhos batem com o IDCAMS.
- CBPAUP0C R11: Exclusão do resumo sem autorizações aprovadas restantes (verificado no fonte).
- CBTRN03C R12: Fechamento no fim do arquivo: soma extra do último valor, total de página e total geral (verificado no fonte).
- COACTVWC R07: Reentrada: validar a entrada e, se válida, consultar a conta (verificado no fonte).
- COACTVWC R16: Conta ausente no mestre: erro, mas a leitura do cliente continua (verificado no fonte).
- COCRDLIC R36: Mensagem informativa de instrução e mensagem de erro na tela (verificado no fonte).
- CODATE01 R03: Falha no RETRIEVE do gatilho (verificado no fonte).
- COPAUA0C R24: Acumuladores do resumo para pedido recusado (verificado no fonte).
- COTRN02C R10: Limpeza dos campos de dados quando já há erro (verificado no fonte).
- CSUTLDTC R09: Campo da data testada sobrescrito com a estrutura de string variável (verificado no fonte).

**Risco por programa**

| Crítico | Alto | Médio | Baixo |
|---|---|---|---|
| 3 | 9 | 19 | 15 |

**Pendências que bloqueiam a Fase 2**

- **Opções de compilação**: nenhuma CBL/PROCESS nos fontes; 21 programas têm aritmética decimal ou binária que depende de TRUNC/ARITH/NUMPROC. Coletar das listagens de compilação.
- **Fonte ausente: COCRDSEC**: programa sem fonte (1 referência(s))
- **Acesso à LPAR de teste**: necessário para capturar as referências (oráculo) da Fase 2. É o item mais burocrático: começar já.

**Piloto sugerido:** `CBACT02C`, `CBACT03C`, `CBCUS01C`, `COBTUPDT`, `PAUDBLOD`, `CBEXPORT`, `CBIMPORT`, `CBTRN03C`, `DBUNLDGS`, `PAUDBUNL`, `CBACT04C`, `CBPAUP0C`, `CBTRN02C` (batch, sem dependências, regras já documentadas e verificadas).

## 2. Inventário

| Tipo | Arquivos | Linhas de código | Linhas totais |
|---|---|---|---|
| Programa COBOL | 44 | 22.904 | 30.175 |
| Copybook | 62 | 9.573 | 10.651 |
| Mapa BMS | 21 | 5.324 | 5.756 |
| Listagem (LISTCAT/relatório) | 1 | 3.956 | 3.956 |
| Job JCL | 56 | 1.846 | 3.452 |
| Documentação | 9 | 993 | 1.289 |
| Definição CICS (CSD) | 4 | 685 | 685 |
| Arquivo de dados | 23 | 626 | 626 |
| Agendador | 2 | 518 | 664 |
| PROC JCL | 6 | 354 | 588 |
| Script | 10 | 331 | 413 |
| Cartão de controle | 8 | 120 | 253 |
| DCLGEN DB2 | 3 | 85 | 192 |
| Assembler | 3 | 82 | 137 |
| DDL DB2 | 6 | 53 | 53 |
| IMS DBD | 4 | 41 | 135 |
| IMS PSB | 4 | 24 | 88 |
| Macro Assembler | 1 | 4 | 20 |
| Vazio | 45 | 0 | 0 |
| Binário | 13 | 0 | 0 |

Codificação dos arquivos: ascii: 297, binary: 15, ebcdic: 12, utf-8: 1. Arquivos EBCDIC e binários são dados ou cargas, não fonte.

Arquivos com conteúdo idêntico (o primeiro de cada grupo é o usado):

- `app/app-transaction-type-db2/ctl/REPROCT.ctl`, `app/ctl/REPROCT.ctl`
- `app/data/EBCDIC/AWS.M2.CARDDEMO.ACCDATA.PS`, `app/data/EBCDIC/AWS.M2.CARDDEMO.ACCTDATA.PS`

Extensão que não corresponde ao conteúdo: `app/maclib/COCDATFT.mac`.

## 3. O que não é COBOL

**Assembler** (reescrita manual, orçada à parte):

| Programa | Arquivo | Chamado por |
|---|---|---|
| `COBDATFT` | app/asm/COBDATFT.asm | `CBACT01C` |
| `MVSWAIT` | app/asm/MVSWAIT.asm | `COBSWAIT` |

**Utilitários usados nos jobs** (cobertos pela biblioteca de equivalentes):

| Utilitário | Função | Passos de job |
|---|---|---|
| `IDCAMS` | definição e cópia de VSAM | 65 |
| `IEBGENER` | cópia sequencial | 17 |
| `IEFBR14` | alocação/limpeza (sem lógica) | 11 |
| `SORT` | ordenação | 5 |
| `IKJEFT01` | TSO/batch (DB2, REXX) | 4 |
| `DFHCSDUP` | manutenção do CSD | 1 |
| `FTP` | transferência | 1 |
| `IKJEFT1B` | TSO/batch (DB2, REXX) | 1 |

**APIs de sistema chamadas pelos programas:** `CBLTDLI`, `CEE3ABD`, `CEEDAYS`, `MQCLOSE`, `MQGET`, `MQOPEN`, `MQPUT`, `MQPUT1`.

**Referenciado e sem fonte:**

- `COCRDSEC`: programa sem fonte, citado em `app/csd/CARDDEMO.CSD:388`

Jobs/PROCs de compilação e implantação (fora do escopo da conversão): `BLDBAT`, `BLDCIDB2`, `BUILDBAT`, `BUILDBMS`, `BUILDONL`, `CBLDBMS`, `CICCMP`, `CIDBCMP`, `CNJBATMP`, `COMPILEC`, `IMSMQCMP`.

**Opções de compilação**

- Nenhuma opção de compilação (CBL/PROCESS) nos fontes: coletar TRUNC, ARITH, NUMPROC e INTDATE das listagens de compilação antes de converter os programas com aritmética.
- Programas cujo resultado numérico depende delas: `CBACT01C`, `CBACT04C`, `CBEXPORT`, `CBIMPORT`, `CBPAUP0C`, `CBSTM03A`, `CBTRN02C`, `CBTRN03C`, `COACCT01`, `COACTUPC`, `COBIL00C`, `COCRDLIC`, `CODATE01`, `COPAUA0C`, `COPAUS0C`, `COPAUS2C`, `COTRN02C`, `COTRTLIC`, `COTRTUPC`, `DBUNLDGS`, `PAUDBUNL`.

## 4. Arquitetura e dependências

**Núcleos de dados** (arquivos usados por muitos programas): `AWS.M2.CARDDEMO.ACCTDATA.VSAM.KSDS`, `AWS.M2.CARDDEMO.CARDXREF.VSAM.KSDS`, `AWS.M2.CARDDEMO.CUSTDATA.VSAM.KSDS`.

**Dados com mais de um programa gravando** (os escritores precisam migrar juntos ou em operação paralela):

| Arquivo ou tabela | Gravado por |
|---|---|
| `AWS.M2.CARDDEMO.ACCTDATA.VSAM.KSDS` | `CBACT04C`, `CBTRN02C`, `COACTUPC`, `COBIL00C` |
| `AWS.M2.CARDDEMO.TRANSACT.VSAM.KSDS` | `CBTRN02C`, `COBIL00C`, `COTRN02C` |
| `AWS.M2.CARDDEMO.USRSEC.VSAM.KSDS` | `COUSR01C`, `COUSR02C`, `COUSR03C` |
| `CARDDEMO.TRANSACTION_TYPE` | `COBTUPDT`, `COTRTLIC`, `COTRTUPC` |

**Dados compartilhados entre batch e online:** `AWS.M2.CARDDEMO.ACCTDATA.VSAM.KSDS`, `AWS.M2.CARDDEMO.CARDDATA.VSAM.KSDS`, `AWS.M2.CARDDEMO.CARDXREF.VSAM.KSDS`, `AWS.M2.CARDDEMO.CUSTDATA.VSAM.KSDS`, `AWS.M2.CARDDEMO.TRANSACT.VSAM.KSDS`, `CARDDEMO.TRANSACTION_TYPE`.

**Ilhas** (grupos de programas que compartilham dados entre si e mais nada; candidatos a lotes de migração):

| # | Programas | Arquivos |
|---|---|---|
| 1 | `CBACT02C`, `CBACT04C`, `CBEXPORT`, `CBIMPORT`, `CBTRN02C`, `COBIL00C`, `COCRDLIC`, `COCRDSLC`, `COCRDUPC`, `COTRN00C`, `COTRN01C`, `COTRN02C` | 13 |
| 2 | `COSGN00C`, `COUSR00C`, `COUSR01C`, `COUSR02C`, `COUSR03C` | 1 |
| 3 | `COBTUPDT`, `COTRTLIC`, `COTRTUPC` | 2 |
| 4 | `PAUDBLOD`, `PAUDBUNL` | 2 |
| 5 | `CBACT01C` | 3 |
| 6 | `CBSTM03A` | 2 |
| 7 | `CBSTM03B` | 1 |
| 8 | `CBTRN03C` | 5 |
| 9 | `COPAUS2C` | 1 |

**Jobs que usam o mesmo dado sem ordem declarada no agendador:**

| Dado | Grava | Lê | Nos dois sentidos |
|---|---|---|---|
| `AWS.M2.CARDDEMO.ACCTDATA.VSAM.KSDS` | INTCALC | POSTTRAN | sim |
| `AWS.M2.CARDDEMO.DISCGRP.VSAM.KSDS` | DISCGRP | INTCALC | não |
| `AWS.M2.CARDDEMO.TCATBALF.VSAM.KSDS` | POSTTRAN | INTCALC | não |
| `AWS.M2.CARDDEMO.TCATBALF.VSAM.KSDS` | POSTTRAN | PRTCATBL | não |
| `AWS.M2.CARDDEMO.TRANCATG.PS` | TRANEXTR | TRANCATG | não |
| `AWS.M2.CARDDEMO.TRANSACT.BKUP` | TRANBKP | COMBTRAN | não |
| `AWS.M2.CARDDEMO.TRANSACT.VSAM.KSDS` | POSTTRAN | COMBTRAN | não |
| `AWS.M2.CARDDEMO.TRANSACT.VSAM.KSDS` | POSTTRAN | TRANBKP | não |
| `AWS.M2.CARDDEMO.TRANTYPE.PS` | TRANEXTR | TRANTYPE | não |

- Jobs sem agendamento nos fontes (29): `ACCTFILE`, `CARDFILE`, `CBADMCDJ`, `CBEXPORT`, `CBIMPORT`, `CREADB2`, `CUSTFILE`, `DALYREJS`, `DBPAUTP0`, `DEFCUST`, `DEFGDGB`, `DEFGDGD`, `DUSRSECJ`, `ESDSRRDS`, `FTPJCLS`, `INTRDRJ1`, `INTRDRJ2`, `LISTFILS`, `LOADPADB`, `RACFCMDS`, `REPRTEST`, `REPTFILE`, `SORTTEST`, `TRANFILE`, `TRANIDX`, `TRANREPT`, `UNLDGSAM`, `UNLDPADB`, `XREFFILE`.
- Programas sem ponto de entrada (nenhum job, transação ou chamador): `CBTRN01C`.
- Copybooks não usados: `UNUSED1Y`.
- Ciclos de chamada: nenhum.

DDs que o programa abre e o JCL não declara:

- `CBIMPORT` passo `STEP01`: `CARDOUT` (app/jcl/CBIMPORT.jcl:22)

## 5. Mapa de risco

Nota = soma de pontos de fatores encontrados no fonte, cada um com arquivo e linha em `risk.json`. Faixas fixas: crítico ≥ 30, alto ≥ 18, médio ≥ 9. A nota mede esforço de verificação e chance de divergência na conversão, não qualidade do código.

| Programa | Papel | Onda | Nota | Faixa | compl. | fluxo | num. | dados | runtime | integr. | impacto | lacunas | Principais fatores |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| `COACTUPC` | online | 1 | 36 | crítico | 12 | 6 | 4 | 4 | 2 | 3 | 5 |  | complexidade ciclomática aproximada 661; 2834 linhas na PROCEDURE DIVISION; GO TO (66x) |
| `COTRTLIC` | online | 0 | 34 | crítico | 12 | 6 | 2 | 3 | 2 | 5 | 4 |  | complexidade ciclomática aproximada 254; 1297 linhas na PROCEDURE DIVISION; GO TO (28x) |
| `COTRTUPC` | online | 0 | 32 | crítico | 10 | 6 | 2 | 3 | 2 | 5 | 4 |  | complexidade ciclomática aproximada 250; 1081 linhas na PROCEDURE DIVISION; GO TO (23x) |
| `COCRDUPC` | online | 0 | 25 | alto | 10 | 6 |  | 2 | 2 | 3 | 2 |  | complexidade ciclomática aproximada 208; 973 linhas na PROCEDURE DIVISION; GO TO (21x) |
| `CBSTM03A` | batch | 1 | 24 | alto | 4 | 11 | 7 |  | 2 |  |  |  | ALTER (4x): o destino de GO TO muda em execução; 2 campos binários com dígitos fora de 4/9/18: resultado depende de TRUNC; complexidade ciclomática aproximada 42 |
| `COBIL00C` | online | 0 | 24 | alto | 6 |  | 4 | 2 | 2 | 3 | 7 |  | grava dado do núcleo (ACCTDATA.VSAM.KSDS); IF/EVALUATE aninhados em 4 níveis; complexidade ciclomática aproximada 40 |
| `COCRDLIC` | online | 0 | 24 | alto | 12 | 4 | 2 | 2 | 2 | 2 |  |  | complexidade ciclomática aproximada 162; 951 linhas na PROCEDURE DIVISION; IF/EVALUATE aninhados em 4 níveis |
| `COPAUA0C` | online | 0 | 24 | alto | 4 | 2 | 7 |  | 2 | 9 |  |  | 8 comandos EXEC DLI; 4 chamadas MQ; 1 campos binários com dígitos fora de 4/9/18: resultado depende de TRUNC |
| `COTRN02C` | online | 1 | 21 | alto | 8 |  | 2 | 2 | 2 | 3 | 4 |  | complexidade ciclomática aproximada 82; IF/EVALUATE aninhados em 4 níveis; 552 linhas na PROCEDURE DIVISION |
| `COPAUS0C` | online | 0 | 20 | alto | 8 |  | 2 | 2 | 2 | 6 |  |  | complexidade ciclomática aproximada 80; 6 comandos EXEC DLI; IF/EVALUATE aninhados em 4 níveis |
| `COBDATFT` | subprogram | 0 | 18 | alto |  |  |  |  | 18 |  |  |  | programa Assembler: reescrita manual, precificada à parte |
| `MVSWAIT` | subprogram | 0 | 18 | alto |  |  |  |  | 18 |  |  |  | programa Assembler: reescrita manual, precificada à parte |
| `CBACT04C` | batch | 0 | 17 | médio | 6 |  | 2 |  | 2 |  | 7 |  | grava dado do núcleo (ACCTDATA.VSAM.KSDS); IF/EVALUATE aninhados em 4 níveis; complexidade ciclomática aproximada 50 |
| `CBPAUP0C` | batch | 0 | 17 | médio | 2 | 2 | 7 |  | 2 | 4 |  |  | 5 comandos EXEC DLI; 5 campos binários com dígitos fora de 4/9/18: resultado depende de TRUNC; complexidade ciclomática aproximada 31 |
| `CBTRN02C` | batch | 0 | 17 | médio | 4 |  | 2 |  | 2 |  | 9 |  | grava dado do núcleo (ACCTDATA.VSAM.KSDS); complexidade ciclomática aproximada 56; 479 linhas na PROCEDURE DIVISION |
| `COACTVWC` | online | 0 | 17 | médio | 6 | 4 |  | 2 | 2 | 3 |  |  | complexidade ciclomática aproximada 78; 583 linhas na PROCEDURE DIVISION; 5 REDEFINES em layouts de registro (arquivo ou copybook) |
| `COCRDSLC` | online | 0 | 17 | médio | 6 | 4 |  | 2 | 2 | 3 |  |  | complexidade ciclomática aproximada 91; 538 linhas na PROCEDURE DIVISION; 5 REDEFINES em layouts de registro (arquivo ou copybook) |
| `CODATE01` | online | 0 | 14 | médio | 2 |  | 5 |  | 2 | 5 |  |  | 9 chamadas MQ; 2 campos binários com dígitos fora de 4/9/18: resultado depende de TRUNC; 321 linhas na PROCEDURE DIVISION |
| `COPAUS1C` | online | 1 | 14 | médio | 4 |  |  | 2 | 2 | 6 |  |  | 7 comandos EXEC DLI; complexidade ciclomática aproximada 37; 358 linhas na PROCEDURE DIVISION |
| `COTRN00C` | online | 0 | 14 | médio | 8 |  |  | 2 | 2 | 2 |  |  | complexidade ciclomática aproximada 106; IF/EVALUATE aninhados em 4 níveis; 480 linhas na PROCEDURE DIVISION |
| `COUSR00C` | online | 0 | 14 | médio | 8 |  |  | 2 | 2 | 2 |  |  | complexidade ciclomática aproximada 107; IF/EVALUATE aninhados em 4 níveis; 475 linhas na PROCEDURE DIVISION |
| `COUSR02C` | online | 0 | 13 | médio | 4 |  |  | 2 | 2 | 3 | 2 |  | IF/EVALUATE aninhados em 4 níveis; complexidade ciclomática aproximada 38; 2 REDEFINES em layouts de registro (arquivo ou copybook) |
| `COACCT01` | online | 0 | 12 | médio | 2 |  | 5 |  |  | 5 |  |  | 9 chamadas MQ; 2 campos binários com dígitos fora de 4/9/18: resultado depende de TRUNC; 364 linhas na PROCEDURE DIVISION |
| `DBUNLDGS` | batch | 0 | 12 | médio |  | 1 | 5 |  | 2 | 4 |  |  | acesso IMS DL/I (CALL CBLTDLI); 14 campos binários com dígitos fora de 4/9/18: resultado depende de TRUNC; 12 campos COMP-3 com 4 instruções aritméticas (arredondamento e sinal) |
| `PAUDBUNL` | batch | 0 | 12 | médio |  | 1 | 5 |  | 2 | 4 |  |  | acesso IMS DL/I (CALL CBLTDLI); 8 campos binários com dígitos fora de 4/9/18: resultado depende de TRUNC; 12 campos COMP-3 com 4 instruções aritméticas (arredondamento e sinal) |
| `CBEXPORT` | batch | 0 | 11 | médio | 2 |  | 5 | 2 | 2 |  |  |  | 4 campos binários com dígitos fora de 4/9/18: resultado depende de TRUNC; 302 linhas na PROCEDURE DIVISION; 6 REDEFINES em layouts de registro (arquivo ou copybook) |
| `CBIMPORT` | batch | 0 | 11 | médio |  |  | 5 | 2 | 2 |  |  | 2 | 4 campos binários com dígitos fora de 4/9/18: resultado depende de TRUNC; 6 REDEFINES em layouts de registro (arquivo ou copybook); DD aberto e ausente no JCL (CARDOUT) |
| `CBTRN03C` | batch | 0 | 11 | médio | 6 | 1 | 4 |  |  |  |  |  | IF/EVALUATE aninhados em 4 níveis; complexidade ciclomática aproximada 49; 435 linhas na PROCEDURE DIVISION |
| `CORPT00C` | online | 1 | 11 | médio | 4 | 1 |  | 2 | 2 | 2 |  |  | complexidade ciclomática aproximada 57; 384 linhas na PROCEDURE DIVISION; 2 REDEFINES em layouts de registro (arquivo ou copybook) |
| `COUSR03C` | online | 0 | 11 | médio | 2 |  |  | 2 | 2 | 3 | 2 |  | IF/EVALUATE aninhados em 4 níveis; 2 REDEFINES em layouts de registro (arquivo ou copybook); grava arquivo que outros programas também gravam (USRSEC.VSAM.KSDS) |
| `COTRN01C` | online | 0 | 9 | médio | 2 |  |  | 2 | 2 | 3 |  |  | IF/EVALUATE aninhados em 4 níveis; 2 REDEFINES em layouts de registro (arquivo ou copybook); 5 comandos EXEC CICS |
| `CBACT01C` | batch | 1 | 8 | baixo |  |  | 2 | 2 |  | 4 |  |  | chama Assembler (COBDATFT): reescrita manual; 4 REDEFINES em layouts de registro (arquivo ou copybook); 2 campos COMP-3 com 3 instruções aritméticas (arredondamento e sinal) |
| `COMEN01C` | online | 0 | 8 | baixo | 2 |  |  | 2 | 2 | 2 |  |  | complexidade ciclomática aproximada 31; 3 REDEFINES em layouts de registro (arquivo ou copybook); 7 comandos EXEC CICS |
| `COPAUS2C` | online | 0 | 8 | baixo |  |  | 2 |  | 2 | 4 |  |  | 3 comandos EXEC CICS; 4 comandos EXEC SQL; 5 campos COMP-3 com 1 instruções aritméticas (arredondamento e sinal) |
| `COUSR01C` | online | 0 | 8 | baixo |  |  |  | 2 | 2 | 2 | 2 |  | 2 REDEFINES em layouts de registro (arquivo ou copybook); grava arquivo que outros programas também gravam (USRSEC.VSAM.KSDS); 5 comandos EXEC CICS |
| `PAUDBLOD` | batch | 0 | 7 | baixo |  | 1 |  |  | 2 | 4 |  |  | acesso IMS DL/I (CALL CBLTDLI); 2 leituras de data/hora/aleatório: precisa de regra de normalização no comparador; PERFORM ... THRU (7x): a faixa de parágrafos executados depende da ordem no fonte |
| `COADM01C` | online | 0 | 6 | baixo |  |  |  | 2 | 2 | 2 |  |  | 3 REDEFINES em layouts de registro (arquivo ou copybook); 7 comandos EXEC CICS; 1 leituras de data/hora/aleatório: precisa de regra de normalização no comparador |
| `COBTUPDT` | batch | 0 | 6 | baixo |  |  |  |  |  | 2 | 4 |  | grava dado compartilhado entre batch e online (CARDDEMO.TRANSACTION_TYPE); grava arquivo que outros programas também gravam (CARDDEMO.TRANSACTION_TYPE); 5 comandos EXEC SQL |
| `COSGN00C` | online | 0 | 6 | baixo |  |  |  | 2 | 2 | 2 |  |  | 2 REDEFINES em layouts de registro (arquivo ou copybook); 10 comandos EXEC CICS; 1 leituras de data/hora/aleatório: precisa de regra de normalização no comparador |
| `CSUTLDTC` | subprogram | 0 | 5 | baixo |  | 1 |  | 3 |  |  | 1 |  | 2 OCCURS DEPENDING ON (tamanho variável); PERFORM ... THRU (1x): a faixa de parágrafos executados depende da ordem no fonte; usado por 3 pontos (chamadores, transações, jobs) |
| `CBTRN01C` | unknown | 0 | 4 | baixo | 4 |  |  |  |  |  |  |  | complexidade ciclomática aproximada 38; 310 linhas na PROCEDURE DIVISION |
| `COBSWAIT` | batch | 1 | 4 | baixo |  |  |  |  |  | 4 |  |  | chama Assembler (MVSWAIT): reescrita manual |
| `CBSTM03B` | subprogram | 0 | 3 | baixo |  | 3 |  |  |  |  |  |  | GO TO (13x); PERFORM ... THRU (4x): a faixa de parágrafos executados depende da ordem no fonte |
| `CBACT02C` | batch | 0 | 0 | baixo |  |  |  |  |  |  |  |  |  |
| `CBACT03C` | batch | 0 | 0 | baixo |  |  |  |  |  |  |  |  |  |
| `CBCUS01C` | batch | 0 | 0 | baixo |  |  |  |  |  |  |  |  |  |

**Fatores mais frequentes**

| Dimensão | Fator | Programas | Exemplo |
|---|---|---|---|
| runtime | `nao_deterministico` | 32 | 3 leituras de data/hora/aleatório: precisa de regra de normalização no comparador |
| integracao | `cics` | 25 | 17 comandos EXEC CICS |
| dados | `redefines` | 24 | 14 REDEFINES em layouts de registro (arquivo ou copybook) |
| complexidade | `decisoes` | 23 | complexidade ciclomática aproximada 661 |
| complexidade | `tamanho` | 23 | 2834 linhas na PROCEDURE DIVISION |
| numerico | `comp3` | 18 | 4 campos COMP-3 com 10 instruções aritméticas (arredondamento e sinal) |
| fluxo | `perform_thru` | 15 | PERFORM ... THRU (61x): a faixa de parágrafos executados depende da ordem no fonte |
| complexidade | `aninhamento` | 12 | IF/EVALUATE aninhados em 4 níveis |
| integracao | `alvo_tambem_runtime` | 11 | 1 destinos que também vêm da COMMAREA (ex.: voltar ao chamador) |
| fluxo | `goto` | 10 | GO TO (66x) |
| impacto | `batch_online` | 9 | grava dado compartilhado entre batch e online (ACCTDATA.VSAM.KSDS, CUSTDATA.VSAM.KSDS) |
| numerico | `truncamento` | 9 | 5 contas com campos decimais, 1 DIVIDE, nenhum ROUNDED: truncamento precisa bater centavo a centavo |

## 6. Dados

**Arquivos VSAM** (definidos por IDCAMS nos fontes):

| Cluster | Organização | Chave | Registro (médio/máx.) | Índices alternativos | Registros* | Programas que leem | que gravam |
|---|---|---|---|---|---|---|---|
| `AWS.CUSTDATA.CLUSTER` | KSDS | 10 bytes na posição 1 | 500/500 | – | – | 0 | 0 |
| `AWS.M2.CARDDEMO.ACCTDATA.VSAM.KSDS` | KSDS | 11 bytes na posição 1 | 300/300 | – | 50 | 12 | 4 |
| `AWS.M2.CARDDEMO.CARDDATA.VSAM.KSDS` | KSDS | 16 bytes na posição 1 | 150/150 | `AWS.M2.CARDDEMO.CARDDATA.VSAM.AIX` | 50 | 6 | 1 |
| `AWS.M2.CARDDEMO.CARDXREF.VSAM.KSDS` | KSDS | 16 bytes na posição 1 | 50/50 | `AWS.M2.CARDDEMO.CARDXREF.VSAM.AIX` | 50 | 13 | 0 |
| `AWS.M2.CARDDEMO.CUSTDATA.VSAM.KSDS` | KSDS | 9 bytes na posição 1 | 500/500 | – | 50 | 8 | 1 |
| `AWS.M2.CARDDEMO.DISCGRP.VSAM.KSDS` | KSDS | 16 bytes na posição 1 | 50/50 | – | 51 | 2 | 1 |
| `AWS.M2.CARDDEMO.EXPORT.DATA` | KSDS | 4 bytes na posição 29 | 500/500 | – | – | 1 | 1 |
| `AWS.M2.CARDDEMO.TCATBALF.VSAM.KSDS` | KSDS | 17 bytes na posição 1 | 50/50 | – | 100 | 4 | 2 |
| `AWS.M2.CARDDEMO.TRANCATG.VSAM.KSDS` | KSDS | 6 bytes na posição 1 | 60/60 | – | 18 | 2 | 1 |
| `AWS.M2.CARDDEMO.TRANSACT.VSAM.KSDS` | KSDS | 16 bytes na posição 1 | 350/350 | `AWS.M2.CARDDEMO.TRANSACT.VSAM.AIX` | 311 | 11 | 3 |
| `AWS.M2.CARDDEMO.TRANTYPE.VSAM.KSDS` | KSDS | 2 bytes na posição 1 | 60/60 | – | 7 | 2 | 1 |
| `AWS.M2.CARDDEMO.TRXFL.VSAM.KSDS` | KSDS | 32 bytes na posição 1 | 350/350 | – | – | 1 | 1 |
| `AWS.M2.CARDDEMO.USRSEC.VSAM.ESDS` | ESDS | – | 80/80 | – | – | 1 | 0 |
| `AWS.M2.CARDDEMO.USRSEC.VSAM.KSDS` | KSDS | 8 bytes na posição 1 | 80/80 | – | 10 | 5 | 3 |
| `AWS.M2.CARDDEMO.USRSEC.VSAM.RRDS` | RRDS | – | 80/80 | – | – | 1 | 0 |

\* Total de registros do catálogo (LISTCAT de 09/01/22): 697 registros, 168.700 bytes. Chave e tamanho máximo do catálogo conferidos com o IDCAMS: sem divergência.

**Gerações (GDG):** `AWS.M2.CARDDEMO.DALYREJS` (5/5), `AWS.M2.CARDDEMO.SYSTRAN` (5/5), `AWS.M2.CARDDEMO.TCATBALF.BKUP` (5/5), `AWS.M2.CARDDEMO.TRANREPT` (5/5), `AWS.M2.CARDDEMO.TRANSACT.BKUP` (5/5), `AWS.M2.CARDDEMO.TRANSACT.COMBINED` (5/5), `AWS.M2.CARDDEMO.TRANSACT.DALY` (5/5). Arquivos com histórico rotativo: a versão Java precisa de política equivalente de retenção.

**Tabelas DB2:**

| Tabela | Colunas | Colunas DECIMAL | Chave primária |
|---|---|---|---|
| `CARDDEMO.AUTHFRDS` | 26 | 4 | CARD_NUM, AUTH_TS |
| `CARDDEMO.TRANSACTION_TYPE` | 2 | 0 | TR_TYPE |
| `CARDDEMO.TRANSACTION_TYPE_CATEGORY` | 3 | 0 | TRC_TYPE_CODE, TRC_TYPE_CATEGORY |

**Segmentos IMS:**

| Segmento | DBD | Acesso | Pai | Bytes |
|---|---|---|---|---|
| `PAUTSUM0` | DBPAUTP0 | (HIDAM,VSAM) | raiz | 100 |
| `PAUTDTL1` | DBPAUTP0 | (HIDAM,VSAM) | PAUTSUM0 | 200 |
| `PAUTINDX` | DBPAUTX0 | (INDEX,VSAM,PROT) | raiz | 6 |

**Dicionário de dados:** 90 layouts (dclgen: 3, registro: 39, fragmento: 6, bms: 42), 7.793 campos com posição e tamanho em bytes (`datadict.csv`). Conferências de cada layout com o arquivo físico:

| Conferência | OK | Divergente | Atenção |
|---|---|---|---|
| chave | 24 | 0 | 0 |
| chave_alternativa | 1 | 0 | 0 |
| registro_trabalho | 28 | 0 | 2 |
| segmento_ims | 8 | 0 | 0 |
| tamanho | 26 | 0 | 0 |

- [atencao] `CBIMPORT` (app/cbl/CBIMPORT.cbl:68): WRITE FROM WS-ERROR-RECORD (CBIMPORT, 130 bytes) com registro de 132 bytes: o registro gravado é completado com 2 espaços
- [atencao] `CBTRN03C` (app/cbl/CBTRN03C.cbl:55): READ INTO WS-DATEPARM-RECORD (CBTRN03C, 21 bytes) com registro de 80 bytes: os últimos 59 bytes lidos são descartados

**Frente de migração de dados.** Estimativa de volume de trabalho a partir dos fontes e do catálogo (697 registros VSAM na data da LISTCAT): 15 arquivos VSAM, 3 tabelas DB2 e 3 segmentos IMS. Dos 12 layouts de copybook ligados a arquivo, 1 têm COMP-3, 1 têm binário, 1 têm REDEFINES e 0 têm tamanho variável; esses pedem regra explícita na conversão EBCDIC → relacional e na reconciliação.

## 7. Regras de negócio

Documentadas: **44 de 44** programas COBOL. A IA (claude-opus-5-5) lê o programa com os copybooks e devolve regras com citação literal do fonte; a verificação (sem IA) confere cada citação, campo e parágrafo, cruza entradas e saídas com os fatos e mede a cobertura.

**Cobertura:** dos 871 parágrafos, 531 têm regra verificada, 261 são técnicos (classificados sem IA) e 79 têm justificativa verificada; **0 sem explicação**. Das 180 linhas do mapa de risco, 109 são citadas por regras e 71 justificadas; **0 sem explicação**. Justificativa verificada = citação literal conferida com o fonte e dentro do próprio trecho (rodada de complemento; ver o documento de cada programa).

| Programa | Regras | Verificadas | Com ressalvas | Rejeitadas | Citações OK | Parágrafos com regra | Explicados (parág. / risco) | Custo (US$) | Origem | Documento |
|---|---|---|---|---|---|---|---|---|---|---|
| `CBACT01C` | 14 | 14 | 0 | 0 | 48/48 | 93% | 100% / 100% | – | importada (claude-code subagente (assinatura), opus, esforço high) | `rules/CBACT01C/CBACT01C.md` |
| `CBACT02C` | 9 | 9 | 0 | 0 | 26/26 | 100% | 100% / – | – | importada (claude-code subagente (assinatura), opus, esforço high) | `rules/CBACT02C/CBACT02C.md` |
| `CBACT03C` | 9 | 9 | 0 | 0 | 21/21 | 100% | 100% / – | – | importada (claude-code subagente (assinatura), opus, esforço high) | `rules/CBACT03C/CBACT03C.md` |
| `CBACT04C` | 13 | 13 | 0 | 0 | 32/32 | 100% | 100% / 100% | 0.41 | API (claude-opus-5-5) | `rules/CBACT04C/CBACT04C.md` |
| `CBCUS01C` | 9 | 9 | 0 | 0 | 25/25 | 100% | 100% / – | – | importada (claude-code subagente (assinatura), opus, esforço high) | `rules/CBCUS01C/CBCUS01C.md` |
| `CBEXPORT` | 18 | 18 | 0 | 0 | 69/69 | 81% | 100% / 100% | – | importada (claude-code subagente (assinatura), opus, esforço high) | `rules/CBEXPORT/CBEXPORT.md` |
| `CBIMPORT` | 12 | 12 | 0 | 0 | 30/30 | 93% | 100% / 100% | 0.37 | API (claude-opus-5-5) | `rules/CBIMPORT/CBIMPORT.md` |
| `CBPAUP0C` | 16 | 16 | 0 | 0 | 29/29 | 100% | 100% / 100% | – | importada (claude-code subagente (assinatura), opus, esforço high) | `rules/CBPAUP0C/CBPAUP0C.md` |
| `CBSTM03A` | 19 | 19 | 0 | 0 | 76/76 | 87% | 100% / 100% | – | importada (claude-code subagente (assinatura), opus, esforço high) | `rules/CBSTM03A/CBSTM03A.md` |
| `CBSTM03B` | 7 | 7 | 0 | 0 | 30/30 | 100% | 100% / – | – | importada (claude-code subagente (assinatura), opus, esforço high) | `rules/CBSTM03B/CBSTM03B.md` |
| `CBTRN01C` | 11 | 11 | 0 | 0 | 31/31 | 75% | 100% / – | – | importada (claude-code subagente (assinatura), opus, esforço high) | `rules/CBTRN01C/CBTRN01C.md` |
| `CBTRN02C` | 19 | 19 | 0 | 0 | 33/33 | 100% | 100% / 100% | 0.44 | API (claude-opus-5-5) | `rules/CBTRN02C/CBTRN02C.md` |
| `CBTRN03C` | 15 | 15 | 0 | 0 | 37/37 | 87% | 100% / 100% | – | importada (claude-code subagente (assinatura), opus, esforço high) | `rules/CBTRN03C/CBTRN03C.md` |
| `COACCT01` | 20 | 20 | 0 | 0 | 49/49 | 100% | 100% / 100% | – | importada (claude-code subagente (assinatura), opus, esforço high) | `rules/COACCT01/COACCT01.md` |
| `COACTUPC` | 41 | 41 | 0 | 0 | 209/209 | 80% | 100% / 100% | – | importada (claude-code subagente (assinatura), opus, esforço high) | `rules/COACTUPC/COACTUPC.md` |
| `COACTVWC` | 27 | 27 | 0 | 0 | 91/91 | 78% | 100% / 100% | – | importada (claude-code subagente (assinatura), opus, esforço high) | `rules/COACTVWC/COACTVWC.md` |
| `COADM01C` | 13 | 13 | 0 | 0 | 34/34 | 88% | 100% / 100% | – | importada (claude-code subagente (assinatura), opus, esforço high) | `rules/COADM01C/COADM01C.md` |
| `COBIL00C` | 20 | 20 | 0 | 0 | 54/54 | 94% | 100% / 100% | – | importada (claude-code subagente (assinatura), opus, esforço high) | `rules/COBIL00C/COBIL00C.md` |
| `COBSWAIT` | 4 | 4 | 0 | 0 | 7/7 | – | – / – | – | importada (claude-code subagente (assinatura), opus, esforço high) | `rules/COBSWAIT/COBSWAIT.md` |
| `COBTUPDT` | 14 | 14 | 0 | 0 | 26/26 | 100% | 100% / – | – | importada (claude-code subagente (assinatura), opus, esforço high) | `rules/COBTUPDT/COBTUPDT.md` |
| `COCRDLIC` | 37 | 37 | 0 | 0 | 105/105 | 62% | 100% / 100% | – | importada (claude-code subagente (assinatura), opus, esforço high) | `rules/COCRDLIC/COCRDLIC.md` |
| `COCRDSLC` | 29 | 29 | 0 | 0 | 67/67 | 78% | 100% / 100% | – | importada (claude-code subagente (assinatura), opus, esforço high) | `rules/COCRDSLC/COCRDSLC.md` |
| `COCRDUPC` | 33 | 33 | 0 | 0 | 133/133 | 87% | 100% / 100% | – | importada (claude-code subagente (assinatura), opus, esforço high) | `rules/COCRDUPC/COCRDUPC.md` |
| `CODATE01` | 15 | 15 | 0 | 0 | 44/44 | 100% | 100% / 100% | – | importada (claude-code subagente (assinatura), opus, esforço high) | `rules/CODATE01/CODATE01.md` |
| `COMEN01C` | 16 | 16 | 0 | 0 | 51/51 | 86% | 100% / 100% | – | importada (claude-code subagente (assinatura), opus, esforço high) | `rules/COMEN01C/COMEN01C.md` |
| `COPAUA0C` | 29 | 29 | 0 | 0 | 95/95 | 91% | 100% / 100% | – | importada (claude-code subagente (assinatura), opus, esforço high) | `rules/COPAUA0C/COPAUA0C.md` |
| `COPAUS0C` | 31 | 31 | 0 | 0 | 79/79 | 100% | 100% / 100% | – | importada (claude-code subagente (assinatura), opus, esforço high) | `rules/COPAUS0C/COPAUS0C.md` |
| `COPAUS1C` | 28 | 28 | 0 | 0 | 69/69 | 100% | 100% / 100% | – | importada (claude-code subagente (assinatura), opus, esforço high) | `rules/COPAUS1C/COPAUS1C.md` |
| `COPAUS2C` | 12 | 12 | 0 | 0 | 28/28 | 100% | 100% / 100% | – | importada (claude-code subagente (assinatura), opus, esforço high) | `rules/COPAUS2C/COPAUS2C.md` |
| `CORPT00C` | 19 | 19 | 0 | 0 | 55/55 | 100% | 100% / 100% | – | importada (claude-code subagente (assinatura), opus, esforço high) | `rules/CORPT00C/CORPT00C.md` |
| `COSGN00C` | 16 | 16 | 0 | 0 | 37/37 | 100% | 100% / 100% | – | importada (claude-code subagente (assinatura), opus, esforço high) | `rules/COSGN00C/COSGN00C.md` |
| `COTRN00C` | 21 | 21 | 0 | 0 | 55/55 | 94% | 100% / 100% | – | importada (claude-code subagente (assinatura), opus, esforço high) | `rules/COTRN00C/COTRN00C.md` |
| `COTRN01C` | 17 | 17 | 0 | 0 | 41/41 | 89% | 100% / 100% | – | importada (claude-code subagente (assinatura), opus, esforço high) | `rules/COTRN01C/COTRN01C.md` |
| `COTRN02C` | 27 | 27 | 0 | 0 | 64/64 | 89% | 100% / 100% | – | importada (claude-code subagente (assinatura), opus, esforço high) | `rules/COTRN02C/COTRN02C.md` |
| `COTRTLIC` | 33 | 33 | 0 | 0 | 108/108 | 67% | 100% / 100% | – | importada (claude-code subagente (assinatura), opus, esforço high) | `rules/COTRTLIC/COTRTLIC.md` |
| `COTRTUPC` | 30 | 30 | 0 | 0 | 89/89 | 72% | 100% / 100% | – | importada (claude-code subagente (assinatura), opus, esforço high) | `rules/COTRTUPC/COTRTUPC.md` |
| `COUSR00C` | 22 | 22 | 0 | 0 | 55/55 | 88% | 100% / 100% | – | importada (claude-code subagente (assinatura), opus, esforço high) | `rules/COUSR00C/COUSR00C.md` |
| `COUSR01C` | 15 | 15 | 0 | 0 | 46/46 | 89% | 100% / 100% | – | importada (claude-code subagente (assinatura), opus, esforço high) | `rules/COUSR01C/COUSR01C.md` |
| `COUSR02C` | 18 | 18 | 0 | 0 | 51/51 | 82% | 100% / 100% | – | importada (claude-code subagente (assinatura), opus, esforço high) | `rules/COUSR02C/COUSR02C.md` |
| `COUSR03C` | 17 | 17 | 0 | 0 | 35/35 | 91% | 100% / 100% | – | importada (claude-code subagente (assinatura), opus, esforço high) | `rules/COUSR03C/COUSR03C.md` |
| `CSUTLDTC` | 11 | 11 | 0 | 0 | 23/23 | 100% | 100% / 100% | – | importada (claude-code subagente (assinatura), opus, esforço high) | `rules/CSUTLDTC/CSUTLDTC.md` |
| `DBUNLDGS` | 13 | 13 | 0 | 0 | 20/20 | 88% | 100% / 100% | – | importada (claude-code subagente (assinatura), opus, esforço high) | `rules/DBUNLDGS/DBUNLDGS.md` |
| `PAUDBLOD` | 11 | 11 | 0 | 0 | 22/22 | 100% | 100% / 100% | – | importada (claude-code subagente (assinatura), opus, esforço high) | `rules/PAUDBLOD/PAUDBLOD.md` |
| `PAUDBUNL` | 14 | 14 | 0 | 0 | 39/39 | 100% | 100% / 100% | – | importada (claude-code subagente (assinatura), opus, esforço high) | `rules/PAUDBUNL/PAUDBUNL.md` |

Respostas importadas foram obtidas fora da API com a mesma requisição (prompt, mensagem e schema idênticos byte a byte) e passaram pela mesma verificação; a versão exata do modelo não fica registrada.

### CBACT01C

Programa batch (job READACCT) que lê sequencialmente o arquivo indexado de contas (ACCTFILE) e, para cada conta lida, grava três saídas: um registro de conta de tamanho fixo em OUTFILE (com a data de reemissão reformatada pela rotina Assembler COBDATFT e um débito de ciclo padrão de 2525.00 quando o débito da conta é zero), um registro com uma tabela de 5 ocorrências de saldo/débito em ARRYFILE (parte preenchida com valores fixos) e dois registros de tamanho variável (12 e 39 bytes) em VBRCFILE. Qualquer erro de abertura, leitura, gravação ou fechamento encerra o programa com abend 999.

| Id | Regra | Tipo | Status |
|---|---|---|---|
| R01 | Processamento sequencial de todas as contas até o fim do arquivo | controle_fluxo | verificada |
| R02 | Classificação do resultado da leitura do arquivo de contas | tratamento_erro | verificada |
| R03 | Cópia dos dados da conta para o registro de saída OUTFILE | formatacao | verificada |
| R04 | Reformatação da data de reemissão pela rotina COBDATFT | formatacao | verificada |
| R05 | Débito do ciclo atual padrão de 2525.00 quando o débito da conta é zero | decisao | verificada |
| R06 | Gravação do registro em OUTFILE com verificação de status | tratamento_erro | verificada |
| R07 | Montagem do registro de tabela (ARRYFILE) com valores fixos | formatacao | verificada |
| R08 | Gravação do registro em ARRYFILE com verificação de status | tratamento_erro | verificada |
| R09 | Montagem dos registros variáveis VBRC-REC1 e VBRC-REC2 | formatacao | verificada |
| R10 | Gravação do registro variável de 12 bytes (VBRC-REC1) | atualizacao_dados | verificada |
| R11 | Gravação do registro variável de 39 bytes (VBRC-REC2) | atualizacao_dados | verificada |
| R12 | Abertura obrigatória dos quatro arquivos | tratamento_erro | verificada |
| R13 | Fechamento do arquivo de contas com verificação | tratamento_erro | verificada |
| R14 | Encerramento anormal com código 999 | tratamento_erro | verificada |

Perguntas para o negócio:

- Qual é o comportamento exato da rotina Assembler COBDATFT (não fornecida)? A interpretação de CODATECN-TYPE = '2' (entrada AAAA-MM-DD) e CODATECN-OUTTYPE = '2' (saída AAAAMMDD) baseia-se apenas nas condições 88 do copybook; o formato real de OUT-ACCT-REISSUE-DATE precisa ser confirmado.
- Que valor deve ir para OUT-ACCT-CURR-CYC-DEBIT quando ACCT-CURR-CYC-DEBIT é diferente de zero? O código não copia o débito real; o valor gravado é indefinido. É defeito ou intenção?
- Os valores fixos 2525.00, 1005.00, 1525.00, -1025.00 e -2500.00 têm significado de negócio ou são dados de teste/demonstração? A migração deve reproduzi-los?
- Em que formato ACCT-REISSUE-DATE está gravado no arquivo de contas? O ano de VBRC-REC2 e a chamada a COBDATFT pressupõem AAAA-MM-DD.
- Os arquivos de saída não são fechados explicitamente; o JCL/ambiente garante a gravação completa no término? A versão Java deve fechá-los?
- Aceitar o status '10' nas gravações é intencional?
- Quem consome OUTFILE, ARRYFILE e VBRCFILE (datasets PSCOMP, ARRYPS e VBPS)? Não há programas consumidores no material analisado.

### CBACT02C

Programa batch que lê sequencialmente, em ordem de número de cartão, todo o arquivo VSAM KSDS de cartões (DD CARDFILE) e exibe cada registro lido na saída do job. Não faz cálculos nem atualiza dados. Ao encontrar fim de arquivo, fecha o arquivo e termina normalmente. Qualquer status de arquivo inesperado na abertura, leitura ou fechamento faz o programa exibir o file status formatado e encerrar com abend de código 999 via CEE3ABD.

| Id | Regra | Tipo | Status |
|---|---|---|---|
| R01 | Leitura sequencial de todos os cartões em ordem de chave | leitura_dados | verificada |
| R02 | Exibição de cada registro lido | outro | verificada |
| R03 | Classificação do resultado da leitura pelo file status | decisao | verificada |
| R04 | Encerramento do laço no fim de arquivo | controle_fluxo | verificada |
| R05 | Erro de leitura interrompe o programa com abend | tratamento_erro | verificada |
| R06 | Falha na abertura do arquivo interrompe o programa com abend | tratamento_erro | verificada |
| R07 | Falha no fechamento do arquivo interrompe o programa com abend | tratamento_erro | verificada |
| R08 | Encerramento anormal com código 999 | tratamento_erro | verificada |
| R09 | Formatação do file status para exibição em 4 dígitos | formatacao | verificada |

Perguntas para o negócio:

- O destino da saída dos DISPLAY (SYSOUT ou outro DD) e o tratamento posterior desse relatório dependem do JCL do job READCARD, que não foi fornecido.
- A exibição do número completo do cartão e do CVV na saída do job é intencional (programa utilitário de conferência) ou deve ser mascarada na versão Java por exigência de segurança de dados de cartão?
- O formato de CARD-EXPIRAION-DATE (10 posições, ex.: AAAA-MM-DD) e os valores válidos de CARD-ACTIVE-STATUS não são definidos neste programa nem no copybook.
- O ambiente de execução trata o abend 999 de CEE3ABD com TIMING 0 como término imediato sem limpeza; a forma equivalente de sinalizar a falha ao agendador na versão Java precisa ser definida.

### CBACT03C

Programa batch que lê sequencialmente, do início ao fim, o arquivo VSAM KSDS de referência cruzada de cartões (XREFFILE), que liga cada número de cartão a um cliente e a uma conta, e exibe cada registro lido na saída do job. Não faz cálculos nem altera dados. Qualquer falha de abertura, leitura (exceto fim de arquivo) ou fechamento faz o programa exibir o status do arquivo e terminar de forma anormal com o código 999.

| Id | Regra | Tipo | Status |
|---|---|---|---|
| R01 | Leitura sequencial do arquivo de referência cruzada | leitura_dados | verificada |
| R02 | Classificação do resultado da leitura pelo status do arquivo | decisao | verificada |
| R03 | Fim de arquivo encerra o processamento normalmente | controle_fluxo | verificada |
| R04 | Exibição de cada registro lido com sucesso | formatacao | verificada |
| R05 | Erro de leitura interrompe o programa | tratamento_erro | verificada |
| R06 | Erro na abertura do arquivo interrompe o programa | tratamento_erro | verificada |
| R07 | Erro no fechamento do arquivo interrompe o programa | tratamento_erro | verificada |
| R08 | Encerramento anormal com código 999 | tratamento_erro | verificada |
| R09 | Formatação do status de arquivo em 4 posições para exibição | formatacao | verificada |

Perguntas para o negócio:

- A exibição duplicada de cada registro (linhas 78 e 96) é intencional ou um resquício de depuração? A migração deve reproduzi-la?
- O FD declara o registro como FD-XREF-CARD-NUM (16) + FD-XREF-DATA (34), enquanto o copybook detalha cliente (9), conta (11) e FILLER (14); o conteúdo do FILLER não é descrito no fonte.
- O destino da saída DISPLAY (SYSOUT) e a definição do DD XREFFILE estão no JCL READXREF, que não foi fornecido.
- O comportamento exato de CEE3ABD com TIMING = 0 (dump, término imediato) depende do Language Environment, não presente no fonte.

### CBACT04C

Programa batch (job INTCALC) que calcula os juros mensais das contas de cartão. Lê em sequência os saldos por conta/tipo/categoria de transação (TCATBALF), busca a taxa anual no grupo de divulgação (DISCGRP), com recurso ao grupo 'DEFAULT', e calcula o juro mensal como saldo × taxa / 1200, com truncamento. Para cada juro calculado grava uma transação de juros no arquivo TRANSACT. Na troca de conta, soma o total de juros ao saldo da conta anterior, zera os acumulados de crédito e débito do ciclo e regrava a conta em ACCTFILE.

| Id | Regra | Tipo | Status |
|---|---|---|---|
| R01 | Quebra de controle por conta | controle_fluxo | verificada |
| R02 | Atualização do saldo da conta com os juros acumulados | atualizacao_dados | verificada |
| R03 | Conta e referência cruzada obrigatórias | validacao | verificada |
| R04 | Busca da taxa de juros no grupo de divulgação | leitura_dados | verificada |
| R05 | Uso do grupo 'DEFAULT' quando o grupo da conta não tem taxa | decisao | verificada |
| R06 | Taxa zero não gera juros | decisao | verificada |
| R07 | Cálculo do juro mensal | calculo | verificada |
| R08 | Acúmulo do juro total da conta | calculo | verificada |
| R09 | Geração da transação de juros | atualizacao_dados | verificada |
| R10 | Carimbo de data e hora das transações | formatacao | verificada |
| R11 | Tarifas não implementadas | outro | verificada |
| R12 | Encerramento anormal em erro de arquivo | tratamento_erro | verificada |
| R13 | Atualização da última conta nunca é executada (código morto) | controle_fluxo | verificada |

Perguntas para o negócio:

- A não atualização da última conta (ramo ELSE inalcançável nas linhas 219-220) é um defeito conhecido? A migração deve reproduzir esse comportamento ou corrigi-lo com aprovação do negócio?
- Qual é o formato esperado de PARM-DATE no JCL do job INTCALC? Há garantia de 10 posições, já que PARM-LENGTH não é validado?
- Qual é a ordem de execução do INTCALC em relação a outros jobs e ao online que gravam ACCTDATA e TCATBALF (por exemplo, a postagem diária)? Zerar ACCT-CURR-CYC-CREDIT e ACCT-CURR-CYC-DEBIT pressupõe um fechamento de ciclo.
- O índice alternativo de XREF por número de conta admite duplicatas (vários cartões por conta)? A cláusula SELECT não declara WITH DUPLICATES. Um status '02' na leitura provocaria encerramento anormal, porque só '00' é aceito.
- Qual é o conteúdo inicial de TRAN-RECORD (FILLER e posições finais de TRAN-DESC), que não têm cláusula VALUE? Isso afeta a comparação byte a byte do arquivo TRANSACT.
- DIS-INT-RATE é de fato um percentual anual? O divisor 1200 sugere isso, mas não há documentação no fonte.
- Quem consome o arquivo SYSTRAN (TRANSACT) gerado e como trata os valores negativos de juros?

### CBCUS01C

Programa batch do CardDemo (job READCUST) que lê sequencialmente, do início ao fim, o arquivo VSAM KSDS de clientes (DD CUSTFILE) e exibe cada registro de cliente na saída do job (SYSOUT). Não faz cálculos nem atualiza dados. Qualquer erro de abertura, leitura (exceto fim de arquivo) ou fechamento exibe o file status formatado e encerra o programa de forma anormal (abend) com código 999 via CEE3ABD.

| Id | Regra | Tipo | Status |
|---|---|---|---|
| R01 | Leitura sequencial de todos os clientes por ordem de chave | leitura_dados | verificada |
| R02 | Classificação do resultado da leitura pelo file status | decisao | verificada |
| R03 | Fim de arquivo encerra o processamento normalmente | controle_fluxo | verificada |
| R04 | Exibição de cada registro de cliente lido (duas vezes) | outro | verificada |
| R05 | Erro de leitura encerra o programa com abend | tratamento_erro | verificada |
| R06 | Erro na abertura do arquivo encerra o programa com abend | tratamento_erro | verificada |
| R07 | Erro no fechamento do arquivo encerra o programa com abend | tratamento_erro | verificada |
| R08 | Encerramento anormal com código 999 | tratamento_erro | verificada |
| R09 | Formatação do file status em 4 posições para exibição | formatacao | verificada |

Perguntas para o negócio:

- A exibição duplicada de cada registro (linhas 78 e 96) é intencional ou um defeito? A versão Java deve reproduzi-la?
- A exibição integral de dados pessoais sensíveis (SSN, documento, data de nascimento, conta EFT, score de crédito) no SYSOUT sem mascaramento é aceitável do ponto de vista de privacidade e conformidade, ou a migração deve mascará-los?
- O JCL do job READCUST não foi fornecido: não se sabe para onde é direcionado o SYSOUT, nem como o código de abend 999 é tratado pelo agendador.
- O comportamento exato de CEE3ABD com TIMING 0 (abend imediato, código de usuário resultante, tratamento de limpeza) depende do ambiente de execução e não está no fonte.
- O conteúdo da área FILLER de 168 bytes do registro de cliente não é descrito; ela também é exibida na saída.

### CBEXPORT

Programa batch que exporta os dados do CardDemo para migração de filial. Lê sequencialmente, na ordem da chave, os arquivos de clientes, contas, referências cruzadas cartão-cliente-conta, transações e cartões, e grava para cada registro lido um registro de 500 bytes no arquivo de exportação (EXPFILE), com cabeçalho comum (tipo do registro, carimbo de data/hora único do lote, número sequencial global, filial '0001' e região 'NORTH') e os dados da entidade, parte deles convertidos para formato binário (COMP) ou compactado (COMP-3). No fim mostra as estatísticas de registros exportados por tipo e no total; qualquer erro de abertura, leitura ou gravação encerra o programa com abend.

| Id | Regra | Tipo | Status |
|---|---|---|---|
| R01 | Formação do carimbo de data/hora da exportação | formatacao | verificada |
| R02 | Abertura obrigatória de todos os arquivos | tratamento_erro | verificada |
| R03 | Ordem de exportação das entidades | controle_fluxo | verificada |
| R04 | Fim de arquivo e erro de leitura | tratamento_erro | verificada |
| R05 | Limpeza do registro de exportação antes de cada gravação | formatacao | verificada |
| R06 | Cabeçalho comum dos registros exportados | formatacao | verificada |
| R07 | Código do tipo de registro por entidade | formatacao | verificada |
| R08 | Numeração sequencial global dos registros | calculo | verificada |
| R09 | Mapeamento do registro de cliente (tipo 'C') | formatacao | verificada |
| R10 | Mapeamento do registro de conta (tipo 'A') | formatacao | verificada |
| R11 | Mapeamento do registro de referência cruzada (tipo 'X') | formatacao | verificada |
| R12 | Mapeamento do registro de transação (tipo 'T') | formatacao | verificada |
| R13 | Mapeamento do registro de cartão (tipo 'D') | formatacao | verificada |
| R14 | Gravação do registro no arquivo de exportação | atualizacao_dados | verificada |
| R15 | Erro de gravação interrompe a exportação | tratamento_erro | verificada |
| R16 | Contadores de registros exportados | calculo | verificada |
| R17 | Encerramento e relatório de estatísticas | formatacao | verificada |
| R18 | Encerramento anormal (abend) | tratamento_erro | verificada |

Perguntas para o negócio:

- O arquivo de exportação é declarado ORGANIZATION IS INDEXED com RECORD KEY IS EXPORT-SEQUENCE-NUM, mas essa chave está em EXPORT-RECORD, copiado na WORKING-STORAGE, e não no registro do FD (EXPORT-OUTPUT-RECORD PIC X(500)); o comentário do copybook CVEXPORT fala em arquivo sequencial e o FD tem RECORDING MODE F. Qual é a organização real do dataset AWS.M2.CARDDEMO.EXPORT.DATA (KSDS ou sequencial) e em que posição física fica a chave?
- Qual o conteúdo das 4 posições finais de WS-FORMATTED-TIMESTAMP (sem VALUE, preenchido só até a posição 22 pelo STRING) no ambiente de produção (espaços, low-values ou outro)? Isso afeta o fim de EXPORT-TIMESTAMP em todos os registros.
- Os valores fixos de filial ('0001') e região ('NORTH') valem para todas as migrações ou deveriam ser parametrizados por execução?
- Qual opção TRUNC é usada na compilação? Os campos binários com quantidade de dígitos fora de 4/9/18 (EXP-ACCT-CURR-CYC-DEBIT, EXP-XREF-ACCT-ID, EXP-CARD-ACCT-ID, EXP-CARD-CVV-CD) não perdem valores válidos, mas a representação de valores fora da faixa depende dessa opção.
- Que código de abend e que tratamento de arquivos resulta do CALL 'CEE3ABD' sem parâmetros, e como o job trata um arquivo de exportação parcial após abend?
- Status de abertura ou leitura diferentes de '00'/'10' que indicam sucesso com aviso também provocam abend: esse comportamento é desejado?
- Qual programa ou processo consome o arquivo de exportação e como ele interpreta os formatos mistos (zonado, COMP-3 e COMP)? Não aparece nesta requisição.
- É aceitável, do ponto de vista regulatório, exportar SSN, documento de identidade e CVV sem mascaramento ou criptografia?

### CBIMPORT

Programa batch de importação de migração de agência. Lê sequencialmente um arquivo de exportação multirregistro (EXPFILE, 500 bytes) e, conforme o tipo de registro (C, A, X, T, D), copia os campos para o layout normalizado e grava em arquivos separados de cliente, conta, referência cruzada cartão-conta, transação e cartão. Registros de tipo desconhecido são contados e gravados num arquivo de erros. Ao final, exibe estatísticas de importação. Apesar do cabeçalho mencionar validação por checksum, a etapa de validação apenas exibe mensagens fixas.

| Id | Regra | Tipo | Status |
|---|---|---|---|
| R01 | Roteamento do registro pelo tipo | decisao | verificada |
| R02 | Mapeamento de cliente (tipo 'C') | atualizacao_dados | verificada |
| R03 | Mapeamento de conta (tipo 'A') com conversão de formatos numéricos | atualizacao_dados | verificada |
| R04 | Mapeamento de referência cruzada (tipo 'X') | atualizacao_dados | verificada |
| R05 | Mapeamento de transação (tipo 'T') | atualizacao_dados | verificada |
| R06 | Mapeamento de cartão (tipo 'D') | atualizacao_dados | verificada |
| R07 | Registro de tipo desconhecido gera linha de erro | tratamento_erro | verificada |
| R08 | Falha ao gravar erro não interrompe o programa | tratamento_erro | verificada |
| R09 | Falha de gravação em arquivo de destino aborta o programa | tratamento_erro | verificada |
| R10 | Falha na abertura de qualquer arquivo aborta o programa | tratamento_erro | verificada |
| R11 | Erro de leitura da exportação aborta; fim de arquivo encerra o laço | controle_fluxo | verificada |
| R12 | Validação de importação não implementada | validacao | verificada |

Perguntas para o negócio:

- O DD CARDOUT está ausente no JCL (segundo a análise estática): o job aborta sempre na abertura ou há outra alocação? Qual o dataset de destino dos cartões?
- A cláusula RECORD KEY IS EXPORT-SEQUENCE-NUM referencia um campo de WORKING-STORAGE (copybook CVEXPORT), não do FD EXPORT-INPUT-RECORD; como o programa compila/executa e qual a ordem real de leitura?
- CEE3ABD é chamado sem código de abend e sem opção de timing; qual código de término é esperado pela operação?
- Com qual opção TRUNC (STD, OPT, BIN) o programa é compilado? Isso afeta campos binários de 3, 11 e 12 dígitos.
- A validação por checksum mencionada no cabeçalho deveria existir? Hoje 3000-VALIDATE-IMPORT sempre reporta 'No validation errors detected'.
- Deve a falha de gravação em ERROUT continuar sem abend e ainda contar o erro como gravado (comportamento atual)?
- Os campos EXPORT-BRANCH-ID, EXPORT-REGION-CODE e EXPORT-TIMESTAMP deveriam ser preservados ou validados na importação?

### CBPAUP0C

Programa batch IMS que remove autorizações pendentes expiradas do banco de autorizações. Percorre sequencialmente os segmentos raiz de resumo (PAUTSUM0) e, para cada um, os segmentos filhos de detalhe (PAUTDTL1); cada detalhe cuja idade em dias (data juliana atual menos data da autorização) atinge o prazo de expiração é excluído e os contadores/valores do resumo em memória são abatidos. Quando o contador de autorizações aprovadas do resumo fica menor ou igual a zero, o resumo também é excluído. O programa grava checkpoints IMS periódicos, exibe totais de controle no fim e encerra com código de retorno 16 em qualquer erro de IMS.

| Id | Regra | Tipo | Status |
|---|---|---|---|
| R01 | Prazo de expiração em dias, com padrão de 5 | validacao | verificada |
| R02 | Padrões de frequência de checkpoint e de exibição | validacao | verificada |
| R03 | Normalização do indicador de depuração | validacao | verificada |
| R04 | Leitura sequencial dos resumos de autorização | leitura_dados | verificada |
| R05 | Leitura dos detalhes filhos do resumo corrente | leitura_dados | verificada |
| R06 | Cálculo da data da autorização a partir da chave complementada | calculo | verificada |
| R07 | Critério de expiração da autorização pendente | decisao | verificada |
| R08 | Abatimento de autorização aprovada expirada no resumo | atualizacao_dados | verificada |
| R09 | Abatimento de autorização recusada expirada no resumo | atualizacao_dados | verificada |
| R10 | Exclusão do detalhe de autorização expirado | atualizacao_dados | verificada |
| R11 | Exclusão do resumo sem autorizações aprovadas restantes | decisao | verificada |
| R12 | Checkpoint periódico por quantidade de resumos | controle_fluxo | verificada |
| R13 | Execução do checkpoint e exibição periódica | tratamento_erro | verificada |
| R14 | Encerramento anormal com código de retorno 16 | tratamento_erro | verificada |
| R15 | Totais de controle ao final | formatacao | verificada |
| C01 | Data de referência obtida do relógio do sistema no formato juliano AADDD (complemento) | leitura_dados | verificada |

Perguntas para o negócio:

- A linha 156 testa PA-APPROVED-AUTH-CNT duas vezes; a intenção original era provavelmente incluir PA-DECLINED-AUTH-CNT. A migração deve manter o comportamento atual ou corrigir? Requer decisão de negócio.
- Os resumos que não são excluídos têm contadores e valores abatidos apenas em memória e não são regravados (não há REPL). É intencional que o resumo no banco fique com totais que incluem detalhes já excluídos?
- P-CHKP-FREQ e P-CHKP-DIS-FREQ são PIC X(05) e são comparados com contadores numéricos 9(8) (linhas 160 e 360); a comparação é alfanumérica e o padrão 5 vira '5' seguido de espaços. É preciso confirmar no compilador/ambiente o resultado efetivo dessas comparações para definir a frequência real de checkpoint.
- O formato e a origem de PA-AUTH-DATE-9C (data juliana complementada) dependem do programa que grava o segmento, que não está nesta requisição.
- O tratamento da virada de ano no cálculo de idade (subtração AADDD) não está previsto; confirmar se a regra deve ser corrigida na versão Java para usar diferença real de dias.
- O conteúdo do PSB PSBPAUTB e do DBD (incluindo se a exclusão do resumo remove os detalhes filhos restantes) não aparece nesta requisição.
- O JCL CBPAUP0J (cartão SYSIN e tratamento do RC 16) não está disponível para confirmar os valores de parâmetro usados em produção.

### CBSTM03A

Programa batch (job CREASTMT) que gera extratos de conta de cartão em dois formatos: texto (STMTFILE, registros de 80 posições) e HTML (HTMLFILE, registros de 100 posições). Primeiro carrega todas as transações do arquivo TRNXFILE em uma tabela em memória agrupada por número de cartão; depois percorre sequencialmente o arquivo de referência cruzada cartão/cliente/conta (XREFFILE), lê o cliente e a conta correspondentes por chave e emite, para cada cartão, um extrato com nome, endereço, dados básicos da conta, a lista de transações do cartão e o total somado. Todo acesso aos arquivos de entrada é feito pela sub-rotina CBSTM03B; qualquer código de retorno inesperado encerra o programa com abend via CEE3ABD.

| Id | Regra | Tipo | Status |
|---|---|---|---|
| R01 | Sequência de inicialização controlada por estado e ALTER | controle_fluxo | verificada |
| R02 | Abertura do arquivo de transações e leitura do primeiro registro | leitura_dados | verificada |
| R03 | Carga das transações em tabela agrupada por cartão | leitura_dados | verificada |
| R04 | Leitura até o fim do arquivo de transações | tratamento_erro | verificada |
| R05 | Abertura dos arquivos de referência cruzada, clientes e contas | tratamento_erro | verificada |
| R06 | Laço principal: um extrato por registro de referência cruzada | controle_fluxo | verificada |
| R07 | Leitura sequencial da referência cruzada e detecção de fim | leitura_dados | verificada |
| R08 | Leitura do cliente pela chave da referência cruzada | leitura_dados | verificada |
| R09 | Leitura da conta pela chave da referência cruzada | leitura_dados | verificada |
| R10 | Composição do nome do cliente no extrato | formatacao | verificada |
| R11 | Composição do endereço do cliente no extrato | formatacao | verificada |
| R12 | Dados básicos da conta: ID, saldo atual e score FICO | formatacao | verificada |
| R13 | Seleção das transações do cartão do extrato | decisao | verificada |
| R14 | Cálculo do total das transações do extrato | calculo | verificada |
| R15 | Linha de transação no extrato | formatacao | verificada |
| R16 | Estrutura do extrato em texto | formatacao | verificada |
| R17 | Estrutura do extrato em HTML | formatacao | verificada |
| R18 | Nome e endereço no HTML cortados em dois espaços consecutivos | formatacao | verificada |
| R19 | Fechamento dos arquivos e encerramento por abend | tratamento_erro | verificada |

Perguntas para o negócio:

- O comportamento de CBSTM03B não está no fonte fornecido: qual o significado exato dos códigos de retorno '04' e '10' e de outros possíveis, e como cada DD (TRNXFILE, XREFFILE, CUSTFILE, ACCTFILE) é mapeado para datasets? Os fatos da análise estática só listam os datasets de saída.
- TRNXFILE é garantidamente ordenado por número de cartão (e na mesma ordem de comparação usada na busca)? O agrupamento e a parada antecipada da busca dependem disso.
- Os limites de 51 cartões e 10 transações por cartão são suficientes para os volumes reais? Não há tratamento quando são excedidos.
- A perda do dígito mais alto do saldo atual (S9(10)V99 editado em 9(9).99-) é intencional ou um defeito a ser corrigido ou reproduzido na migração?
- Por que a leitura de TRNXFILE no laço de carga não aceita o código '04', ao contrário da primeira leitura? O comportamento deve ser mantido?
- Qual código de abend resulta de CALL 'CEE3ABD' sem parâmetros, e como o job CREASTMT trata essa falha?
- A varredura de PSA/TCB/TIOT (apenas informativa) deve ser reproduzida em Java ou pode ser descartada? O resultado de BUMP-TIOT depende da opção de compilação TRUNC.

### CBSTM03B

Subprograma batch chamado por CBSTM03A que centraliza o acesso a quatro arquivos VSAM indexados usados na geração do extrato de transações: transações (TRNXFILE), referência cruzada cartão-conta (XREFFILE), clientes (CUSTFILE) e contas (ACCTFILE). O chamador informa na área de ligação o nome do arquivo, a operação (abrir, ler sequencial, ler por chave, fechar) e, quando aplicável, a chave; o programa executa a operação, devolve o registro lido em LK-M03B-FLDT e o file status em LK-M03B-RC. Não há cálculos nem validações de negócio: toda a interpretação do resultado fica com o chamador.

| Id | Regra | Tipo | Status |
|---|---|---|---|
| R01 | Roteamento da requisição pelo nome do arquivo | decisao | verificada |
| R02 | Operações sobre o arquivo de transações (TRNXFILE) | leitura_dados | verificada |
| R03 | Operações sobre o arquivo de referência cruzada (XREFFILE) | leitura_dados | verificada |
| R04 | Leitura de cliente por chave (CUSTFILE) | leitura_dados | verificada |
| R05 | Leitura de conta por chave numérica (ACCTFILE) | leitura_dados | verificada |
| R06 | Devolução do file status como código de retorno | tratamento_erro | verificada |
| R07 | Operações não suportadas por arquivo | controle_fluxo | verificada |

Perguntas para o negócio:

- Como CBSTM03A interpreta os códigos de LK-M03B-RC (por exemplo, fim de arquivo ou registro não encontrado)? O tratamento de erro e de fim de arquivo está todo no chamador, que não foi fornecido.
- Os layouts internos dos registros (FD-ACCT-DATA, FD-XREF-DATA, FD-CUST-DATA, FD-ACCT-DATA do ACCT-FILE) são tratados como blocos opacos aqui; os campos de negócio dependem de copybooks usados pelo chamador, não fornecidos.
- Os códigos 'W' (gravar) e 'Z' (regravar) estão declarados, mas não implementados; é intencional ou funcionalidade prevista? Todos os arquivos são abertos somente para leitura.
- Qual o formato e o tamanho de chave que CBSTM03A envia em LK-M03B-KEY / LK-M03B-KEY-LN para CUSTFILE e ACCTFILE? A conversão para FD-ACCT-ID numérico depende de a chave conter apenas dígitos.
- A associação dos DDs aos datasets (ex.: AWS.M2.CARDDEMO.TRXFL.VSAM.KSDS para TRNXFILE) vem do JCL do chamador e não é visível neste fonte.

### CBTRN01C

Programa batch do CardDemo que lê sequencialmente o arquivo de transações diárias (DALYTRAN) e, para cada transação, verifica o número do cartão no arquivo de referência cruzada (XREF) e a existência da conta associada no arquivo de contas. Transações com cartão não verificado são ignoradas com mensagem; conta não encontrada gera apenas mensagem. Apesar de o cabeçalho dizer que o programa 'posta' as transações, nenhum arquivo é gravado ou atualizado: todos os arquivos são abertos só para leitura. Qualquer erro de abertura, leitura do arquivo diário ou fechamento encerra o programa com abend 999.

| Id | Regra | Tipo | Status |
|---|---|---|---|
| R01 | Processar todas as transações diárias até o fim do arquivo | controle_fluxo | verificada |
| R02 | Classificação do resultado da leitura do arquivo diário | tratamento_erro | verificada |
| R03 | Exibir a transação diária lida | outro | verificada |
| R04 | Verificar o número do cartão no arquivo de referência cruzada | validacao | verificada |
| R05 | Ignorar transação cujo cartão não foi verificado | decisao | verificada |
| R06 | Verificar a existência da conta vinculada ao cartão | validacao | verificada |
| R07 | Registrar conta não encontrada | tratamento_erro | verificada |
| R08 | Falha na abertura de qualquer arquivo aborta o programa | tratamento_erro | verificada |
| R09 | Falha no fechamento de qualquer arquivo aborta o programa | tratamento_erro | verificada |
| R10 | Encerramento anormal com código 999 | tratamento_erro | verificada |
| R11 | Formatação do file status em quatro dígitos para o log | formatacao | verificada |

Perguntas para o negócio:

- O cabeçalho diz que o programa posta as transações diárias, mas nada é gravado. A postagem efetiva (gravação em TRANSACT-FILE, atualização de saldo da conta) é feita por outro programa? Isso não aparece nesta requisição.
- Por que CUSTFILE, CARDFILE e TRANFILE são abertos se não são usados? É resquício de versão anterior ou há dependência de JCL que exige esses DDs?
- A segunda verificação do último registro na iteração de fim de arquivo é intencional ou defeito? A versão Java deve reproduzir as mensagens duplicadas?
- Uma conta não encontrada deveria rejeitar a transação ou alterar o código de retorno do job? Hoje só gera mensagem.
- Não há job nem chamador identificados na análise estática; não se sabe em que etapa do batch o programa roda nem quais datasets são associados aos DDs.
- O comportamento de CEE3ABD com TIMING = 0 (término imediato, com ou sem dump) depende do ambiente Language Environment e não está no fonte.

### CBTRN02C

Programa batch (job POSTTRAN) que lança as transações do arquivo diário DALYTRAN. Cada transação é validada: o cartão precisa existir no cruzamento cartão-conta, a conta precisa existir, o saldo do ciclo somado ao valor não pode passar do limite de crédito e a transação não pode ser posterior ao vencimento da conta. As transações aprovadas atualizam o saldo por categoria (TCATBAL) e os saldos da conta (ACCTFILE) e são gravadas no arquivo de transações (TRANFILE). As rejeitadas vão para DALYREJS com código e motivo, e o programa termina com RETURN-CODE 4 se houver ao menos uma rejeição.

| Id | Regra | Tipo | Status |
|---|---|---|---|
| R01 | Ciclo principal: ler, validar e lançar ou rejeitar | controle_fluxo | verificada |
| R02 | Contagem de transações processadas e rejeitadas | calculo | verificada |
| R03 | Validação 100: cartão inexistente no cruzamento | validacao | verificada |
| R04 | Ordem das validações: conta só é consultada se o cartão for válido | decisao | verificada |
| R05 | Validação 101: conta inexistente | validacao | verificada |
| R06 | Cálculo do saldo projetado do ciclo | calculo | verificada |
| R07 | Validação 102: transação acima do limite | validacao | verificada |
| R08 | Validação 103: transação após o vencimento da conta | validacao | verificada |
| R09 | Gravação do registro de rejeição | atualizacao_dados | verificada |
| R10 | Montagem do registro da transação lançada | formatacao | verificada |
| R11 | Formato do timestamp de processamento | formatacao | verificada |
| R12 | Localização do saldo por categoria (TCATBAL) | leitura_dados | verificada |
| R13 | Criação do saldo por categoria | atualizacao_dados | verificada |
| R14 | Atualização do saldo por categoria existente | calculo | verificada |
| R15 | Atualização dos saldos da conta | calculo | verificada |
| R16 | Regravação da conta e código 109 | tratamento_erro | verificada |
| R17 | Gravação da transação lançada | atualizacao_dados | verificada |
| R18 | Código de retorno 4 quando há rejeições | decisao | verificada |
| R19 | Abend em erro de arquivo | tratamento_erro | verificada |

Perguntas para o negócio:

- Convenção de sinal: valores negativos de DALYTRAN-AMT são somados a ACCT-CURR-CYC-DEBIT, que tende a ficar negativo. Na validação de limite (crédito - débito + valor), isso soma o módulo dos débitos. Esse comportamento é o desejado pelo negócio? O valor positivo representa compra ou pagamento?
- O código 109 (falha no REWRITE da conta) não rejeita a transação nem altera o RETURN-CODE. Isso é intencional ou é falha conhecida?
- O TRANFILE (TRANSACT.VSAM.KSDS) é aberto em OUTPUT e também é gravado por outros programas. A definição do cluster (REUSE ou não) e a ordem do job POSTTRAN em relação a outros jobs que usam o mesmo dado não estão neste fonte.
- Qual é o formato garantido de ACCT-EXPIRAION-DATE e dos 10 primeiros caracteres de DALYTRAN-ORIG-TS (AAAA-MM-DD?), já que a comparação é textual?
- Como o JCL do job POSTTRAN trata o RETURN-CODE 4 e o abend 999 (reprocessamento, restart, backup dos VSAM atualizados antes do abend)?
- O DISPLAY de fim indica 'TRANSACTIONS PROCESSED' incluindo as rejeitadas. Os relatórios de controle consideram essa definição?

### CBTRN03C

Programa batch (job TRANREPT) que emite o relatório diário de transações (DALYREPT). Lê do arquivo DATEPARM o período a reportar, percorre o arquivo sequencial de transações, enriquece cada transação com a conta (CARDXREF), a descrição do tipo (TRANTYPE) e a descrição da categoria (TRANCATG) e grava linhas de detalhe com quebra de página a cada 20 linhas, total por página, total por cartão (rotulado 'Account Total') e total geral. Qualquer erro de arquivo ou chave não encontrada nos cadastros encerra o programa com abend 999.

| Id | Regra | Tipo | Status |
|---|---|---|---|
| R01 | Leitura do período do relatório (DATEPARM) | leitura_dados | verificada |
| R02 | Filtro de transações pelo período (data de processamento) | decisao | verificada |
| R03 | Quebra por número de cartão e total por 'conta' | decisao | verificada |
| R04 | Gravação e zeragem do total por cartão ('Account Total') | atualizacao_dados | verificada |
| R05 | Validação do cartão no cadastro de referência cruzada | validacao | verificada |
| R06 | Validação do tipo de transação | validacao | verificada |
| R07 | Validação da categoria da transação (tipo + categoria) | validacao | verificada |
| R08 | Cabeçalho inicial do relatório com o período | formatacao | verificada |
| R09 | Quebra de página a cada 20 linhas | decisao | verificada |
| R10 | Acumulação do valor da transação nos totais de página e de cartão | calculo | verificada |
| R11 | Total de página e acumulação no total geral | calculo | verificada |
| R12 | Fechamento no fim do arquivo: soma extra do último valor, total de página e total geral | calculo | verificada |
| R13 | Montagem da linha de detalhe da transação | formatacao | verificada |
| R14 | Encerramento por abend em erros de arquivo | tratamento_erro | verificada |
| R15 | Fim do arquivo de transações | controle_fluxo | verificada |

Perguntas para o negócio:

- O NEXT SENTENCE da linha 177 encerra o laço principal na primeira transação fora do período (comportamento efetivo do COBOL), embora a intenção aparente seja apenas ignorar a transação. A migração deve reproduzir o comportamento efetivo ou o pretendido? É preciso confirmar com a execução real do job TRANREPT.
- A soma repetida de TRAN-AMT no fim do arquivo (linhas 200-201), que conta duas vezes a última transação no total de página e no total geral, é conhecida e aceita pela área de negócio ou é defeito a corrigir na migração?
- Qual o formato das datas no DATEPARM e em TRAN-PROC-TS (supõe-se AAAA-MM-DD)? O programa compara texto e não valida o formato nem se a data inicial é menor que a final.
- O TRANFILE (dataset AWS.M2.CARDDEMO.TRANSACT.DALY) chega ordenado por número de cartão? O programa depende disso para os totais por cartão, mas a ordenação é feita fora deste fonte (possivelmente em passo anterior do JCL, não fornecido).
- O total do último cartão não é impresso; isso é aceito no relatório atual?
- Com TRANFILE vazio, o conteúdo de TRAN-AMT somado no fim do arquivo é indefinido; qual o comportamento observado em produção (abend por dado inválido ou soma de zeros)?
- O rótulo 'Account Total' corresponde a total por cartão; deve ser mantido assim ou passar a totalizar por XREF-ACCT-ID na versão Java?

### COACCT01

Programa CICS online (transação CDRA), disparado por gatilho do IBM MQ, que atende consultas de conta por mensagem. Ele lê as mensagens da fila de entrada, valida se a função é 'INQA' com número de conta maior que zero, lê o registro da conta no arquivo VSAM ACCTDAT e devolve na fila fixa CARD.DEMO.REPLY.ACCT uma resposta em texto com os dados da conta, ou uma mensagem de parâmetros inválidos. Erros técnicos (CICS ou MQ) são gravados na fila CARD.DEMO.ERROR e encerram a transação. Cada mensagem processada é confirmada com SYNCPOINT, e o programa termina quando a fila fica 5 segundos sem mensagens.

| Id | Regra | Tipo | Status |
|---|---|---|---|
| R01 | Fila de entrada definida pela mensagem de gatilho | leitura_dados | verificada |
| R02 | Falha no RETRIEVE do gatilho encerra a transação | tratamento_erro | verificada |
| R03 | Abertura da fila de erros CARD.DEMO.ERROR | tratamento_erro | verificada |
| R04 | Abertura da fila de entrada para leitura compartilhada | tratamento_erro | verificada |
| R05 | Abertura da fila de resposta | tratamento_erro | verificada |
| R06 | Leitura de requisição com espera de 5 segundos sob syncpoint | leitura_dados | verificada |
| R07 | Fim do processamento quando não há mais mensagens | controle_fluxo | verificada |
| R08 | Erro na leitura da fila de entrada encerra a transação | tratamento_erro | verificada |
| R09 | Confirmação (SYNCPOINT) a cada mensagem processada | controle_fluxo | verificada |
| R10 | Validação da requisição: função INQA e número de conta positivo | validacao | verificada |
| R11 | Leitura da conta no ACCTDAT pelo número da conta | leitura_dados | verificada |
| R12 | Resposta com os dados da conta encontrada | formatacao | verificada |
| R13 | Conta não encontrada: resposta de parâmetros inválidos | decisao | verificada |
| R14 | Requisição inválida: resposta com conta e função recebidas | validacao | verificada |
| R15 | Erro inesperado na leitura da conta encerra a transação | tratamento_erro | verificada |
| R16 | Envio da resposta à fila fixa, com os identificadores da requisição | outro | verificada |
| R17 | Falha ao gravar a resposta encerra a transação | tratamento_erro | verificada |
| R18 | Registro de erro na fila CARD.DEMO.ERROR | tratamento_erro | verificada |
| R19 | Encerramento: fechamento das filas abertas e retorno ao CICS | controle_fluxo | verificada |
| R20 | Contagem de mensagens processadas | calculo | verificada |

Perguntas para o negócio:

- Os copybooks do MQ (CMQGMOV, CMQPMOV, CMQMDV, CMQODV, CMQV, CMQTML) não foram fornecidos. Os valores das constantes (MQCC-OK, MQRC-NO-MSG-AVAILABLE, opções MQOO/MQGMO/MQPMO) e o layout de MQTM foram assumidos pelos nomes.
- Nos desvios de erro (por exemplo, erro inesperado na leitura do ACCTDAT), o programa executa EXEC CICS RETURN sem SYNCPOINT ROLLBACK. Não está claro se a requisição já retirada sob syncpoint é confirmada (perdida sem resposta) ou devolvida à fila; depende do comportamento do CICS no fim da tarefa.
- MQOPEN usa QMGR-HANDLE-CONN, enquanto MQGET, MQPUT e MQCLOSE usam MQ-HCONN. Os dois valem 0 e nenhum MQCONN é feito. Confirmar se isso é intencional (conexão implícita do adaptador CICS-MQ).
- Quais são os valores válidos de ACCT-ACTIVE-STATUS e o formato das datas ACCT-OPEN-DATE, ACCT-EXPIRAION-DATE e ACCT-REISSUE-DATE (X(10))? O programa apenas repassa esses campos.
- O consumidor da fila CARD.DEMO.REPLY.ACCT sabe interpretar os valores monetários com sinal embutido e sem ponto decimal (S9(10)V99 display)? Isso precisa estar definido para a migração.
- As chamadas repetidas a 8000-TERMINATION quando o fechamento de uma fila falha são intencionais, ou deveriam ser corrigidas na migração?
- O programa que envia as requisições não aparece nos fatos (called_by vazio). O formato completo esperado da mensagem de requisição além de WS-FUNC e WS-KEY não é conhecido.

### COACTUPC

COACTUPC é o programa online CICS da transação CAUP que atualiza os dados de uma conta e do cliente associado. O usuário informa o número da conta; o programa lê a referência cruzada de cartões por conta (CXACAIX), o mestre de contas (ACCTDAT) e o mestre de clientes (CUSTDAT) e mostra os dados na tela CACTUPA. O usuário altera os campos, o programa valida cada um (datas, valores, SSN, nomes, endereço, telefones, FICO etc.) e, após confirmação com PF5, regrava os dois registros com bloqueio, verificação de alteração concorrente e desfazimento (rollback) se a segunda gravação falhar. PF3 sai para o chamador ou menu e PF12 descarta as alterações e relê os dados.

| Id | Regra | Tipo | Status |
|---|---|---|---|
| R01 | Teclas aceitas em cada situação | validacao | verificada |
| R02 | Saída com PF3 para o chamador ou menu | controle_fluxo | verificada |
| R03 | Inicialização do contexto na primeira chamada | controle_fluxo | verificada |
| R04 | Tela inicial e reinício após atualização concluída ou falha | controle_fluxo | verificada |
| R05 | Validação do número da conta pesquisado | validacao | verificada |
| R06 | Leitura da conta e do cliente associado | leitura_dados | verificada |
| R07 | Tratamento de erro na leitura dos arquivos | tratamento_erro | verificada |
| R08 | Guarda dos valores originais e conversão de datas | formatacao | verificada |
| R09 | Busca dos detalhes e cancelamento com PF12 | decisao | verificada |
| R10 | Campo com '*' ou espaços conta como não informado | formatacao | verificada |
| R11 | Conversão dos valores monetários digitados (truncamento) | calculo | verificada |
| R12 | Detecção de alterações em relação aos valores lidos | decisao | verificada |
| R13 | Quando validar e resultado da validação | decisao | verificada |
| R14 | Status da conta e titular principal devem ser Y ou N | validacao | verificada |
| R15 | Valores monetários obrigatórios e numéricos | validacao | verificada |
| R16 | Datas AAAAMMDD: ano, mês e dia | validacao | verificada |
| R17 | Datas: dia 31 e fevereiro | validacao | verificada |
| R18 | Ano bissexto para 29 de fevereiro | calculo | verificada |
| R19 | Validação final da data pelo utilitário CSUTLDTC | validacao | verificada |
| R20 | Data de nascimento não pode ser hoje nem futura | validacao | verificada |
| R21 | Validação do SSN (número de seguro social) | validacao | verificada |
| R22 | Campos numéricos obrigatórios e diferentes de zero | validacao | verificada |
| R23 | FICO entre 300 e 850 | validacao | verificada |
| R24 | Nomes só com letras e espaços | validacao | verificada |
| R25 | Endereço, cidade e país | validacao | verificada |
| R26 | Estado deve ser sigla válida dos EUA | validacao | verificada |
| R27 | Coerência entre estado e CEP | validacao | verificada |
| R28 | Telefones no padrão norte-americano | validacao | verificada |
| R29 | Sinalização de erros: só a primeira mensagem, destaque e cursor | tratamento_erro | verificada |
| R30 | Confirmação com PF5 e resultado da gravação | decisao | verificada |
| R31 | Bloqueio dos registros de conta e cliente antes de gravar | tratamento_erro | verificada |
| R32 | Verificação de alteração concorrente (bloqueio otimista) | validacao | verificada |
| R33 | Montagem e regravação do registro da conta | atualizacao_dados | verificada |
| R34 | Montagem e regravação do registro do cliente | atualizacao_dados | verificada |
| R35 | Falha na regravação e desfazimento | tratamento_erro | verificada |
| R36 | Mensagem informativa conforme o estado | formatacao | verificada |
| R37 | Campos editáveis em cada estado | outro | verificada |
| R38 | Formatação dos valores exibidos | formatacao | verificada |
| R39 | Data e hora no cabeçalho da tela | formatacao | verificada |
| R40 | Retorno pseudo-conversacional | controle_fluxo | verificada |
| R41 | Término anormal em situação inesperada | tratamento_erro | verificada |

Perguntas para o negócio:

- O programa CSUTLDTC (validação de data por serviço do Language Environment) não foi fornecido: quais datas ele rejeita e quais severidades retorna?
- O layout ACCT-UPDATE-RECORD difere de ACCOUNT-RECORD (falta ACCT-ADDR-ZIP): é intencional? O que fica gravado na posição de ACCT-GROUP-ID (FILLER não inicializado) e qual o impacto nos programas batch que leem ACCTDATA?
- É intencional que a falha ao bloquear o registro do cliente seja tratada como atualização concluída ('Changes committed to database')?
- Os copybooks IBM DFHBMSCA e DFHAID não foram fornecidos; a gravação com PF5 depende de os campos protegidos com DFHBMPRF serem retransmitidos no RECEIVE MAP (atributo com MDT ligado). Confirmar.
- Em EDIT-MONTH, o teste WS-VALID-MONTH é feito sobre a redefinição numérica antes de verificar se o mês é numérico; o resultado para conteúdo não numérico depende do compilador.
- O ramo WHEN ACUP-CHANGES-OKAYED-AND-DONE de 2000-DECIDE-ACTION (que zera conta e cartão da commarea quando não há transação de origem) parece inalcançável, pois 0000-MAIN trata esse estado antes. Confirmar se há outro caminho.
- Se uma conta tem vários cartões, qual registro de CXACAIX é retornado na leitura por conta (chave não única)? O cliente usado vem desse registro.
- Não há regra de coerência entre limite de crédito, limite para saque e saldo, nem restrição de sinal ou de faixa; confirmar se é esperado pelo negócio.
- Após conflito de alteração concorrente os valores exibidos continuam os antigos; confirmar se o comportamento esperado é exigir PF12 para reler.
- Os destinos de PF3 (programa chamador ou COMEN01C) não foram analisados aqui.

### COACTVWC

Programa CICS online (transação CAVW) que consulta e exibe, na tela COACTVW/CACTVWA, os dados de uma conta de cartão e do cliente associado. O usuário informa um número de conta de 11 dígitos; o programa valida o número, localiza a conta no arquivo de referência cruzada cartão-conta (CXACAIX, por índice alternativo de conta), lê o registro da conta (ACCTDAT) e o registro do cliente (CUSTDAT) e mostra saldo, limites, datas e dados cadastrais. A tecla PF3 devolve o controle ao programa chamador ou ao menu principal (COMEN01C); o programa só lê dados, não atualiza arquivos.

| Id | Regra | Tipo | Status |
|---|---|---|---|
| R01 | Recuperação ou reinício do contexto da aplicação | decisao | verificada |
| R02 | Equivalência das teclas PF13 a PF24 com PF1 a PF12 | outro | verificada |
| R03 | Somente ENTER e PF3 são aceitas; demais teclas valem como ENTER | validacao | verificada |
| R04 | PF3: retorno ao programa chamador ou ao menu principal | controle_fluxo | verificada |
| R05 | PF3: registro do contexto de saída e tipo de usuário forçado para 'U' | atualizacao_dados | verificada |
| R06 | Primeira entrada: exibir tela para digitação da conta | controle_fluxo | verificada |
| R07 | Reentrada: validar a entrada e, se válida, consultar a conta | controle_fluxo | verificada |
| R08 | Contexto inesperado: mensagem em texto e fim da tarefa | tratamento_erro | verificada |
| R09 | Asterisco ou espaços no número da conta valem como não informado | validacao | verificada |
| R10 | Número da conta obrigatório | validacao | verificada |
| R11 | Número da conta deve ser numérico e diferente de zero | validacao | verificada |
| R12 | Localizar a conta na referência cruzada cartão-conta | leitura_dados | verificada |
| R13 | Conta inexistente na referência cruzada interrompe a consulta | tratamento_erro | verificada |
| R14 | Erro inesperado de leitura de arquivo | tratamento_erro | verificada |
| R15 | Leitura do registro mestre da conta | leitura_dados | verificada |
| R16 | Conta ausente no mestre: erro, mas a leitura do cliente continua | tratamento_erro | verificada |
| R17 | Leitura do cliente pelo número vindo da referência cruzada | leitura_dados | verificada |
| R18 | Cliente inexistente no mestre de clientes | tratamento_erro | verificada |
| R19 | Exibição dos dados da conta | formatacao | verificada |
| R20 | Formato dos valores monetários na tela e perda do dígito mais alto | formatacao | verificada |
| R21 | Exibição dos dados cadastrais do cliente | formatacao | verificada |
| R22 | SSN exibido no formato NNN-NN-NNNN | formatacao | verificada |
| R23 | Destaque do campo de conta em caso de erro | formatacao | verificada |
| R24 | Mensagem informativa fixa de orientação | formatacao | verificada |
| R25 | Data e hora correntes no cabeçalho da tela | formatacao | verificada |
| R26 | Retorno pseudo-conversacional para a transação CAVW | controle_fluxo | verificada |
| R27 | Tratamento de abend | tratamento_erro | verificada |

Perguntas para o negócio:

- CXACAIX é um índice alternativo com chaves únicas ou não únicas? Se uma conta tiver vários cartões e o caminho for não único, o READ pode devolver DUPKEY, que cai no ramo WHEN OTHER e é tratado como erro de arquivo; a definição do AIX não está nos fontes fornecidos.
- O teste das linhas 283-284 (CDEMO-FROM-PROGRAM = COMEN01C e não reentrada) é feito antes de copiar a COMMAREA recebida; qual é o conteúdo inicial de CARDDEMO-COMMAREA na WORKING-STORAGE em produção e o comportamento pretendido nesse caso?
- Exibir dados de conta quando a conta não foi encontrada em ACCTDAT mas o cliente foi (condição OU na linha 471-472) é intencional? O conteúdo de ACCOUNT-RECORD nesse caso é indefinido.
- A perda do dígito mais significativo de saldos e limites a partir de 1.000.000.000,00 na tela é aceitável, ou a migração deve corrigir o formato?
- A troca do tipo de usuário para 'U' ao sair com PF3 (linha 344) é intencional, já que retira o perfil de administrador da sessão?
- Qual é o domínio de valores de ACCT-ACTIVE-STATUS e CUST-PRI-CARD-HOLDER-IND? O programa apenas os exibe.
- Como o mapa BMS COACTVW trata entrada parcial no campo numérico ACCTSIDI (justificação, preenchimento com zeros ou espaços)? Isso define se números com menos de 11 dígitos são aceitos; a definição BMS fonte não foi fornecida.
- O comportamento dos programas de destino do XCTL (COMEN01C ou o programa de origem vindo da COMMAREA) não está neste fonte.
- O formato das datas de conta e de nascimento (campos texto de 10 posições) vem do arquivo e é exibido sem conversão; o formato gravado nos arquivos não pode ser confirmado aqui.

### COADM01C

COADM01C é o menu de administração do CardDemo (transação CA00), executado em CICS de forma pseudoconversacional. Na primeira entrada mostra a tela COADM1A com as opções administrativas definidas na tabela do copybook COADM02Y (6 opções: manutenção de usuários e de tipos de transação). Ao receber ENTER, valida o número da opção digitada e transfere o controle (XCTL) para o programa correspondente; PF3 devolve o usuário à tela de login (COSGN00C). Teclas inválidas, opções inválidas e programas não instalados geram mensagem na própria tela.

| Id | Regra | Tipo | Status |
|---|---|---|---|
| R01 | Chamada sem commarea volta ao login | decisao | verificada |
| R02 | Primeira entrada exibe o menu | controle_fluxo | verificada |
| R03 | Tratamento da tecla pressionada na reentrada | decisao | verificada |
| R04 | Normalização da opção digitada | formatacao | verificada |
| R05 | Validação do número da opção | validacao | verificada |
| R06 | Transferência para o programa da opção escolhida | controle_fluxo | verificada |
| R07 | Opção marcada como não instalada (DUMMY) | tratamento_erro | verificada |
| R08 | Programa de destino inexistente (PGMIDERR) | tratamento_erro | verificada |
| R09 | Destino padrão do retorno ao login | decisao | verificada |
| R10 | Cabeçalho da tela com data e hora | formatacao | verificada |
| R11 | Montagem da lista de opções na tela | formatacao | verificada |
| R12 | Encerramento pseudoconversacional | controle_fluxo | verificada |
| R13 | Catálogo das opções do menu de administração | outro | verificada |

Perguntas para o negócio:

- O programa não verifica se o usuário é administrador (CDEMO-USRTYP-ADMIN em COCOM01Y não é testado); o controle de acesso ao menu depende de quem chama (provavelmente COSGN00C), que não foi fornecido.
- Na chamada sem commarea (EIBCALEN = 0) o código grava 'COSGN00C' em CDEMO-FROM-PROGRAM e não em CDEMO-TO-PROGRAM; o destino do XCTL depende do valor inicial de CDEMO-TO-PROGRAM na WORKING-STORAGE (sem cláusula VALUE). É intencional ou defeito? O comportamento depende da inicialização de memória do CICS.
- WS-USRSEC-FILE ('USRSEC') e o copybook CSUSR01Y (SEC-USER-DATA) são declarados mas não usados neste programa; confirmar se é resíduo.
- WS-RESP-CD/WS-REAS-CD do RECEIVE MAP não são testados: qual deve ser o comportamento esperado em MAPFAIL (ENTER sem digitar nada) na versão Java?
- Os programas de destino (COUSR00C, COUSR01C, COUSR02C, COUSR03C, COTRTLIC, COTRTUPC) e o próprio COSGN00C não foram fornecidos; o que cada um espera em CDEMO-PGM-CONTEXT = 0 e nos campos CDEMO-FROM-* não pode ser confirmado aqui.
- A linha comentada indica que CDEMO-ADMIN-OPT-COUNT era 4 antes da versão Db2; ambientes sem Db2 podem precisar das opções 5 e 6 desativadas, mas isso não está no fonte.

### COBIL00C

Programa CICS online (transação CB00) de pagamento de fatura: o usuário informa o número da conta, o programa lê a conta e mostra o saldo atual e, se o usuário confirmar com Y, paga o saldo inteiro. O pagamento grava uma nova transação no arquivo TRANSACT (tipo '02', categoria 2, descrição 'BILL PAYMENT - ONLINE', valor igual ao saldo) com ID igual ao maior ID existente mais 1, e regrava a conta com o saldo subtraído do valor pago. A navegação é pseudo-conversacional: PF3 volta ao programa chamador (ou ao menu COMEN01C), PF4 limpa a tela e sem COMMAREA o controle vai para o login COSGN00C.

| Id | Regra | Tipo | Status |
|---|---|---|---|
| R01 | Sem COMMAREA, volta ao login | controle_fluxo | verificada |
| R02 | Primeira entrada no programa | controle_fluxo | verificada |
| R03 | Tratamento das teclas na reentrada | decisao | verificada |
| R04 | Transferência para outra tela (XCTL) | controle_fluxo | verificada |
| R05 | Número da conta obrigatório | validacao | verificada |
| R06 | Interpretação do campo de confirmação | decisao | verificada |
| R07 | Leitura da conta com bloqueio para atualização | leitura_dados | verificada |
| R08 | Exibição do saldo atual | formatacao | verificada |
| R09 | Conta sem saldo a pagar | validacao | verificada |
| R10 | Pedido de confirmação antes de pagar | decisao | verificada |
| R11 | Obtenção do cartão da conta | leitura_dados | verificada |
| R12 | Geração do ID da transação de pagamento | calculo | verificada |
| R13 | Montagem do registro da transação de pagamento | atualizacao_dados | verificada |
| R14 | Data e hora da transação | formatacao | verificada |
| R15 | Gravação da transação de pagamento | atualizacao_dados | verificada |
| R16 | Cálculo do novo saldo da conta | calculo | verificada |
| R17 | Regravação da conta | atualizacao_dados | verificada |
| R18 | Limpeza da tela | formatacao | verificada |
| R19 | Cabeçalho e envio da tela | formatacao | verificada |
| R20 | Retorno pseudo-conversacional | controle_fluxo | verificada |

Perguntas para o negócio:

- O fato de erros na leitura do CXACAIX, no STARTBR/READPREV do TRANSACT e no WRITE da transação não impedirem a atualização do saldo é intencional ou defeito? A migração deve reproduzir esse comportamento?
- O significado de negócio de TRAN-TYPE-CD '02' e TRAN-CAT-CD 2 depende de tabelas de tipo/categoria de transação que não estão nesta requisição.
- Quais programas preenchem CDEMO-CB00-TRN-SELECTED e com que conteúdo? O nome sugere uma transação selecionada, mas o campo é usado como número de conta; a análise estática não lista chamadores (called_by vazio).
- O comportamento de COMEN01C e COSGN00C (destinos de XCTL) não está nesta requisição.
- O status da conta (ACCT-ACTIVE-STATUS) não é verificado: pagamento em conta inativa é permitido de propósito?
- Os campos de ciclo (ACCT-CURR-CYC-CREDIT/ACCT-CURR-CYC-DEBIT) não são atualizados no pagamento; algum processo batch faz esse lançamento a partir do TRANSACT?
- Se uma conta tiver vários cartões, qual registro o índice alternativo CXACAIX devolve na leitura direta pela conta? Depende da definição do AIX, que não está aqui.
- Todos os TRAN-ID gravados no TRANSACT por outros programas são numéricos? Caso contrário, o MOVE para WS-TRAN-ID-NUM e o cálculo do próximo ID têm resultado imprevisível.

### COBSWAIT

Utilitário batch do CardDemo que suspende a execução do job por um tempo informado em centésimos de segundo. O programa lê um valor de 8 posições da entrada SYSIN, converte esse valor para um campo numérico binário e chama a rotina Assembler MVSWAIT passando esse tempo. Depois do retorno da rotina, o programa termina. Não lê nem grava arquivos de negócio.

| Id | Regra | Tipo | Status |
|---|---|---|---|
| R01 | Leitura do tempo de espera a partir da SYSIN | leitura_dados | verificada |
| R02 | Conversão do valor lido para tempo numérico binário | formatacao | verificada |
| R03 | Espera pelo tempo informado via rotina MVSWAIT | controle_fluxo | verificada |
| R04 | Encerramento do programa após a espera | controle_fluxo | verificada |

Perguntas para o negócio:

- O comportamento da rotina Assembler MVSWAIT (unidade efetiva, limites, códigos de retorno) não está no material fornecido; é preciso obter o fonte para a reescrita.
- O cabeçalho fala em PARM, mas o programa lê o valor da SYSIN; qual valor o job WAITSTEP fornece na SYSIN e em que formato (alinhamento, zeros à esquerda)?
- Qual deve ser o comportamento esperado quando o valor lido não é numérico ou está em branco?
- O programa não define código de retorno; o job WAITSTEP depende de algum RC específico deste passo?

### COBTUPDT

Programa batch (job MNTTRDB2) que mantém a tabela DB2 CARDDEMO.TRANSACTION_TYPE a partir de um arquivo sequencial de entrada (DD INPFILE). Cada registro traz um código de operação (A = incluir, U = atualizar descrição, D = excluir, * = comentário), o código do tipo de transação (2 posições) e a descrição (50 posições). Erros (tipo de operação inválido, registro não encontrado ou SQLCODE negativo) são exibidos e marcam RETURN-CODE 4, mas o processamento continua com os registros seguintes; ao fim do arquivo o programa fecha a entrada e termina.

| Id | Regra | Tipo | Status |
|---|---|---|---|
| R01 | Falha na abertura do arquivo de entrada não interrompe o programa | tratamento_erro | verificada |
| R02 | Leitura sequencial e detecção de fim de arquivo | leitura_dados | verificada |
| R03 | Laço principal: processar todos os registros e encerrar | controle_fluxo | verificada |
| R04 | Seleção da operação pelo código do registro | decisao | verificada |
| R05 | Linha de comentário é ignorada | decisao | verificada |
| R06 | Código de operação inválido gera erro | validacao | verificada |
| R07 | Inclusão de tipo de transação | atualizacao_dados | verificada |
| R08 | Resultado da inclusão | tratamento_erro | verificada |
| R09 | Atualização da descrição do tipo de transação | atualizacao_dados | verificada |
| R10 | Resultado da atualização | tratamento_erro | verificada |
| R11 | Exclusão de tipo de transação | atualizacao_dados | verificada |
| R12 | Resultado da exclusão | tratamento_erro | verificada |
| R13 | Rotina de erro: exibe a mensagem e marca RETURN-CODE 4, sem interromper | tratamento_erro | verificada |
| R14 | Formato da mensagem de erro SQL | formatacao | verificada |

Perguntas para o negócio:

- O programa não emite COMMIT nem ROLLBACK; a confirmação das alterações depende de como o job MNTTRDB2 executa o programa sob DB2 (fonte do JCL não fornecido). Em caso de erro, alterações de outros registros não são desfeitas.
- Como o job MNTTRDB2 e os passos seguintes tratam RC 4 (aviso ou falha) não aparece no material fornecido.
- Existem restrições de integridade referencial sobre CARDDEMO.TRANSACTION_TYPE (ex.: exclusão de um tipo ainda usado por outras tabelas)? Se existirem, o DELETE retornaria SQLCODE negativo e cairia no tratamento de erro; não é possível confirmar com este fonte.
- Quem gera o arquivo INPFILE e se há validação prévia de seu conteúdo (códigos de operação, códigos de tipo, descrições) não é conhecido.
- Confirmar se os espaços à direita da descrição (campo fixo X(50)) ficam gravados na coluna VARCHAR(50) e se isso afeta os programas online que leem a tabela.
- Confirmar o comportamento real em caso de falha no OPEN (possível laço sem fim, já que só AT END encerra a leitura).
- A declaração DCLTRANSACTION-TYPE (DCLTRTYP) é incluída mas suas variáveis não são usadas; o SQL usa diretamente os campos do registro de entrada.

### COCRDLIC

Programa CICS online (transação CCLI) que lista cartões de crédito do arquivo CARDDAT em páginas de até 7 linhas, com filtros opcionais por número de conta (11 dígitos) e número de cartão (16 dígitos). Permite paginar para frente (PF8) e para trás (PF7), voltar ao menu (PF3) e selecionar uma única linha com 'S' (transfere para o detalhe do cartão, COCRDSLC) ou 'U' (transfere para a atualização do cartão, COCRDUPC). Funciona em modo pseudo-conversacional, guardando a chave do primeiro e do último cartão da página e o número da página na COMMAREA.

| Id | Regra | Tipo | Status |
|---|---|---|---|
| R01 | Inicialização do contexto na primeira execução | decisao | verificada |
| R02 | Recuperação do contexto a partir da COMMAREA | leitura_dados | verificada |
| R03 | Recomeço ao chegar de outro programa | decisao | verificada |
| R04 | Mapeamento da tecla pressionada (PF13-PF24 equivalem a PF1-PF12) | controle_fluxo | verificada |
| R05 | Leitura e crítica da tela somente na reentrada do próprio programa | decisao | verificada |
| R06 | Teclas aceitas; qualquer outra é tratada como ENTER | validacao | verificada |
| R07 | PF3 dentro da lista volta ao menu principal | controle_fluxo | verificada |
| R08 | Desliga o indicador de última página quando a tecla não é PF8 | controle_fluxo | verificada |
| R09 | Erro de entrada: reexibir a tela com a mensagem | tratamento_erro | verificada |
| R10 | PF7 na primeira página: não há página anterior | decisao | verificada |
| R11 | PF3 ou reentrada vinda de outro programa: recomeça a lista | decisao | verificada |
| R12 | Página seguinte (PF8) | controle_fluxo | verificada |
| R13 | Página anterior (PF7 fora da primeira página) | controle_fluxo | verificada |
| R14 | Seleção 'S': transferir para o detalhe do cartão | controle_fluxo | verificada |
| R15 | Seleção 'U': transferir para a atualização do cartão | controle_fluxo | verificada |
| R16 | Demais situações: reexibir a página atual | controle_fluxo | verificada |
| R17 | Retorno pseudo-conversacional preservando o contexto | atualizacao_dados | verificada |
| R18 | Filtro de conta não informado | validacao | verificada |
| R19 | Filtro de conta deve ser numérico de 11 dígitos | validacao | verificada |
| R20 | Filtro de cartão não informado | validacao | verificada |
| R21 | Filtro de cartão deve ser numérico de 16 dígitos | validacao | verificada |
| R22 | Só uma linha pode ser selecionada por vez | validacao | verificada |
| R23 | Códigos de seleção válidos e linha selecionada | validacao | verificada |
| R24 | Montagem de uma página lendo para frente (até 7 cartões) | leitura_dados | verificada |
| R25 | Guarda do primeiro cartão da página e ajuste do número da página | atualizacao_dados | verificada |
| R26 | Verificação de existência de próxima página | decisao | verificada |
| R27 | Fim do arquivo antes de completar a página; nenhum registro encontrado | decisao | verificada |
| R28 | Erro de leitura do arquivo de cartões | tratamento_erro | verificada |
| R29 | Montagem de uma página lendo para trás (PF7) | leitura_dados | verificada |
| R30 | Filtro de registros por conta e por cartão | decisao | verificada |
| R31 | Exibição das linhas da lista | formatacao | verificada |
| R32 | Proteção e destaque das colunas de seleção | formatacao | verificada |
| R33 | Reexibição dos filtros na tela | formatacao | verificada |
| R34 | Destaque de erro nos filtros e posição do cursor | formatacao | verificada |
| R35 | Controle de mensagem no fim da lista com PF8 | decisao | verificada |
| R36 | Mensagem informativa de instrução e mensagem de erro na tela | formatacao | verificada |
| R37 | Cabeçalho da tela: data, hora e número da página | formatacao | verificada |

Perguntas para o negócio:

- O cabeçalho do programa diz que administradores veem todos os cartões e usuários comuns só os da conta da COMMAREA, mas não há no código nenhum teste de CDEMO-USRTYP-ADMIN nem filtro automático por CDEMO-ACCT-ID; além disso, o programa força CDEMO-USER-TYPE = 'U' na primeira execução, ao recomeçar e antes de cada XCTL. Essa restrição de acesso existe em outro lugar ou é uma lacuna do programa?
- WS-SCREEN-DATA está declarado com nível 05 logo após itens de nível 10 de WS-THIS-PROGCOMMAREA. Não está claro se o compilador o inclui no contexto gravado na COMMAREA; disso depende se as linhas usadas na seleção 'S'/'U' (WS-ROW-ACCTNO, WS-ROW-CARD-NUM) são as exibidas na interação anterior.
- Qual o comportamento real, no ambiente de produção, da avaliação de VIEW-REQUESTED-ON/UPDATE-REQUESTED-ON com I-SELECTED = 0 (índice fora da faixa)? Há opção de compilação SSRANGE ativa?
- Qual o significado dos valores de CARD-ACTIVE-STATUS (ex.: 'Y'/'N')? O domínio não está definido nos fontes fornecidos.
- A definição do arquivo CARDDAT (chave primária de 16 posições pelo número do cartão, duplicidade de chave que justifique o tratamento de DUPREC) e do índice CARDAIX não está entre os fontes; confirmar com a definição do cluster VSAM.
- Os campos ACCTSIDI e CARDSIDI da tela são justificados/preenchidos com zeros pelo BMS? Isso define se filtros com menos dígitos são aceitos ou rejeitados.
- Quais campos da COMMAREA os programas COCRDSLC, COCRDUPC e COMEN01C esperam receber? Os fontes desses programas não fazem parte desta análise.
- O campo COMP-3 WS-EDIT-SELECT-COUNTER, apontado nos fatores de risco, é declarado mas não é usado em nenhuma instrução; as instruções aritméticas do programa atuam sobre WS-CA-SCREEN-NUM (PIC 9(1)) e WS-SCRN-COUNTER (COMP). Confirmar que não há uso esperado do contador.

### COCRDSLC

Programa CICS online (transação CCDL) que exibe os detalhes de um cartão de crédito: nome gravado no cartão, mês e ano de validade e status. Recebe o número da conta e do cartão digitados na tela COCRDSL (mapa CCRDSLA) ou já validados pela lista de cartões (COCRDLIC), valida os critérios e lê o arquivo CARDDAT pela chave número do cartão. Funciona em modo pseudo-conversacional, devolvendo o controle ao CICS com a COMMAREA, e com PF3 transfere o controle ao programa chamador ou ao menu principal (COMEN01C).

| Id | Regra | Tipo | Status |
|---|---|---|---|
| R01 | Reinicialização ou recuperação do contexto da COMMAREA | decisao | verificada |
| R02 | Mapeamento das teclas PF13 a PF24 para PF1 a PF12 | controle_fluxo | verificada |
| R03 | Somente ENTER e PF3 são teclas válidas | validacao | verificada |
| R04 | PF3: retorno ao programa chamador ou ao menu principal | controle_fluxo | verificada |
| R05 | Entrada a partir da lista de cartões: consulta direta sem revalidação | decisao | verificada |
| R06 | Entrada a partir de outro contexto: tela em branco para coleta de critérios | controle_fluxo | verificada |
| R07 | Reentrada: validar critérios e, se corretos, consultar o cartão | decisao | verificada |
| R08 | Cenário de dados inesperado | tratamento_erro | verificada |
| R09 | Asterisco ou espaços nos critérios equivalem a não informado | validacao | verificada |
| R10 | Número da conta é obrigatório e não pode ser zero | validacao | verificada |
| R11 | Número da conta deve ser numérico de 11 dígitos | validacao | verificada |
| R12 | Número do cartão é obrigatório e não pode ser zero | validacao | verificada |
| R13 | Número do cartão deve ser numérico de 16 dígitos | validacao | verificada |
| R14 | Precedência das mensagens de erro: conta antes do cartão | decisao | verificada |
| R15 | Nenhum critério informado | validacao | verificada |
| R16 | Leitura do cartão somente pelo número do cartão | leitura_dados | verificada |
| R17 | Cartão encontrado | decisao | verificada |
| R18 | Cartão não encontrado | tratamento_erro | verificada |
| R19 | Erro inesperado na leitura do arquivo de cartões | tratamento_erro | verificada |
| R20 | Exibição dos dados do cartão encontrado | formatacao | verificada |
| R21 | Reexibição dos critérios de busca | formatacao | verificada |
| R22 | Mensagem informativa padrão | formatacao | verificada |
| R23 | Critérios protegidos quando a consulta vem da lista de cartões | decisao | verificada |
| R24 | Posicionamento do cursor | formatacao | verificada |
| R25 | Destaque de campos com erro ou em branco | formatacao | verificada |
| R26 | Data e hora no cabeçalho da tela | formatacao | verificada |
| R27 | Envio da tela e marcação de reentrada | controle_fluxo | verificada |
| R28 | Retorno pseudo-conversacional com a COMMAREA | controle_fluxo | verificada |
| R29 | Rotina de abend | tratamento_erro | verificada |

Perguntas para o negócio:

- A conta informada deveria ser conferida com a conta do cartão lido (CARD-ACCT-ID)? Hoje a leitura usa só o número do cartão e a linha que montaria a chave com a conta está comentada.
- O parágrafo 9150-GETCARD-BYACCT (CARDAIX) nunca é executado: é código morto ou uma funcionalidade prevista e não ligada?
- Como o mapa BMS COCRDSL preenche os campos de entrada quando o usuário digita menos de 11 (conta) ou 16 (cartão) posições? A definição BMS não foi fornecida, e isso decide se valores curtos são rejeitados pelo teste NUMERIC.
- Quais são os valores válidos e o significado de CARD-ACTIVE-STATUS? Não há definição no fonte fornecido.
- Qual é o formato real de CARD-EXPIRAION-DATE no arquivo CARDDAT? O REDEFINES pressupõe ano nas posições 1-4, mês em 6-7 e dia em 9-10.
- CDEMO-LAST-MAPSET é preenchido pelo programa COCRDLIC com 'COCRDLI'? Isso não aparece neste fonte e determina se os critérios ficam protegidos.
- O comportamento de CC-ACCT-ID-N EQUAL ZEROS e CC-CARD-NUM-N EQUAL ZEROS quando o conteúdo não é numérico depende do compilador; confirmar a semântica para reproduzir em Java.
- A cópia dos copybooks CVCUS01Y (cliente) e CSUSR01Y (usuário) não é usada no fluxo; confirmar que não há uso indireto.
- Qual o conteúdo da área WS-THIS-PROGCOMMAREA (CA-FROM-PROGRAM, CA-FROM-TRANID) esperado de outros programas? Ela é transportada, mas não é lida nem preenchida por este programa.

### COCRDUPC

Programa CICS online (transação CCUP) que permite consultar e alterar os dados de um cartão de crédito: nome gravado no cartão, situação ativa (Y/N) e mês e ano de validade. O usuário informa conta e cartão (ou chega com essas chaves da lista de cartões COCRDLIC); o programa lê o registro no arquivo CARDDAT pelo número do cartão, valida as alterações, pede confirmação com PF5 e então regrava o registro com bloqueio e verificação de alteração concorrente. Funciona em pseudo-conversação, guardando o estado (CCUP-CHANGE-ACTION) e os valores antigos e novos na COMMAREA, e volta ao chamador ou ao menu COMEN01C com PF3.

| Id | Regra | Tipo | Status |
|---|---|---|---|
| R01 | Inicialização ou restauração do contexto | controle_fluxo | verificada |
| R02 | Teclas aceitas em cada estado | validacao | verificada |
| R03 | Saída para o chamador ou menu (PF3 ou fim de atualização vinda da lista) | decisao | verificada |
| R04 | Entrada vinda da lista de cartões: busca direta dos dados | decisao | verificada |
| R05 | Primeira entrada: pedir as chaves de busca | controle_fluxo | verificada |
| R06 | Após atualização concluída ou falha: reiniciar a busca | controle_fluxo | verificada |
| R07 | Ciclo normal: receber, validar, decidir e responder | controle_fluxo | verificada |
| R08 | '*' ou brancos na tela significam campo não informado | formatacao | verificada |
| R09 | Validação do número da conta (chave de busca) | validacao | verificada |
| R10 | Validação do número do cartão (chave de busca) | validacao | verificada |
| R11 | Nenhum critério de busca informado | validacao | verificada |
| R12 | Detecção de ausência de alteração (sem diferenciar maiúsculas) | decisao | verificada |
| R13 | Sem nova validação quando não há alteração ou na confirmação | decisao | verificada |
| R14 | Validação do nome gravado no cartão | validacao | verificada |
| R15 | Validação da situação ativa do cartão | validacao | verificada |
| R16 | Validação do mês de validade | validacao | verificada |
| R17 | Validação do ano de validade | validacao | verificada |
| R18 | Alterações válidas passam a aguardar confirmação | decisao | verificada |
| R19 | Prioridade das mensagens de erro: a primeira prevalece | tratamento_erro | verificada |
| R20 | Leitura do cartão somente pelo número do cartão | leitura_dados | verificada |
| R21 | Tratamento de erro na leitura do cartão | tratamento_erro | verificada |
| R22 | Carga dos valores antigos a partir do registro lido | formatacao | verificada |
| R23 | Buscar detalhes ou cancelar alterações (PF12) | decisao | verificada |
| R24 | Confirmação com PF5 grava e define o resultado | decisao | verificada |
| R25 | Bloqueio do registro para atualização | tratamento_erro | verificada |
| R26 | Controle de concorrência: registro alterado por outro usuário | validacao | verificada |
| R27 | Montagem do registro atualizado | atualizacao_dados | verificada |
| R28 | Regravação do cartão e falha na regravação | atualizacao_dados | verificada |
| R29 | Proteção dos campos da tela conforme o estado | formatacao | verificada |
| R30 | Conteúdo exibido, destaque de erros e cursor | formatacao | verificada |
| R31 | Mensagem informativa conforme o estado | formatacao | verificada |
| R32 | Data e hora no cabeçalho da tela | formatacao | verificada |
| R33 | Situação inesperada e abend | tratamento_erro | verificada |

Perguntas para o negócio:

- CCUP-NEW-CVV-CD nunca recebe o CVV lido; confirmar com o negócio se a regravação do cartão pode alterar ou corromper o CVV em produção e qual deve ser o comportamento na versão Java (preservar CARD-CVV-CD do registro lido?).
- A conta digitada é gravada em CARD-ACCT-ID sem conferência com a conta dona do cartão. É intencional permitir mudar a conta do cartão por esta tela, ou a leitura deveria usar também a conta (há a constante CARDAIX, LIT-CARDFILENAME-ACCT-PATH, definida e não usada)?
- A definição BMS do mapa COCRDUP não foi fornecida (só o copybook). Não se sabe se o campo escuro do dia (EXPDAY) e os campos protegidos têm FSET no mapa; se o dia não retornar na RECEIVE, CCUP-NEW-EXPDAY ficaria com LOW-VALUES, afetando a data gravada e a detecção de 'sem alteração'.
- Comportamento das condições VALID-MONTH e VALID-YEAR (PIC 9 redefinindo PIC X) quando o usuário digita caracteres não numéricos ou um único dígito com espaço: depende do compilador e das opções de compilação, que não estão nos fontes.
- Comportamento de FUNCTION LENGTH(FUNCTION TRIM(...)) quando CARD-NAME-CHECK fica só com espaços, e se o nome recebido da tela pode conter LOW-VALUES à direita (que não são convertidos em espaço pelo INSPECT), o que faria nomes válidos serem rejeitados.
- O que o CICS faz se CARD-UPDATE-NUM (vindo da tela) diferir da chave lida com UPDATE: a definição do arquivo CARDDAT no CSD não está nos fontes.
- O dataset CARDDATA.VSAM.KSDS é gravado também por processos batch; as regras de convivência (janelas, bloqueios) não aparecem neste programa.
- O comportamento dos programas COCRDLIC e COMEN01C ao receber o controle (e o uso de CDEMO-ACCT-ID/CDEMO-CARD-NUM zerados) não está nos fontes fornecidos.

### CODATE01

Programa online CICS (transação CDRD, segundo a análise estática) disparado por gatilho do IBM MQ. Abre a fila de erros CARD.DEMO.ERROR, descobre pelo gatilho (MQTM) o nome da fila de entrada, abre essa fila e a fila de resposta fixa CARD.DEMO.REPLY.DATE e consome as mensagens de requisição uma a uma, com espera de até 5 segundos. Para cada mensagem recebida, obtém a data e a hora do sistema CICS e envia à fila de resposta o texto 'SYSTEM DATE : MM-DD-AAAA' seguido de 'SYSTEM TIME : hh:mm:ss', com o MsgId e o CorrelId da requisição; o conteúdo da requisição não é usado. Qualquer falha de MQ ou do RETRIEVE gera uma mensagem de erro na fila de erros e encerra o programa.

| Id | Regra | Tipo | Status |
|---|---|---|---|
| R01 | Abertura da fila de erros antes de qualquer processamento | tratamento_erro | verificada |
| R02 | Identificação da fila de entrada pelo gatilho e definição da fila de resposta | decisao | verificada |
| R03 | Falha no RETRIEVE do gatilho | tratamento_erro | verificada |
| R04 | Abertura das filas de entrada e de resposta | tratamento_erro | verificada |
| R05 | Laço de consumo das requisições com espera de 5 segundos | controle_fluxo | verificada |
| R06 | Confirmação (syncpoint) a cada requisição atendida | atualizacao_dados | verificada |
| R07 | Recebimento da requisição e guarda dos identificadores | leitura_dados | verificada |
| R08 | Erro na leitura da fila de entrada | tratamento_erro | verificada |
| R09 | Obtenção e formatação da data e hora do sistema | formatacao | verificada |
| R10 | Montagem do texto de resposta com data e hora | formatacao | verificada |
| R11 | Envio da resposta à fila CARD.DEMO.REPLY.DATE | atualizacao_dados | verificada |
| R12 | Erro na gravação da resposta | tratamento_erro | verificada |
| R13 | Registro de erros na fila CARD.DEMO.ERROR | tratamento_erro | verificada |
| R14 | Encerramento: fechamento das filas abertas e retorno ao CICS | controle_fluxo | verificada |
| R15 | Erro no fechamento de filas | tratamento_erro | verificada |

Perguntas para o negócio:

- Os copybooks do MQ (CMQGMOV, CMQPMOV, CMQMDV, CMQODV, CMQV, CMQTML) não foram fornecidos; o significado das constantes e de MQTM-QNAME foi assumido como o padrão do IBM MQ.
- A definição da transação CDRD e do processo de gatilho (qual fila dispara o programa) não aparece no fonte; o nome da fila de entrada só é conhecido em tempo de execução.
- O conteúdo da requisição (WS-FUNC, WS-KEY) e a fila de resposta do solicitante (SAVE-REPLY2Q) são ignorados: isso é intencional ou a resposta deveria ir para MQMD-REPLYTOQ e depender da função pedida?
- Em caso de erro, o programa grava na fila de erros e termina com EXEC CICS RETURN sem rollback explícito; a requisição lida sob syncpoint será confirmada (consumida) ou desfeita? Depende do comportamento de fim de tarefa do CICS.
- O separador de hora padrão de TIMESEP e o fuso horário do ASKTIME dependem da configuração do CICS; a regra de normalização de data/hora no comparador da migração precisa ser definida.
- O comportamento do PERFORM recursivo de 8000-TERMINATION nas falhas de MQCLOSE depende do compilador e das opções de execução.

### COMEN01C

Programa CICS online (transação CM00) que exibe o menu principal do CardDemo para usuários comuns. Na primeira entrada monta e envia a tela COMEN1A com as opções da tabela CDEMO-MENU-OPT (11 opções); nas reentradas lê a opção digitada, valida o número e o tipo de usuário e transfere o controle (XCTL) para o programa associado à opção, repassando a commarea. A tecla PF3 ou a ausência de commarea devolvem o usuário à tela de sign-on (COSGN00C); teclas não previstas geram mensagem de erro.

| Id | Regra | Tipo | Status |
|---|---|---|---|
| R01 | Sem commarea, volta para o sign-on | decisao | verificada |
| R02 | Primeira entrada no menu: marca reentrada e exibe o menu | controle_fluxo | verificada |
| R03 | Reentrada: decisão pela tecla pressionada | decisao | verificada |
| R04 | Retorno pseudo-conversacional para a transação CM00 | controle_fluxo | verificada |
| R05 | Normalização da opção digitada | formatacao | verificada |
| R06 | Validação do número da opção | validacao | verificada |
| R07 | Bloqueio de opção exclusiva de administrador para usuário comum | validacao | verificada |
| R08 | Opção COPAUS0C só é chamada se o programa estiver instalado | decisao | verificada |
| R09 | Aviso de opção não instalada (COPAUS0C) | tratamento_erro | verificada |
| R10 | Aviso de opção ainda não disponível (programa DUMMY) | decisao | verificada |
| R11 | Transferência para o programa da opção escolhida | controle_fluxo | verificada |
| R12 | Retorno ao sign-on com destino padrão | controle_fluxo | verificada |
| R13 | Envio da tela do menu com mensagem | formatacao | verificada |
| R14 | Cabeçalho com títulos, transação, programa, data e hora | formatacao | verificada |
| R15 | Montagem da lista de opções do menu | formatacao | verificada |
| R16 | Inicialização do indicador de erro e da mensagem a cada execução | controle_fluxo | verificada |

Perguntas para o negócio:

- O comportamento dos programas chamados por XCTL (COACTVWC, COACTUPC, COCRDLIC, COCRDSLC, COCRDUPC, COTRN00C, COTRN01C, COTRN02C, CORPT00C, COBIL00C, COPAUS0C, COSGN00C) não está no material fornecido.
- Sem commarea (EIBCALEN = 0), o código grava COSGN00C em CDEMO-FROM-PROGRAM e não em CDEMO-TO-PROGRAM; o destino depende do valor inicial de CDEMO-TO-PROGRAM na working storage, que não tem VALUE. É intencional ou um defeito? A migração deve fixar o destino em COSGN00C?
- Quando a opção é inválida, o índice WS-OPTION (0 ou maior que 12) é usado em CDEMO-MENU-OPT-USRTYPE sem proteção. O comportamento real depende das opções de compilação (ex.: verificação de limites); qual comportamento deve ser reproduzido?
- A resposta do RECEIVE MAP (WS-RESP-CD/WS-REAS-CD) não é verificada; não se sabe o que o programa deve fazer em caso de MAPFAIL ou outro erro de recepção.
- Apenas COPAUS0C é verificado com INQUIRE PROGRAM antes do XCTL; para os demais programas não há tratamento caso não estejam instalados (sem HANDLE/RESP no XCTL). Qual o comportamento esperado nesse caso?
- WS-USRSEC-FILE ('USRSEC') e o copybook CSUSR01Y são declarados mas não usados; as linhas que copiariam usuário e tipo para a commarea estão comentadas. Confirmar que o tipo de usuário vem sempre preenchido pelo programa anterior na commarea.
- Conversão de caracteres não numéricos de WS-OPTION-X para WS-OPTION (PIC 9(02)) e o resultado do teste NUMERIC dependem do compilador; confirmar o comportamento esperado para entradas com letras ou LOW-VALUES.

### COPAUA0C

Programa CICS online (transação CP00), acionado por gatilho MQ, que lê da fila de requisições pedidos de autorização de cartão em formato separado por vírgulas e decide aprová-los ou recusá-los. Para cada pedido consulta o cruzamento cartão-conta (CCXREF), a conta (ACCTDAT), o cliente (CUSTDAT) e o segmento de resumo de autorizações pendentes no IMS (PAUTSUM0), e compara o valor da transação com o limite disponível. Responde na fila de resposta (código 00 ou 05, motivo e valor aprovado), atualiza ou cria o resumo PAUTSUM0 e insere o detalhe PAUTDTL1 no IMS. Processa mensagens até a fila esvaziar ou até ultrapassar o limite de 500 mensagens processadas, com SYNCPOINT após cada uma.

| Id | Regra | Tipo | Status |
|---|---|---|---|
| R01 | Laço de processamento com limite de mensagens | controle_fluxo | verificada |
| R02 | Confirmação por pedido (SYNCPOINT) | controle_fluxo | verificada |
| R03 | Abertura da fila de requisições a partir do gatilho | tratamento_erro | verificada |
| R04 | Leitura da fila de requisições com espera e fim de fila | leitura_dados | verificada |
| R05 | Decomposição do pedido em campos | formatacao | verificada |
| R06 | Conversão do valor da transação | calculo | verificada |
| R07 | Valores iniciais da decisão a cada pedido | decisao | verificada |
| R08 | Agendamento do PSB IMS com nova tentativa | tratamento_erro | verificada |
| R09 | Busca do cartão no cruzamento XREF | validacao | verificada |
| R10 | Consultas e gravação condicionadas ao cartão encontrado | controle_fluxo | verificada |
| R11 | Leitura da conta | leitura_dados | verificada |
| R12 | Leitura do cliente | leitura_dados | verificada |
| R13 | Leitura do resumo de autorizações da conta (IMS) | leitura_dados | verificada |
| R14 | Limite disponível pelo resumo IMS | calculo | verificada |
| R15 | Limite disponível pela conta quando não há resumo | calculo | verificada |
| R16 | Recusa sem resumo e sem conta | decisao | verificada |
| R17 | Código de resposta e valor aprovado | decisao | verificada |
| R18 | Motivo da resposta | decisao | verificada |
| R19 | Montagem da mensagem de resposta | formatacao | verificada |
| R20 | Envio da resposta na fila de resposta | outro | verificada |
| R21 | Criação do resumo IMS quando não existe | atualizacao_dados | verificada |
| R22 | Limites do resumo copiados da conta | atualizacao_dados | verificada |
| R23 | Acumuladores do resumo para pedido aprovado | calculo | verificada |
| R24 | Acumuladores do resumo para pedido recusado | calculo | verificada |
| R25 | Gravação do resumo: substituir ou inserir | atualizacao_dados | verificada |
| R26 | Chave do detalhe com data e hora invertidas | calculo | verificada |
| R27 | Conteúdo e inserção do detalhe da autorização | atualizacao_dados | verificada |
| R28 | Registro de erros e encerramento em erro crítico | tratamento_erro | verificada |
| R29 | Encerramento normal: liberar PSB e fechar a fila | controle_fluxo | verificada |

Perguntas para o negócio:

- Os copybooks MQ (CMQODV, CMQMDV, CMQV, CMQTML, CMQPMOV, CMQGMOV) não foram fornecidos; a unidade de WS-WAIT-INTERVAL (5000) e de MQMD-EXPIRY (50) e os valores das constantes MQ não podem ser confirmados aqui.
- 8400-UPDATE-SUMMARY soma PA-TRANSACTION-AMT (do pedido anterior) ao total recusado: é defeito a corrigir na migração (usar o valor do pedido atual) ou comportamento a reproduzir?
- WS-RESP-LENGTH não é reiniciado entre pedidos, acumulando respostas na mesma mensagem MQ: confirmar se em produção só é processado um pedido por execução ou se é defeito.
- WS-PAUT-SMRY-SEG-FLG não é reiniciado quando o cartão não está no XREF, podendo aprovar com dados do resumo do pedido anterior: confirmar se é defeito.
- Em pedido aprovado, PA-CASH-BALANCE é zerado: a intenção de negócio (zerar saldo de saque a cada aprovação) precisa ser confirmada.
- Após erro crítico, 9990-END-ROUTINE executa EXEC CICS RETURN sem SYNCPOINT ROLLBACK explícito: confirmar se as atualizações IMS já feitas no pedido corrente são confirmadas ou desfeitas pelo ambiente CICS/IMS, considerando que a resposta MQ já pode ter sido enviada.
- O programa não verifica situação da conta (ACCT-ACTIVE-STATUS), validade do cartão (PA-RQ-CARD-EXPIRY-DATE) nem fraude; os motivos 4200, 4300, 5100 e 5200 nunca são gerados. Essas verificações existem em outro programa ou estão pendentes (5600-READ-PROFILE-DATA está vazio)?
- Os nomes de arquivo CARDDAT e CARDAIX são declarados (WS-CARDFILENAME, WS-CARDFILENAME-ACCT-PATH) mas não usados neste programa.
- Comportamento de FUNCTION NUMVAL com valor em texto inválido ou vazio não é tratado no programa; definir o comportamento esperado na migração.
- O erro de leitura da fila (M003) é classificado como subsistema CICS (ERR-CICS) e usa PA-CARD-NUM (do detalhe anterior) como chave do evento: confirmar se é intencional.

### COPAUS0C

Programa CICS online (transação CPVS) que mostra a visão resumida das autorizações pendentes de uma conta de cartão. A partir do número da conta informado na tela ou recebido na COMMAREA, lê o cruzamento cartão-conta (CXACAIX), a conta (ACCTDAT) e o cliente (CUSTDAT), lê no IMS o segmento-resumo PAUTSUM0 e lista os detalhes PAUTDTL1 em páginas de 5 linhas, com navegação por PF7/PF8. Quando o usuário marca uma linha com 'S', transfere o controle para COPAUS1C (detalhe da autorização); PF3 volta ao menu COMEN01C.

| Id | Regra | Tipo | Status |
|---|---|---|---|
| R01 | Primeira execução sem COMMAREA | controle_fluxo | verificada |
| R02 | Entrada vinda de outro programa: conta recebida na COMMAREA | decisao | verificada |
| R03 | Tratamento da tecla pressionada | controle_fluxo | verificada |
| R04 | Número da conta obrigatório | validacao | verificada |
| R05 | Número da conta deve ser numérico | validacao | verificada |
| R06 | Identificação da linha selecionada | decisao | verificada |
| R07 | Seleção 'S' abre o detalhe da autorização | decisao | verificada |
| R08 | Carga dos dados da conta reinicia na primeira página | controle_fluxo | verificada |
| R09 | Leitura do cruzamento cartão-conta pelo número da conta | leitura_dados | verificada |
| R10 | Leitura do cadastro da conta | leitura_dados | verificada |
| R11 | Leitura do cadastro do cliente | leitura_dados | verificada |
| R12 | Erros nas leituras de cruzamento, conta e cliente | tratamento_erro | verificada |
| R13 | Montagem do nome do cliente | formatacao | verificada |
| R14 | Montagem do endereço do cliente | formatacao | verificada |
| R15 | Exibição dos limites de crédito e de saque da conta | formatacao | verificada |
| R16 | Leitura do resumo de autorizações pendentes no IMS | leitura_dados | verificada |
| R17 | Exibição dos totais do resumo de autorizações | formatacao | verificada |
| R18 | Agendamento do PSB do IMS | controle_fluxo | verificada |
| R19 | Liberação do PSB antes de enviar a tela | controle_fluxo | verificada |
| R20 | Montagem de uma página com até 5 autorizações | controle_fluxo | verificada |
| R21 | Leitura sequencial dos detalhes de autorização | leitura_dados | verificada |
| R22 | Reposicionamento por chave de autorização | leitura_dados | verificada |
| R23 | PF7: página anterior | decisao | verificada |
| R24 | PF8: próxima página | decisao | verificada |
| R25 | Formatação do valor, data e hora de cada autorização | formatacao | verificada |
| R26 | Situação de aprovação da autorização | decisao | verificada |
| R27 | Preenchimento da linha da lista e guarda da chave | formatacao | verificada |
| R28 | Limpeza das 5 linhas da lista | formatacao | verificada |
| R29 | PF3: retorno ao programa anterior | controle_fluxo | verificada |
| R30 | Retorno pseudo-conversacional | controle_fluxo | verificada |
| R31 | Cabeçalho da tela e envio | formatacao | verificada |

Perguntas para o negócio:

- A DBD da base de autorizações não foi fornecida: não é possível confirmar que os campos de busca ACCNTID e PAUT9CTS correspondem a PA-ACCT-ID e PA-AUTHORIZATION-KEY, nem a ordem dos segmentos filhos PAUTDTL1 (que define a ordem da lista).
- O formato de PA-AUTH-ORIG-DATE (AAMMDD?) e PA-AUTH-ORIG-TIME (HHMMSS?) é deduzido das posições usadas; confirmar com o programa que grava os detalhes.
- O resumo IMS é lido por CDEMO-ACCT-ID e não por XREF-ACCT-ID (linha 972 comentada). É intencional? Em caso de cruzamento não encontrado, os dados de cliente/conta e de autorizações podem ser de contas diferentes.
- O comportamento de COPAUS1C ao receber CDEMO-CPVS-PAU-SELECTED e CDEMO-CPVS-PAU-SEL-FLG não está neste fonte.
- O campo de status da conta na tela (ACCSTATO) nunca é preenchido; confirmar se deveria exibir ACCT-ACTIVE-STATUS.
- A lista exibe PA-APPROVED-AMT (valor aprovado) e não PA-TRANSACTION-AMT; para autorizações negadas o valor exibido depende do que foi gravado em PA-APPROVED-AMT. Confirmar se é o comportamento desejado.
- Não há limite para o número de páginas, mas a tabela de chaves de páginas anteriores tem 20 posições; definir o comportamento esperado na migração.
- WS-CARDFILENAME ('CARDDAT') e WS-CCXREF-FILE ('CCXREF') são declarados mas não usados.

### COPAUS1C

COPAUS1C é a tela CICS de detalhe de uma autorização pendente do CardDemo (transação CPVD, mapa COPAU1A do mapset COPAU01). Lê no IMS, via PSB PSBPAUTB, o segmento de resumo da conta (PAUTSUM0) e o detalhe da autorização selecionada (PAUTDTL1), e exibe os dados formatados (data, hora, valor aprovado, resposta, motivo, situação de fraude, estabelecimento). Pela tecla PF5 marca ou desmarca a autorização como fraude, chamando o programa COPAUS2C e regravando o segmento de detalhe; pela PF8 avança para a próxima autorização da mesma conta; pela PF3 volta ao resumo COPAUS0C.

| Id | Regra | Tipo | Status |
|---|---|---|---|
| R01 | Chamada sem área de comunicação volta ao resumo | controle_fluxo | verificada |
| R02 | Primeira entrada exibe o detalhe da autorização selecionada | controle_fluxo | verificada |
| R03 | Ação conforme a tecla pressionada na reentrada | decisao | verificada |
| R04 | Tecla inválida reexibe o detalhe com aviso | validacao | verificada |
| R05 | Retorno ao programa anterior | controle_fluxo | verificada |
| R06 | Encerramento pseudo-conversacional | controle_fluxo | verificada |
| R07 | Validação da conta e da autorização selecionada | validacao | verificada |
| R08 | Leitura do resumo da conta e do detalhe da autorização no IMS | leitura_dados | verificada |
| R09 | Interpretação do status IMS nas leituras | tratamento_erro | verificada |
| R10 | Agendamento do PSB com nova tentativa | tratamento_erro | verificada |
| R11 | Fim da unidade de trabalho após consulta | controle_fluxo | verificada |
| R12 | Formatação da data da autorização | formatacao | verificada |
| R13 | Formatação da hora da autorização | formatacao | verificada |
| R14 | Exibição do valor aprovado com truncamento à esquerda | formatacao | verificada |
| R15 | Indicação de aprovada ou recusada | decisao | verificada |
| R16 | Descrição do motivo da resposta pela tabela de motivos | decisao | verificada |
| R17 | Formatação da validade do cartão | formatacao | verificada |
| R18 | Exibição da situação de fraude | decisao | verificada |
| R19 | Cópia dos demais dados da autorização para a tela | formatacao | verificada |
| R20 | Dados da autorização só são exibidos sem erro | decisao | verificada |
| R21 | Alternância da marcação de fraude (PF5) | decisao | verificada |
| R22 | Envio da marcação de fraude ao COPAUS2C | atualizacao_dados | verificada |
| R23 | Decisão pelo resultado do COPAUS2C | tratamento_erro | verificada |
| R24 | Regravação do detalhe com a situação de fraude | atualizacao_dados | verificada |
| R25 | Falha na regravação desfaz a marcação | tratamento_erro | verificada |
| R26 | Navegação para a próxima autorização (PF8) | leitura_dados | verificada |
| R27 | Cabeçalho da tela com data e hora correntes | formatacao | verificada |
| R28 | Envio da tela com ou sem limpeza | formatacao | verificada |

Perguntas para o negócio:

- O que o COPAUS2C faz com WS-FRAUD-DATA (onde registra a fraude, se preenche PA-FRAUD-RPT-DATE no registro devolvido e em que condições devolve 'S' ou 'F')? O fonte não está na requisição.
- A regravação (DLI REPL) é feita após leituras GU/GNP sem 'hold' (GHU/GHNP). É preciso confirmar na PSB PSBPAUTB/PCB e no comportamento do IMS se o REPL é aceito nessas condições.
- O COPAUS2C participa da mesma unidade de trabalho CICS, de modo que o ROLLBACK deste programa desfaça também o que ele gravou?
- Qual o formato gravado de PA-AUTH-ORIG-DATE (supõe-se AAMMDD), PA-AUTH-ORIG-TIME (HHMMSS) e PA-CARD-EXPIRY-DATE (supõe-se MMAA)? O layout não declara.
- Em que ordem o GNP sequencial do PF8 devolve os detalhes da conta (sequência pela chave PAUT9CTS na DBD) e como a chave PA-AUTH-DATE-9C/PA-AUTH-TIME-9C é calculada (o sufixo 9C sugere complemento, o que inverteria a ordem cronológica)? A DBD e o programa gravador não estão na requisição.
- Como o COPAUS0C preenche CDEMO-CPVD-PAU-SELECTED e os demais campos CDEMO-CPVD-INFO antes de transferir o controle para este programa?
- A marcação de fraude deveria ser restrita por perfil de usuário (CDEMO-USER-TYPE)? O programa não faz essa verificação.

### COPAUS2C

Programa CICS online, chamado por COPAUS1C, que registra na tabela DB2 CARDDEMO.AUTHFRDS a marcação de fraude (ou a remoção da marcação) de uma autorização pendente recebida na COMMAREA. Monta o timestamp da autorização a partir da data original e do horário complementado da chave, copia os dados da autorização para a tabela e tenta um INSERT; se a linha já existe (SQLCODE -803), atualiza apenas o indicador de fraude e a data do registro. Devolve ao chamador o status (sucesso/falha), uma mensagem e a data corrente do registro de fraude.

| Id | Regra | Tipo | Status |
|---|---|---|---|
| R01 | Recuperação do horário da autorização a partir do horário complementado da chave | calculo | verificada |
| R02 | Montagem do timestamp textual da autorização | formatacao | verificada |
| R03 | Conversão do timestamp para o tipo TIMESTAMP do DB2 | formatacao | verificada |
| R04 | Data do registro de fraude devolvida na COMMAREA | atualizacao_dados | verificada |
| R05 | Cópia dos dados da autorização para o registro da tabela de fraude | atualizacao_dados | verificada |
| R06 | Inclusão da autorização na tabela de fraudes | atualizacao_dados | verificada |
| R07 | Inclusão bem-sucedida | decisao | verificada |
| R08 | Registro já existente leva à atualização | decisao | verificada |
| R09 | Atualização do indicador de fraude em linha existente | atualizacao_dados | verificada |
| R10 | Resultado da atualização | tratamento_erro | verificada |
| R11 | Erro de banco na inclusão | tratamento_erro | verificada |
| R12 | Retorno ao programa chamador | controle_fluxo | verificada |

Perguntas para o negócio:

- O formato de PA-AUTH-ORIG-DATE (assumido AAMMDD) e a codificação de PA-AUTH-TIME-9C (assumida 999999999 menos HHMMSSmmm) dependem dos programas que gravam o segmento de autorização, que não aparecem aqui.
- A chave única de CARDDEMO.AUTHFRDS não aparece no DECLARE; presume-se CARD_NUM + AUTH_TS, pois é o critério do UPDATE após -803. Confirmar na DDL da tabela.
- O DCLGEN cita a tabela AWSTSSC.AUTHFRDS no comentário, mas o DECLARE e o SQL usam CARDDEMO.AUTHFRDS; confirmar qual é o objeto real.
- O SQLCA não aparece nos fontes: SQLSTATE normalmente é alfanumérico de 5 posições, e o MOVE para WS-SQLSTATE (PIC +9(09), numérico editado) pode produzir conteúdo inesperado na mensagem.
- Não está claro se o DB2 aceita os 3 espaços finais de AUTH-TS em TIMESTAMP_FORMAT nem como interpreta o século do ano com 2 dígitos.
- Não há SYNCPOINT/ROLLBACK explícito: confirmar com COPAUS1C como é feito o commit e se uma falha deve desfazer outras alterações do chamador (por exemplo, no segmento IMS).
- O uso que COPAUS1C faz de WS-FRD-UPDATE-STATUS, WS-FRD-ACT-MSG e PA-FRAUD-RPT-DATE (por exemplo, se grava a data no segmento IMS) não é visível aqui.
- Para a ação 'R' (remover fraude) sem linha prévia na tabela, o programa insere uma nova linha com AUTH_FRAUD = 'R'; confirmar se esse é o comportamento de negócio desejado.

### CORPT00C

Programa CICS online (transação CR00) que permite ao usuário pedir a impressão de relatórios de transações: mensal (mês corrente), anual (ano corrente) ou personalizado (intervalo de datas digitado na tela). Depois de validar a escolha, as datas e a confirmação do usuário, o programa monta um job batch (TRNRPT00, que executa a PROC TRANREPT) com as datas de início e fim e grava suas linhas JCL na fila TD extrapartição JOBS para submissão. PF3 volta ao menu (COMEN01C) e a entrada sem COMMAREA volta à tela de login (COSGN00C).

| Id | Regra | Tipo | Status |
|---|---|---|---|
| R01 | Entrada sem COMMAREA volta à tela de login | decisao | verificada |
| R02 | Primeira exibição da tela | controle_fluxo | verificada |
| R03 | Tratamento das teclas de função | decisao | verificada |
| R04 | Prioridade entre os tipos de relatório | decisao | verificada |
| R05 | Período do relatório mensal: mês corrente inteiro | calculo | verificada |
| R06 | Período do relatório anual: ano corrente inteiro | calculo | verificada |
| R07 | Relatório personalizado: campos de data obrigatórios | validacao | verificada |
| R08 | Normalização numérica dos componentes de data | formatacao | verificada |
| R09 | Relatório personalizado: faixa de mês, dia e ano | validacao | verificada |
| R10 | Relatório personalizado: validação de calendário via CSUTLDTC | validacao | verificada |
| R11 | Relatório personalizado: submissão com as datas digitadas | decisao | verificada |
| R12 | Confirmação obrigatória antes de submeter | validacao | verificada |
| R13 | Conteúdo do job de relatório submetido | outro | verificada |
| R14 | Gravação do JCL na fila JOBS | atualizacao_dados | verificada |
| R15 | Erro na gravação da fila JOBS | tratamento_erro | verificada |
| R16 | Envio da tela encerra a tarefa (GO TO) | controle_fluxo | verificada |
| R17 | Mensagem de sucesso após a submissão | formatacao | verificada |
| R18 | Retorno ao programa anterior via XCTL | controle_fluxo | verificada |
| R19 | Cabeçalho da tela com data e hora correntes | formatacao | verificada |

Perguntas para o negócio:

- Qual o comportamento completo da sub-rotina CSUTLDTC e o que significa a mensagem 2513, que o programa trata como aceitável? O fonte de CSUTLDTC não foi fornecido.
- Como a PROC TRANREPT usa PARM-START-DATE, PARM-END-DATE, DATEPARM e os símbolos TRAN-CARD-NUM e TRAN-PROC-DT (filtro inclusivo por data de processamento?). A PROC não está nos fontes.
- A fila TD JOBS está definida como extrapartição ligada ao leitor interno (internal reader) do JES? A definição da fila não foi fornecida.
- Deveria haver validação de que a data de início do relatório personalizado é menor ou igual à data de fim? O código atual não faz essa verificação.
- Qual o resultado de FUNCTION NUMVAL-C para texto não numérico neste ambiente, e é intencional que as verificações IS NOT NUMERIC fiquem praticamente inalcançáveis após a normalização?
- WS-TRANSACT-FILE ('TRANSACT'), o copybook CVTRA05Y e campos como WS-TRAN-AMT e WS-REC-COUNT são declarados mas não usados: são resíduos ou indicam funcionalidade prevista?
- O comportamento de COMEN01C e COSGN00C após o XCTL não está nos fontes fornecidos.

### COSGN00C

Programa CICS online (transação CC00) que exibe a tela de login (signon) do CardDemo. Valida que ID de usuário e senha foram informados, converte ambos para maiúsculas, lê o registro do usuário no arquivo de segurança USRSEC pelo ID e compara a senha. Se a senha confere, preenche a área de comunicação e transfere o controle (XCTL) para o menu de administrador (COADM01C), quando o tipo de usuário é 'A', ou para o menu principal (COMEN01C) nos demais casos. Em caso de erro, reexibe a tela com mensagem; PF3 encerra a sessão com mensagem de agradecimento.

| Id | Regra | Tipo | Status |
|---|---|---|---|
| R01 | Primeira entrada exibe tela de login vazia | controle_fluxo | verificada |
| R02 | ENTER aciona o processamento do login | decisao | verificada |
| R03 | PF3 encerra a sessão com mensagem de agradecimento | controle_fluxo | verificada |
| R04 | Tecla inválida gera mensagem de erro | validacao | verificada |
| R05 | ID do usuário obrigatório | validacao | verificada |
| R06 | Senha obrigatória | validacao | verificada |
| R07 | ID e senha convertidos para maiúsculas | formatacao | verificada |
| R08 | Leitura do usuário no arquivo de segurança | leitura_dados | verificada |
| R09 | Conferência da senha | validacao | verificada |
| R10 | Preenchimento da área de comunicação no login aceito | atualizacao_dados | verificada |
| R11 | Direcionamento por tipo de usuário | decisao | verificada |
| R12 | Senha incorreta | validacao | verificada |
| R13 | Usuário não encontrado | tratamento_erro | verificada |
| R14 | Falha genérica na verificação do usuário | tratamento_erro | verificada |
| R15 | Retorno pseudoconversacional para a transação CC00 | controle_fluxo | verificada |
| R16 | Cabeçalho da tela com data, hora e identificação | formatacao | verificada |

Perguntas para o negócio:

- O comportamento de COADM01C e COMEN01C, que recebem a área de comunicação após o login, não está nesta requisição.
- Não se sabe se as senhas no arquivo USRSEC estão gravadas em maiúsculas; se não estiverem, nenhum login com letras minúsculas na senha gravada é possível (R09).
- Os valores de tipo de usuário efetivamente gravados em USRSEC (além de 'A' e 'U') não são conhecidos; valores inesperados levam ao menu comum (R11).
- As senhas são armazenadas e comparadas em texto claro (8 posições); a requisição não mostra se existe outra camada de proteção ou criptografia no arquivo.
- O conteúdo da área de comunicação devolvida ao CICS nas reentradas (campos não movidos nesta execução) depende dos valores iniciais da working storage, não definidos explicitamente no fonte.

### COTRN00C

Programa CICS online (transação CT00) que lista as transações do arquivo TRANSACT em páginas de 10 linhas na tela COTRN0A, em ordem de chave TRAN-ID. Permite filtrar o ponto de partida por um Tran ID numérico, avançar (PF8) e voltar (PF7) páginas, voltar ao menu (PF3) e selecionar uma transação com 'S' para transferir o controle ao programa de detalhe COTRN01C. Funciona em modo pseudoconversacional, guardando o estado da paginação (primeira e última chave da página, número da página e indicador de próxima página) na COMMAREA.

| Id | Regra | Tipo | Status |
|---|---|---|---|
| R01 | Sem COMMAREA, volta para a tela de login | decisao | verificada |
| R02 | Primeira entrada no programa lista a partir do início | controle_fluxo | verificada |
| R03 | Despacho pela tecla pressionada | decisao | verificada |
| R04 | Tecla inválida | tratamento_erro | verificada |
| R05 | Captura da linha selecionada (primeira marcada vence) | decisao | verificada |
| R06 | Seleção 'S' abre o detalhe da transação | decisao | verificada |
| R07 | Código de seleção diferente de 'S' | validacao | verificada |
| R08 | Filtro de Tran ID inicial | validacao | verificada |
| R09 | ENTER reinicia a paginação na página 1 | controle_fluxo | verificada |
| R10 | PF7: página anterior ou aviso de topo | decisao | verificada |
| R11 | PF8: próxima página ou aviso de fim | decisao | verificada |
| R12 | Leitura de uma página para frente e cálculo do número da página | leitura_dados | verificada |
| R13 | Leitura de uma página para trás e ajuste do número da página | leitura_dados | verificada |
| R14 | Montagem de uma linha da lista (valor, data e descrição) | formatacao | verificada |
| R15 | Limpeza das linhas antes de preencher a página | formatacao | verificada |
| R16 | Retorno a outro programa (menu ou login) | controle_fluxo | verificada |
| R17 | Cabeçalho da tela com data e hora correntes e modo de envio | formatacao | verificada |
| R18 | Tratamento do posicionamento (STARTBR) no arquivo | tratamento_erro | verificada |
| R19 | Tratamento da leitura para frente (READNEXT) | tratamento_erro | verificada |
| R20 | Tratamento da leitura para trás (READPREV) | tratamento_erro | verificada |
| R21 | Retorno pseudoconversacional com estado da paginação | controle_fluxo | verificada |

Perguntas para o negócio:

- O comportamento dos programas COTRN01C (detalhe da transação), COMEN01C (menu) e COSGN00C (sign-on) não está neste fonte; o uso de CDEMO-CT00-TRN-SELECTED por COTRN01C precisa ser confirmado no fonte dele.
- A definição BMS do campo TRNIDINI (JUSTIFY, preenchimento) não foi fornecida: um Tran ID digitado com menos de 16 dígitos e completado com espaços falharia no teste IS NUMERIC; confirmar como o mapa entrega o campo.
- Após STARTBR com NOTFND o programa executa ENDBR sem RESP; confirmar se, no ambiente CICS em uso, isso gera condição de erro (INVREQ) e encerramento anormal da transação.
- No caminho de filtro não numérico, TRAN-ID não recebe valor antes do STARTBR e o browse não é encerrado com ENDBR; confirmar o efeito esperado e se deve ser reproduzido na migração.
- Quando a COMMAREA vem de outro programa (ex.: menu) com tamanho menor que CARDDEMO-COMMAREA completa, o bloco CDEMO-CT00-INFO fica preenchido com espaços; confirmar o tamanho da COMMAREA enviada pelos chamadores.
- Na primeira entrada, o descarte do primeiro READNEXT depende da tecla (EIBAID) usada no programa anterior; se não for ENTER, PF7 ou PF3, o primeiro registro do arquivo seria pulado. Confirmar a tecla com que os chamadores transferem para este programa.
- O formato de TRAN-ORIG-TS no arquivo TRANSACT (AAAA-MM-DD HH:MM:SS.ffffff) é presumido pelo layout WS-TIMESTAMP; confirmar com os dados reais.

### COTRN01C

Programa CICS online (transação CT01) que exibe, somente para consulta, os dados de uma transação de cartão gravada no arquivo TRANSACT. O usuário informa (ou recebe pré-selecionado na COMMAREA, vindo da lista de transações) o identificador da transação; o programa valida que ele não está vazio, lê o registro pela chave TRAN-ID e mostra na tela COTRN1A o cartão, tipo, categoria, origem, valor formatado, descrição, datas e dados do estabelecimento. As teclas PF3, PF4 e PF5 voltam ao programa anterior (ou ao menu), limpam a tela ou vão para a lista de transações (COTRN00C).

| Id | Regra | Tipo | Status |
|---|---|---|---|
| R01 | Sem COMMAREA, volta para a tela de login | controle_fluxo | verificada |
| R02 | Primeira entrada: marca reentrada e consulta transação pré-selecionada | decisao | verificada |
| R03 | ENTER consulta a transação informada | decisao | verificada |
| R04 | PF3 volta ao programa de origem ou ao menu | controle_fluxo | verificada |
| R05 | PF4 limpa a tela | decisao | verificada |
| R06 | PF5 vai para a lista de transações | controle_fluxo | verificada |
| R07 | Tecla inválida gera mensagem de erro | tratamento_erro | verificada |
| R08 | ID da transação é obrigatório | validacao | verificada |
| R09 | Leitura da transação pela chave TRAN-ID | leitura_dados | verificada |
| R10 | Transação não encontrada | tratamento_erro | verificada |
| R11 | Erro inesperado na leitura do arquivo | tratamento_erro | verificada |
| R12 | Exibição dos dados da transação encontrada | formatacao | verificada |
| R13 | Formatação do valor da transação com sinal e truncamento à esquerda | calculo | verificada |
| R14 | Truncamento de campos texto e datas na tela | formatacao | verificada |
| R15 | Transferência de controle para outro programa | controle_fluxo | verificada |
| R16 | Cabeçalho com data e hora correntes | formatacao | verificada |
| R17 | Retorno pseudo-conversacional para a transação CT01 | controle_fluxo | verificada |

Perguntas para o negócio:

- O formato real de TRAN-ORIG-TS e TRAN-PROC-TS no arquivo não aparece no fonte; confirmar se as 10 primeiras posições exibidas correspondem à data (ex.: AAAA-MM-DD).
- A leitura do TRANSACT usa UPDATE sem regravação; confirmar se é intencional ou se a versão Java deve fazer apenas leitura sem reserva do registro.
- O preenchimento de CDEMO-CT01-TRN-SELECTED e de CDEMO-FROM-PROGRAM depende de programas chamadores (ex.: COTRN00C) que não estão neste fonte.
- A definição física da tela (mapset BMS COTRN01: atributos, posições, campos protegidos) não foi fornecida; só a área simbólica COTRN01.CPY.
- Os copybooks padrão DFHAID e DFHBMSCA não foram fornecidos; assume-se o significado padrão do CICS para DFHENTER, DFHPF3, DFHPF4 e DFHPF5.
- WS-TRAN-DATE é declarado com valor '00/00/00' mas não é usado no procedimento; confirmar se é resíduo sem efeito.
- Falhas do RECEIVE MAP (WS-RESP-CD) não são verificadas; definir o comportamento esperado na versão migrada.

### COTRN02C

Programa CICS online (transação CT02) que inclui uma nova transação de cartão no arquivo TRANSACT a partir da tela COTRN2A. Identifica o cartão pela conta (via índice alternativo CXACAIX) ou pelo número do cartão (via CCXREF), valida todos os campos digitados (obrigatoriedade, formato numérico, formato do valor e das datas, validade das datas via CSUTLDTC) e exige confirmação 'Y' antes de gravar. O novo identificador da transação é o maior TRAN-ID existente no arquivo mais 1. Também permite limpar a tela (PF4), copiar os dados da última transação do arquivo (PF5) e voltar ao programa anterior (PF3).

| Id | Regra | Tipo | Status |
|---|---|---|---|
| R01 | Sem COMMAREA, volta para a tela de login | controle_fluxo | verificada |
| R02 | Primeira entrada: tela limpa e pré-preenchimento pela transação selecionada | decisao | verificada |
| R03 | Tratamento das teclas de função | controle_fluxo | verificada |
| R04 | PF3: destino do retorno | decisao | verificada |
| R05 | Retorno ao programa anterior via XCTL | controle_fluxo | verificada |
| R06 | Identificação do cartão pela conta (prioritária) | validacao | verificada |
| R07 | Identificação da conta pelo número do cartão | validacao | verificada |
| R08 | Conta ou cartão obrigatório | validacao | verificada |
| R09 | Erros na leitura da referência cruzada | tratamento_erro | verificada |
| R10 | Limpeza dos campos de dados quando já há erro | decisao | verificada |
| R11 | Campos de dados obrigatórios | validacao | verificada |
| R12 | Tipo e categoria numéricos | validacao | verificada |
| R13 | Formato do valor: sinal, 8 inteiros, ponto, 2 decimais | validacao | verificada |
| R14 | Formato das datas YYYY-MM-DD | validacao | verificada |
| R15 | Normalização do valor digitado | calculo | verificada |
| R16 | Validade de calendário das datas via CSUTLDTC | validacao | verificada |
| R17 | ID do estabelecimento numérico | validacao | verificada |
| R18 | Confirmação obrigatória para incluir | decisao | verificada |
| R19 | Geração do novo identificador da transação | calculo | verificada |
| R20 | Montagem do registro da nova transação | atualizacao_dados | verificada |
| R21 | Valor gravado na transação | calculo | verificada |
| R22 | Gravação da transação e resultado | atualizacao_dados | verificada |
| R23 | Erros na navegação do arquivo de transações | tratamento_erro | verificada |
| R24 | PF5: copiar dados da última transação do arquivo | decisao | verificada |
| R25 | PF4: limpar a tela | controle_fluxo | verificada |
| R26 | Cabeçalho da tela com data e hora correntes | formatacao | verificada |
| R27 | Cada envio de tela encerra a tarefa (pseudoconversacional) | controle_fluxo | verificada |

Perguntas para o negócio:

- Qual o significado da mensagem '2513' devolvida por CSUTLDTC, que faz uma data com severidade diferente de '0000' ser aceita? O fonte de CSUTLDTC não foi fornecido.
- A definição BMS do mapa COTRN02 (justificação e preenchimento dos campos de entrada) não foi fornecida: os testes IS NUMERIC sobre ACTIDINI (11), CARDNINI (16), MIDI (9), TTYPCDI (2) e TCATCDI (4) exigem todas as posições com dígitos? Uma conta digitada com menos de 11 dígitos seria rejeitada?
- CDEMO-CT02-TRN-SELECTED (transação selecionada vinda da COMMAREA) é movido para o campo de número do cartão. É intencional (o chamador envia um número de cartão) ou é um defeito?
- A geração do TRAN-ID (último ID + 1) não tem bloqueio entre leitura e gravação, e o arquivo TRANSACT também é gravado por outros programas, inclusive batch. Como deve ser garantida a unicidade na versão Java?
- O programa não lê nem atualiza o arquivo de contas (ACCTDAT) nem valida limite ou situação da conta. A atualização de saldo e a validação de crédito são feitas por outro processo (ex.: lançamento batch)?
- As datas TRAN-ORIG-TS e TRAN-PROC-TS (26 posições, nome sugere timestamp) são gravadas apenas com 'YYYY-MM-DD' seguido de espaços. Os programas que leem TRANSACT esperam esse formato?
- Com o arquivo TRANSACT vazio, o STARTBR com HIGH-VALUES retorna NOTFND (rejeitando a inclusão) ou NORMAL seguido de ENDFILE no READPREV? O comportamento depende do CICS e não pode ser confirmado pelo fonte.

### COTRTLIC

Programa CICS online (transação CTLI) que lista os tipos de transação da tabela Db2 CARDDEMO.TRANSACTION_TYPE em páginas de 7 linhas, com filtros opcionais por código (2 dígitos) e por parte da descrição. Em cada linha o usuário pode marcar D para excluir ou U para alterar a descrição; a operação é confirmada em dois passos (Enter mostra a linha destacada, F10 grava). PF7/PF8 paginam com cursores Db2 para trás e para frente, PF2 transfere para o programa de inclusão COTRTUPC e PF3 volta ao menu de administração (COADM01C) ou ao chamador.

| Id | Regra | Tipo | Status |
|---|---|---|---|
| R01 | Inicialização na primeira execução | decisao | verificada |
| R02 | Recomeço ao chegar do menu ou ao voltar da inclusão | decisao | verificada |
| R03 | Mapeamento e validação das teclas de função | validacao | verificada |
| R04 | PF3: sair para o menu de administração ou para o chamador | controle_fluxo | verificada |
| R05 | PF2: transferir para a inclusão de tipo de transação | controle_fluxo | verificada |
| R06 | F10 com critérios alterados vale como Enter | validacao | verificada |
| R07 | Verificação de conectividade com o Db2 | tratamento_erro | verificada |
| R08 | Recepção da tela e normalização da descrição das linhas | leitura_dados | verificada |
| R09 | Validação do filtro por código do tipo | validacao | verificada |
| R10 | Filtro por descrição como busca de trecho (LIKE) | validacao | verificada |
| R11 | Mudança de filtro reinicia a paginação e descarta seleções | decisao | verificada |
| R12 | Filtros sem nenhum registro correspondente | validacao | verificada |
| R13 | Contagem das ações marcadas nas linhas | calculo | verificada |
| R14 | Códigos de ação válidos e uma única ação por vez | validacao | verificada |
| R15 | Detecção de alteração na descrição a atualizar | validacao | verificada |
| R16 | Descrição obrigatória e só com letras, números e espaços | validacao | verificada |
| R17 | Erro de entrada: reapresentar a tela para correção | decisao | verificada |
| R18 | Leitura de uma página para frente | leitura_dados | verificada |
| R19 | Detecção de próxima página e mensagens de fim de lista | decisao | verificada |
| R20 | PF8: página seguinte | controle_fluxo | verificada |
| R21 | PF7: página anterior | controle_fluxo | verificada |
| R22 | Leitura de uma página para trás | leitura_dados | verificada |
| R23 | Confirmação em dois passos para excluir ou alterar | decisao | verificada |
| R24 | Exclusão do tipo de transação confirmada com F10 | atualizacao_dados | verificada |
| R25 | Alteração da descrição confirmada com F10 | atualizacao_dados | verificada |
| R26 | Formatação das mensagens de erro Db2 | tratamento_erro | verificada |
| R27 | Cabeçalho da tela: data, hora e página | formatacao | verificada |
| R28 | Centralização da mensagem informativa | calculo | verificada |
| R29 | Proteção e destaque das linhas na tela | formatacao | verificada |
| R30 | Retorno pseudo-conversacional | controle_fluxo | verificada |
| C01 | Ordem das validações da entrada e precedência da mensagem de erro (complemento) | validacao | verificada |
| C02 | Filtros bloqueados enquanto houver ação marcada nas linhas (complemento) | decisao | verificada |
| C03 | Destaque do filtro inválido e posição do cursor (complemento) | formatacao | verificada |

Perguntas para o negócio:

- O mapa BMS COTRTLI (definição de atributos) não está disponível: não se sabe se o campo de código da linha (TRTTYP) é protegido. Exclusão e alteração usam o código recebido da tela (WS-ROW-TR-CODE-IN), não o guardado na commarea; se o campo for editável, o usuário poderia excluir/alterar outro código.
- 1210-EDIT-ARRAY é executado antes de 1220/1230, que atualizam os indicadores de filtro alterado; como WS-MISC-STORAGE é inicializado no início de cada tarefa, o teste de filtro alterado em 1210 parece nunca ser verdadeiro. Confirmar se a intenção era descartar as seleções quando o filtro muda.
- O programa força o tipo de usuário administrador na primeira entrada e muda para usuário comum ao ir para COTRTUPC; não há verificação de autorização neste fonte. Confirmar onde o controle de acesso é feito.
- Não se sabe se a tabela CARDDEMO.TRANSACTION_TYPE é referenciada por chaves estrangeiras (o SQLCODE -532 indica que sim); as tabelas filhas não aparecem nesta requisição.
- O comportamento de FUNCTION TRIM sobre WS-INFO-MSG vazio (espaços) no cálculo de centralização depende do compilador (comprimento resultante 0 ou 1); a referência WS-INFO-MSG(1:WS-STRING-LEN) é executada mesmo sem mensagem.
- A estrutura WS-TYPE-CD-DELETE-FILTER (lista de códigos entre aspas para exclusão múltipla) é declarada mas não é usada no código visível.
- A comparação LIKE do filtro de descrição depende do collation/maiúsculas do Db2, não definido aqui.

### COTRTUPC

Programa CICS online (transação CTTU) de manutenção da tabela DB2 CARDDEMO.TRANSACTION_TYPE. O usuário informa um código de tipo de transação de 2 dígitos; o programa busca o registro e permite alterar a descrição (PF5 para confirmar), excluir o registro (PF4 e confirmação com PF4) ou, se o código não existir, incluí-lo (PF5). O fluxo é pseudo-conversacional, com o estado da manutenção guardado na COMMAREA, validações de entrada, mensagens por estado e confirmação (SYNCPOINT) após cada gravação bem-sucedida.

| Id | Regra | Tipo | Status |
|---|---|---|---|
| R01 | Reinicialização do contexto na primeira entrada | controle_fluxo | verificada |
| R02 | Equivalência das teclas PF13-PF24 com PF1-PF12 | controle_fluxo | verificada |
| R03 | Teclas permitidas conforme o estado da manutenção | validacao | verificada |
| R04 | Retorno ao início do fluxo após conclusão, falha ou cancelamento | controle_fluxo | verificada |
| R05 | Saída com PF3 para o chamador ou menu administrativo | controle_fluxo | verificada |
| R06 | Tela inicial pede o código do tipo | controle_fluxo | verificada |
| R07 | Captura do código e da descrição informados na tela | leitura_dados | verificada |
| R08 | Validação do código do tipo de transação | validacao | verificada |
| R09 | Normalização do código para dois dígitos com zeros à esquerda | calculo | verificada |
| R10 | Decisão sobre a chave de busca | decisao | verificada |
| R11 | Busca do tipo de transação na tabela | leitura_dados | verificada |
| R12 | Detecção de alteração em relação aos dados lidos | decisao | verificada |
| R13 | Validação da descrição do tipo | validacao | verificada |
| R14 | Liberação para confirmação da gravação | decisao | verificada |
| R15 | PF4 com detalhes exibidos pede confirmação de exclusão | decisao | verificada |
| R16 | Exclusão do tipo de transação após confirmação | atualizacao_dados | verificada |
| R17 | Oferta de inclusão quando o código não existe | decisao | verificada |
| R18 | Gravação confirmada: UPDATE da descrição com inclusão se não existir | atualizacao_dados | verificada |
| R19 | Inclusão de novo tipo de transação | atualizacao_dados | verificada |
| R20 | Comprimento da descrição gravada é sempre 50 | calculo | verificada |
| R21 | Estado final após a tentativa de gravação | tratamento_erro | verificada |
| R22 | Cancelamento com PF12 | decisao | verificada |
| R23 | Após alteração concluída, limpa dados de conta quando não há origem | decisao | verificada |
| R24 | Estado inesperado encerra a transação com abend | tratamento_erro | verificada |
| R25 | Mensagem informativa conforme o estado | formatacao | verificada |
| R26 | Centralização da mensagem informativa | calculo | verificada |
| R27 | Campos editáveis, cursor e destaque de erros por estado | formatacao | verificada |
| R28 | Data e hora no cabeçalho da tela | formatacao | verificada |
| R29 | Retorno pseudo-conversacional com estado na COMMAREA | controle_fluxo | verificada |
| C01 | Valores exibidos na tela conforme o estado da manutenção (complemento) | formatacao | verificada |

Perguntas para o negócio:

- As falhas de UPDATE/INSERT terminam no estado 'alteração concluída' por causa da sobrescrita de WS-RETURN-MSG pelo STRING: é o comportamento esperado ou um defeito a corrigir na migração?
- Não há controle de concorrência (DATA-WAS-CHANGED-BEFORE-UPDATE nunca é ativado): a versão Java deve manter a gravação sem verificar alteração por outro usuário?
- Quais tabelas filhas provocam o SQLCODE -532 na exclusão? O copybook DCLTRCAT (TRANSACTION_TYPE_CATEGORY) é incluído mas não é usado no fonte; a integridade referencial não está visível aqui.
- Após a exclusão com -532 o estado fica '8' (início de exclusão), que não tem tratamento explícito em 2000-DECIDE-ACTION; é preciso confirmar em teste se a interação seguinte leva ao abend 'UNEXPECTED DATA SCENARIO'.
- A descrição gravada sempre com 50 posições (espaços à direita) deve ser mantida, considerando que outros programas batch e online também gravam CARDDEMO.TRANSACTION_TYPE?
- A análise estática não aponta chamadores (called_by vazio), mas o código trata entrada a partir de COADM01C e COTRTLIC; a navegação real depende de definições CICS não fornecidas.
- O comportamento dos atributos DFHBMPRF/DFHBMFSE (retorno do código protegido na RECEIVE MAP) depende do mapa BMS e das constantes DFHBMSCA, que não estão no fonte fornecido.

### COUSR00C

Programa CICS online (transação CU00) que lista os usuários do arquivo de segurança USRSEC, 10 por página, com paginação para frente (PF8) e para trás (PF7) e filtro opcional de ID de usuário inicial. O operador pode marcar uma linha com 'U' ou 'D' para transferir o controle, com o usuário escolhido na commarea, aos programas COUSR02C ou COUSR03C. PF3 volta ao programa COADM01C e a ausência de commarea leva à tela de sign-on (COSGN00C).

| Id | Regra | Tipo | Status |
|---|---|---|---|
| R01 | Sem commarea, volta ao sign-on | decisao | verificada |
| R02 | Primeira entrada carrega a primeira página | controle_fluxo | verificada |
| R03 | Tratamento das teclas na reentrada | decisao | verificada |
| R04 | Identificação da linha selecionada | validacao | verificada |
| R05 | Ação conforme o código de seleção (U ou D) | decisao | verificada |
| R06 | ENTER define o ID inicial e reinicia a paginação | decisao | verificada |
| R07 | PF7: página anterior ou aviso de topo | decisao | verificada |
| R08 | PF8: próxima página ou aviso de fim | decisao | verificada |
| R09 | Carga de página para frente | leitura_dados | verificada |
| R10 | Número da página e indicador de próxima página (para frente) | calculo | verificada |
| R11 | Carga de página para trás | leitura_dados | verificada |
| R12 | Número da página na volta | calculo | verificada |
| R13 | Preenchimento de uma linha e guarda do primeiro e último ID | formatacao | verificada |
| R14 | Limpeza das linhas da lista | formatacao | verificada |
| R15 | Chave inicial não encontrada no STARTBR | tratamento_erro | verificada |
| R16 | Fim de arquivo na leitura sequencial | tratamento_erro | verificada |
| R17 | Erro inesperado de acesso ao USRSEC | tratamento_erro | verificada |
| R18 | Retorno ao programa anterior | controle_fluxo | verificada |
| R19 | Cabeçalho com data e hora correntes | formatacao | verificada |
| R20 | Envio da tela com ou sem apagar | formatacao | verificada |
| R21 | Retorno pseudo-conversacional | controle_fluxo | verificada |
| R22 | Filtro de ID limpo após listar | formatacao | verificada |

Perguntas para o negócio:

- A opção GTEQ do STARTBR está comentada (linha 592). O posicionamento do browse quando o ID digitado no filtro não existe (ou é parcial) e o descarte do registro-âncora no PF7/PF8 dependem do padrão do CICS para STARTBR, que não está no fonte. Confirmar se o comportamento esperado é 'maior ou igual'.
- Depois de um STARTBR com NOTFND, o programa continua e executa ENDBR (sem RESP) sem browse ativo. Confirmar se isso gera condição (ex.: INVREQ) e abend em produção.
- O RECEIVE do mapa grava RESP/RESP2, mas o código não os verifica (ex.: MAPFAIL quando nada é digitado). Confirmar o comportamento esperado.
- CDEMO-CU00-INFO é declarado logo após COPY COCOM01Y e passa a fazer parte de CARDDEMO-COMMAREA. Se o programa chamador (ex.: COADM01C) enviar uma commarea mais curta, o estado de paginação vem com valores iniciais da WORKING-STORAGE. Confirmar o tamanho da commarea usado pelos chamadores.
- O significado funcional das opções 'U' e 'D' e o tratamento de CDEMO-CU00-USR-SELECTED dependem de COUSR02C e COUSR03C, que não foram fornecidos.
- Os valores possíveis de SEC-USR-TYPE exibidos na coluna de tipo não são definidos neste programa (os níveis 88 'A'/'U' existem só para CDEMO-USER-TYPE na commarea).
- WS-USER-DATA, WS-REC-COUNT e WS-PAGE-NUM são declarados mas não usados na PROCEDURE DIVISION; confirmar se podem ser descartados na migração.
- Os atributos do mapa BMS COUSR00 (campos protegidos, FSET) não foram fornecidos; eles definem quais campos das linhas voltam no RECEIVE quando as linhas não são limpas.

### COUSR01C

Programa CICS online (transação CU01) que cadastra um novo usuário, regular ou administrador, no arquivo de segurança USRSEC. Exibe a tela COUSR1A, exige que nome, sobrenome, ID do usuário, senha e tipo de usuário estejam preenchidos e grava o registro com o ID do usuário como chave. Informa sucesso, ID duplicado ou erro genérico na própria tela; PF3 devolve o controle ao programa COADM01C e PF4 limpa a tela.

| Id | Regra | Tipo | Status |
|---|---|---|---|
| R01 | Sem commarea, volta para o programa COSGN00C | decisao | verificada |
| R02 | Primeira entrada exibe a tela vazia | controle_fluxo | verificada |
| R03 | ENTER processa o cadastro | decisao | verificada |
| R04 | PF3 volta para COADM01C | decisao | verificada |
| R05 | PF4 limpa a tela | decisao | verificada |
| R06 | Tecla inválida | tratamento_erro | verificada |
| R07 | Campos obrigatórios, validados em ordem fixa | validacao | verificada |
| R08 | Montagem do registro de usuário | atualizacao_dados | verificada |
| R09 | Inclusão do usuário no arquivo USRSEC | atualizacao_dados | verificada |
| R10 | Inclusão bem-sucedida | decisao | verificada |
| R11 | ID de usuário já existente | tratamento_erro | verificada |
| R12 | Erro genérico na gravação | tratamento_erro | verificada |
| R13 | Transferência para o programa anterior | controle_fluxo | verificada |
| R14 | Retorno pseudoconversacional com a transação CU01 | controle_fluxo | verificada |
| R15 | Cabeçalho da tela com data e hora | formatacao | verificada |

Perguntas para o negócio:

- Quais valores de tipo de usuário (SEC-USR-TYPE) são aceitos pelos programas que leem o USRSEC? Este programa grava qualquer caractere não branco.
- Qual é a cor padrão da mensagem de erro (ERRMSGC) definida no mapa BMS COUSR1A? Só o sucesso define explicitamente DFHGREEN; o fonte do mapa não está disponível.
- O controle de acesso (só administradores podem cadastrar usuários) é garantido pelo programa chamador COADM01C? Este programa não verifica CDEMO-USER-TYPE.
- Qual é a definição do arquivo USRSEC no CICS (chave, tamanho do registro de 80 bytes) e quais outros programas o gravam, dado que a análise estática aponta escrita compartilhada?
- O conteúdo de SEC-USR-FILLER gravado no registro (não inicializado pelo programa) tem uso em algum outro programa?

### COUSR02C

Programa CICS online (transação CU02) que atualiza um usuário do arquivo de segurança USRSEC. O operador informa o ID do usuário (ou ele chega pré-selecionado na COMMAREA), o programa lê o registro e mostra nome, sobrenome, senha e tipo; ao pressionar PF5 (ou PF3, que também sai da tela) os campos obrigatórios são validados e, se algum valor mudou, o registro é regravado (REWRITE). PF4 limpa a tela, PF12 volta ao menu administrativo (COADM01C) e a ausência de COMMAREA desvia para a tela de login (COSGN00C).

| Id | Regra | Tipo | Status |
|---|---|---|---|
| R01 | Sem COMMAREA, desvia para a tela de login | controle_fluxo | verificada |
| R02 | Primeira entrada: marca reentrada e carrega usuário pré-selecionado | decisao | verificada |
| R03 | ENTER consulta o usuário informado | decisao | verificada |
| R04 | PF3 grava as alterações e volta ao programa de origem | controle_fluxo | verificada |
| R05 | PF4 limpa a tela | controle_fluxo | verificada |
| R06 | PF5 grava as alterações e permanece na tela | controle_fluxo | verificada |
| R07 | PF12 volta ao menu administrativo sem gravar | controle_fluxo | verificada |
| R08 | Tecla inválida gera mensagem de erro | tratamento_erro | verificada |
| R09 | Consulta exige ID do usuário preenchido | validacao | verificada |
| R10 | Usuário encontrado tem seus dados exibidos, inclusive a senha | leitura_dados | verificada |
| R11 | Leitura do usuário com bloqueio e tratamento da resposta | leitura_dados | verificada |
| R12 | Atualização exige todos os campos preenchidos, na ordem | validacao | verificada |
| R13 | Somente campos alterados são aplicados e marcam modificação | decisao | verificada |
| R14 | Grava só se houve alteração; senão pede modificação | decisao | verificada |
| R15 | Regravação do usuário e tratamento da resposta | atualizacao_dados | verificada |
| R16 | Saída para outro programa com COMMAREA atualizada | controle_fluxo | verificada |
| R17 | Pseudo-conversação: retorna à própria transação | controle_fluxo | verificada |
| R18 | Cabeçalho da tela com data MM/DD/AA e hora HH:MM:SS | formatacao | verificada |

Perguntas para o negócio:

- O programa não verifica se o operador é administrador (CDEMO-USER-TYPE / CDEMO-USRTYP-ADMIN) antes de permitir a alteração; o controle de acesso depende de programas ou configurações não fornecidos (por exemplo, COADM01C ou segurança CICS).
- Que programa preenche CDEMO-CU02-USR-SELECTED e CDEMO-FROM-PROGRAM antes de chamar este? O chamador não aparece nos fatos (called_by vazio).
- O atributo do campo de senha no mapa COUSR2A (exibição oculta ou não) depende do fonte BMS, que não foi fornecido.
- Quais valores de tipo de usuário são válidos no arquivo USRSEC? O programa aceita qualquer caractere não branco; outros programas que gravam USRSEC podem impor regras diferentes.
- Comportamento exato do REWRITE quando a leitura anterior na mesma tarefa falhou (sem READ UPDATE ativo): a resposta do CICS (por exemplo INVREQ) cairia em 'Unable to Update User...', mas isso não é confirmado pelo fonte.

### COUSR03C

Programa CICS online (transação CU03) que exclui um usuário do arquivo de segurança USRSEC. O operador informa (ou recebe já preenchido pelo programa chamador) o ID do usuário; com ENTER o programa lê o registro e mostra nome, sobrenome e tipo, pedindo PF5 para confirmar; com PF5 o programa lê o registro com bloqueio para atualização e o exclui, informando o resultado na tela. PF3 e PF12 devolvem o controle ao programa de origem ou ao COADM01C, e PF4 limpa a tela.

| Id | Regra | Tipo | Status |
|---|---|---|---|
| R01 | Sem COMMAREA, volta para COSGN00C | decisao | verificada |
| R02 | Primeira entrada: prepara a tela e busca automaticamente o usuário pré-selecionado | decisao | verificada |
| R03 | Despacho pela tecla pressionada | controle_fluxo | verificada |
| R04 | PF3 retorna ao programa de origem ou ao COADM01C | decisao | verificada |
| R05 | Tecla inválida | tratamento_erro | verificada |
| R06 | ID do usuário obrigatório na consulta (ENTER) | validacao | verificada |
| R07 | Leitura do usuário no USRSEC com bloqueio para atualização | leitura_dados | verificada |
| R08 | Resultado da leitura do usuário | tratamento_erro | verificada |
| R09 | Exibição dos dados do usuário encontrado | formatacao | verificada |
| R10 | ID do usuário obrigatório na exclusão (PF5) | validacao | verificada |
| R11 | Exclusão do usuário no USRSEC | atualizacao_dados | verificada |
| R12 | Resultado da exclusão | tratamento_erro | verificada |
| R13 | Montagem da mensagem de exclusão concluída | formatacao | verificada |
| R14 | Transferência para outro programa (XCTL) | controle_fluxo | verificada |
| R15 | PF4 limpa a tela | controle_fluxo | verificada |
| R16 | Cabeçalho com data e hora correntes | formatacao | verificada |
| R17 | Retorno pseudoconversacional à transação CU03 | controle_fluxo | verificada |

Perguntas para o negócio:

- Os programas COADM01C e COSGN00C (destinos do XCTL) não estão na requisição; seu comportamento ao receber a COMMAREA não pode ser confirmado.
- Qual programa chama o COUSR03C e preenche CDEMO-CU03-USR-SELECTED? A análise estática não lista chamadores, e a compatibilidade do layout da extensão CDEMO-CU03-INFO depende desse chamador.
- Qual resposta o CICS devolve ao DELETE sem RIDFLD quando a leitura com UPDATE anterior falhou (por exemplo, NOTFND)? Pelo código, qualquer resposta diferente de NORMAL e NOTFND resulta em 'Unable to Update User...'; o código exato depende do CICS.
- O programa não verifica se o operador é administrador (CDEMO-USRTYP-ADMIN) nem impede a exclusão do próprio usuário logado (CDEMO-USER-ID) ou de outro administrador. Existe esse controle em outro ponto (menu, segurança da transação)?
- O USRSEC também é gravado por outros programas; a leitura com UPDATE no caminho ENTER mantém o bloqueio até o fim da tarefa. É preciso confirmar o comportamento de concorrência esperado na versão Java.
- Os copybooks padrão DFHAID e DFHBMSCA (constantes DFHENTER, DFHPF3, DFHPF4, DFHPF5, DFHPF12, DFHGREEN, DFHNEUTR) não foram fornecidos; assume-se o significado padrão do CICS.

### CSUTLDTC

Subprograma utilitário de validação de datas, chamado por COACTUPC, CORPT00C e COTRN02C. Recebe uma data de 10 posições e uma máscara de formato de 10 posições, chama a rotina CEEDAYS do Language Environment para converter a data em data Liliana e, a partir do código de retorno (feedback code), monta uma mensagem de 80 posições com severidade, número da mensagem, texto do resultado ('Date is valid' ou o tipo de erro), a data testada e a máscara usada. Devolve essa mensagem em LS-RESULT e a severidade em RETURN-CODE; a data Liliana calculada não é devolvida ao chamador.

| Id | Regra | Tipo | Status |
|---|---|---|---|
| R01 | Limpeza da mensagem de resultado a cada chamada | outro | verificada |
| R02 | Preparação da data a validar com tamanho fixo de 10 posições | formatacao | verificada |
| R03 | Preparação da máscara de formato com tamanho fixo de 10 posições | formatacao | verificada |
| R04 | Validação da data pela rotina CEEDAYS | validacao | verificada |
| R05 | Extração da severidade e do número da mensagem do CEEDAYS | formatacao | verificada |
| R06 | Data considerada válida quando o código de retorno é todo zeros | decisao | verificada |
| R07 | Classificação dos erros de data retornados pelo CEEDAYS | decisao | verificada |
| R08 | Qualquer outro código de retorno resulta em 'Date is invalid' | tratamento_erro | verificada |
| R09 | Campo da data testada sobrescrito com a estrutura de string variável | formatacao | verificada |
| R10 | Montagem e devolução da mensagem de resultado de 80 posições | formatacao | verificada |
| R11 | Severidade devolvida no RETURN-CODE | controle_fluxo | verificada |

Perguntas para o negócio:

- Quais máscaras de formato os chamadores (COACTUPC, CORPT00C, COTRN02C) enviam em LS-DATE-FORMAT? Os fontes dos chamadores não estão nesta requisição.
- Os chamadores decidem a validade pelo RETURN-CODE, pelo texto em LS-RESULT (posições 21-35) ou pelo número da mensagem? Isso define qual parte da saída precisa ser preservada exatamente na migração.
- As regras de validade (faixa de anos suportada, tratamento de espaços à direita, eras) são do CEEDAYS, que não está no fonte; é preciso definir o comportamento equivalente em Java e testá-lo contra o CEEDAYS real.
- O MOVE de WS-DATE-TO-TEST para WS-DATE (linha 122) coloca bytes binários no campo 'TstDate:' da mensagem; é comportamento intencional ou defeito a corrigir na migração? Algum chamador lê essas posições?
- Pode o CEEDAYS devolver severidade negativa ou maior que 9999? O programa copia para campo sem sinal de 4 dígitos.
- O valor de RETURN-CODE deixado por este subprograma é testado pelos chamadores ou pode ser sobrescrito por chamadas posteriores antes de ser lido?

### DBUNLDGS

Programa batch IMS (DL/I), executado pelo job UNLDGSAM, que descarrega a base hierárquica de autorizações pendentes para dois arquivos sequenciais GSAM. Ele percorre todos os segmentos raiz de sumário de autorização (PAUTSUM0) e, para cada sumário com número de conta numérico, grava o sumário no GSAM de sumários e todos os segmentos filhos de detalhe (PAUTDTL1) no GSAM de detalhes. Qualquer código de status IMS inesperado na leitura ou na gravação encerra o programa com código de retorno 16.

| Id | Regra | Tipo | Status |
|---|---|---|---|
| R01 | Varredura sequencial de todos os sumários de autorização | controle_fluxo | verificada |
| R02 | Fim da base de autorizações pelo status GB | decisao | verificada |
| R03 | Somente sumários com conta numérica são descarregados | validacao | verificada |
| R04 | Gravação do sumário no GSAM de sumários | atualizacao_dados | verificada |
| R05 | Leitura dos detalhes do sumário corrente até GE | leitura_dados | verificada |
| R06 | Gravação de cada detalhe no GSAM de detalhes | atualizacao_dados | verificada |
| R07 | Erro na leitura do sumário encerra o programa | tratamento_erro | verificada |
| R08 | Erro na leitura de detalhe encerra o programa | tratamento_erro | verificada |
| R09 | Falha na gravação do sumário no GSAM encerra o programa | tratamento_erro | verificada |
| R10 | Falha na gravação do detalhe no GSAM encerra o programa | tratamento_erro | verificada |
| R11 | Término anormal com código de retorno 16 | tratamento_erro | verificada |
| R12 | Contagem de segmentos lidos | calculo | verificada |
| R13 | Data do sistema obtida apenas para log | outro | verificada |

Perguntas para o negócio:

- O PSB (há referência comentada a 'IMSUNLOD') e os DBDs dos três PCBs não estão no material; a correspondência PAUTBPCB = base de autorizações, PASFLPCB = GSAM de sumários e PADFLPCB = GSAM de detalhes depende da ordem dos PCBs no PSB, que não foi fornecido.
- Os DDs e datasets dos dois arquivos GSAM no job UNLDGSAM não aparecem nos fatos; é preciso confirmar nomes e formato de registro esperados pelos consumidores.
- O descarte silencioso de sumários com PA-ACCT-ID não numérico (e de seus detalhes) é intencional? A migração deve reproduzir esse descarte ou registrar as rejeições?
- Os parâmetros de PRM-INFO (dias de expiração, frequência de checkpoint, debug) estão declarados, mas o ACCEPT de SYSIN está comentado; confirmar que devem ser ignorados na migração.
- Como o arquivo de detalhes não carrega a chave da conta, o programa que recarrega os GSAM depende da ordem intercalada sumário/detalhes; confirmar esse contrato com o programa de carga.
- Não há checkpoint/restart: confirmar o procedimento operacional de reexecução após abend com descarga parcial.
- Os contadores WS-NO-SUMRY-READ e WS-AUTH-SMRY-PROC-CNT não são reportados; a migração deve emitir totais de controle?

### PAUDBLOD

Programa batch IMS (job LOADPADB) que carrega o banco IMS de autorizações pendentes a partir de dois arquivos sequenciais. Primeiro lê INFILE1 e insere cada registro como segmento raiz PAUTSUM0 (resumo de autorizações pendentes por conta). Depois lê INFILE2, posiciona na raiz pela chave da conta (GU com SSA qualificado ACCNTID EQ) e insere o registro como segmento filho PAUTDTL1 (detalhe da autorização). Segmentos duplicados (status 'II') são aceitos sem erro; qualquer outra falha de inserção encerra o programa com código de retorno 16.

| Id | Regra | Tipo | Status |
|---|---|---|---|
| R01 | Ordem de carga: todas as raízes antes de todos os filhos | controle_fluxo | verificada |
| R02 | Falha na abertura dos arquivos de entrada aborta o programa | tratamento_erro | verificada |
| R03 | Leitura de INFILE1 e preparação do segmento raiz | leitura_dados | verificada |
| R04 | Inserção do segmento raiz PAUTSUM0 | atualizacao_dados | verificada |
| R05 | Resultado da inserção da raiz: duplicata tolerada, demais falhas abortam | tratamento_erro | verificada |
| R06 | Leitura de INFILE2 e validação numérica da chave da raiz | validacao | verificada |
| R07 | Posicionamento na raiz pela conta antes de inserir o filho; raiz não encontrada descarta o filho em silêncio | decisao | verificada |
| R08 | Inserção do segmento filho PAUTDTL1 sob a raiz posicionada | atualizacao_dados | verificada |
| R09 | Resultado da inserção do filho: duplicata tolerada, demais falhas abortam | tratamento_erro | verificada |
| R10 | Abend com código de retorno 16 | tratamento_erro | verificada |
| R11 | Erro ao fechar arquivos só é informado | tratamento_erro | verificada |

Perguntas para o negócio:

- O mapeamento DD-dataset (INFILE1/INFILE2 para AWS.M2.CARDDEMO.PAUTDB.ROOT.FILEO / CHILD.FILEO) não aparece no fonte; o JCL LOADPADB não foi fornecido.
- O DBD e o PSB não foram fornecidos: não é possível confirmar que ACCNTID corresponde a PA-ACCT-ID, qual é a chave de PAUTDTL1 (presumivelmente PA-AUTHORIZATION-KEY) nem se as chaves são únicas, o que determina quando o status 'II' ocorre.
- O descarte silencioso de detalhes cuja raiz não é encontrada no GU (IF aninhado em 3100-INSERT-CHILD-SEG) é intencional ou defeito? A migração deve reproduzir o comportamento real ou abortar?
- Erros de leitura que não sejam fim de arquivo não interrompem o laço; deve a versão Java reproduzir isso (com risco de laço infinito) ou abortar?
- Em caso de abend (RC 16 via GOBACK, sem checkpoint), as inserções já feitas são mantidas ou desfeitas? Depende da configuração IMS/JCL, não fornecida.
- Diversas áreas declaradas não são usadas (PRM-INFO com P-EXPIRY-DAYS e P-CHKP-FREQ, WS-EXPIRY-DAYS, contadores WS-NO-SUMRY-READ etc., WK-CHKPT-ID, WS-PGMNAME 'IMSUNLOD'); o programa não emite totais de controle. Há exigência de contagens/reconciliação na migração?
- A PROCEDURE DIVISION declara USING IO-PCB-MASK e PAUTBPCB, mas o ENTRY 'DLITCBL' recebe só PAUTBPCB; a correspondência com a ordem das PCBs no PSB precisa ser confirmada.

### PAUDBUNL

Programa batch IMS (job UNLDPADB) que descarrega a base de autorizações pendentes para dois arquivos sequenciais. Lê em sequência cada segmento raiz de resumo (PAUTSUM0) e, se o número da conta (PA-ACCT-ID) for numérico válido, grava o resumo em OUTFIL1 e cada segmento filho de detalhe (PAUTDTL1) em OUTFIL2, precedido da chave da conta. Resumos com conta não numérica são ignorados sem aviso. Qualquer status IMS inesperado ou falha na abertura dos arquivos encerra o programa com código de retorno 16.

| Id | Regra | Tipo | Status |
|---|---|---|---|
| R01 | Fluxo principal da descarga | controle_fluxo | verificada |
| R02 | Falha na abertura dos arquivos de saída encerra o programa | tratamento_erro | verificada |
| R03 | Leitura sequencial dos resumos de autorização (segmento raiz) | leitura_dados | verificada |
| R04 | Preparação do registro de resumo e da chave da conta | formatacao | verificada |
| R05 | Somente resumos com número de conta numérico são descarregados | validacao | verificada |
| R06 | Descarga de cada detalhe de autorização com a chave da conta | atualizacao_dados | verificada |
| R07 | Fim dos detalhes de um resumo | controle_fluxo | verificada |
| R08 | Fim da base de autorizações | controle_fluxo | verificada |
| R09 | Status inesperado na leitura do resumo encerra o programa | tratamento_erro | verificada |
| R10 | Status inesperado na leitura do detalhe encerra o programa | tratamento_erro | verificada |
| R11 | Encerramento anormal com código de retorno 16 | tratamento_erro | verificada |
| R12 | Erro no fechamento dos arquivos apenas é exibido | tratamento_erro | verificada |
| R13 | Contadores internos de segmentos lidos | calculo | verificada |
| R14 | Data do sistema obtida apenas para exibição | outro | verificada |

Perguntas para o negócio:

- O JCL do job UNLDPADB não foi fornecido: não está confirmado qual DD (OUTFIL1 ou OUTFIL2) corresponde a AWS.M2.CARDDEMO.PAUTDB.ROOT.FILEO e a AWS.M2.CARDDEMO.PAUTDB.CHILD.FILEO; a correspondência OUTFIL1=ROOT e OUTFIL2=CHILD é apenas inferida pelo conteúdo.
- O PSB (provavelmente IMSUNLOD, segundo WS-PGMNAME e a mensagem de erro) e o DBD da base de autorizações não foram fornecidos: ordem dos segmentos, sequência das chaves e opções de processamento do PCB não podem ser confirmadas.
- O job UNLDPADB trata o RC 16 (por exemplo, impedindo passos seguintes ou descartando os arquivos parciais)? Isso não aparece no material.
- Os contadores (WS-NO-SUMRY-READ, WS-AUTH-SMRY-PROC-CNT) somam resumos e detalhes juntos e nunca são reportados; WS-NO-DTL-READ existe mas não é usado. É intencional ou resquício de outro programa?
- A exclusão silenciosa de resumos com PA-ACCT-ID não numérico é regra de negócio desejada ou deve gerar registro de rejeição na versão Java?
- O status IMS 'FW' deveria ser aceito como sucesso, como define o nível 88 STATUS-OK, ou o encerramento atual com RC 16 é o comportamento esperado?
- Os parâmetros de PRM-INFO (dias de expiração, frequência de checkpoint) foram desativados de propósito? Não há checkpoint IMS neste programa.

## 8. Plano de migração

Ordem por dependência (CALL e EXEC CICS LINK (XCTL é navegação e não cria dependência)): cada onda só depende das anteriores. Dentro da onda, batch antes de online e menor risco antes de maior. Telas CICS migram como serviços; a interface fica fora do preço base.

### Onda 0 (39 programas)

| Programa | Papel | Nota | Faixa | Observações |
|---|---|---|---|---|
| `CBACT02C` | batch | 0 | baixo | regras verificadas |
| `CBACT03C` | batch | 0 | baixo | regras verificadas |
| `CBCUS01C` | batch | 0 | baixo | regras verificadas |
| `COBTUPDT` | batch | 6 | baixo | dado compartilhado: operação paralela; regras verificadas |
| `PAUDBLOD` | batch | 7 | baixo | regras verificadas |
| `CBEXPORT` | batch | 11 | médio | regras verificadas |
| `CBIMPORT` | batch | 11 | médio | regras verificadas |
| `CBTRN03C` | batch | 11 | médio | regras verificadas |
| `DBUNLDGS` | batch | 12 | médio | regras verificadas |
| `PAUDBUNL` | batch | 12 | médio | regras verificadas |
| `CBACT04C` | batch | 17 | médio | dado compartilhado: operação paralela; regras verificadas |
| `CBPAUP0C` | batch | 17 | médio | regras verificadas |
| `CBTRN02C` | batch | 17 | médio | dado compartilhado: operação paralela; regras verificadas |
| `CBSTM03B` | subprogram | 3 | baixo | regras verificadas |
| `CSUTLDTC` | subprogram | 5 | baixo | regras verificadas |
| `COBDATFT` | subprogram | 18 | alto | Assembler: reescrita manual |
| `MVSWAIT` | subprogram | 18 | alto | Assembler: reescrita manual |
| `COADM01C` | online | 6 | baixo | lógica em serviço; interface fora do preço base; regras verificadas |
| `COSGN00C` | online | 6 | baixo | lógica em serviço; interface fora do preço base; regras verificadas |
| `COMEN01C` | online | 8 | baixo | lógica em serviço; interface fora do preço base; regras verificadas |
| `COPAUS2C` | online | 8 | baixo | lógica em serviço; interface fora do preço base; regras verificadas |
| `COUSR01C` | online | 8 | baixo | lógica em serviço; interface fora do preço base; dado compartilhado: operação paralela; regras verificadas |
| `COTRN01C` | online | 9 | médio | lógica em serviço; interface fora do preço base; regras verificadas |
| `COUSR03C` | online | 11 | médio | lógica em serviço; interface fora do preço base; dado compartilhado: operação paralela; regras verificadas |
| `COACCT01` | online | 12 | médio | lógica em serviço; interface fora do preço base; regras verificadas |
| `COUSR02C` | online | 13 | médio | lógica em serviço; interface fora do preço base; dado compartilhado: operação paralela; regras verificadas |
| `CODATE01` | online | 14 | médio | lógica em serviço; interface fora do preço base; regras verificadas |
| `COTRN00C` | online | 14 | médio | lógica em serviço; interface fora do preço base; regras verificadas |
| `COUSR00C` | online | 14 | médio | lógica em serviço; interface fora do preço base; regras verificadas |
| `COACTVWC` | online | 17 | médio | lógica em serviço; interface fora do preço base; regras verificadas |
| `COCRDSLC` | online | 17 | médio | lógica em serviço; interface fora do preço base; regras verificadas |
| `COPAUS0C` | online | 20 | alto | lógica em serviço; interface fora do preço base; regras verificadas |
| `COBIL00C` | online | 24 | alto | lógica em serviço; interface fora do preço base; dado compartilhado: operação paralela; regras verificadas |
| `COCRDLIC` | online | 24 | alto | lógica em serviço; interface fora do preço base; regras verificadas |
| `COPAUA0C` | online | 24 | alto | lógica em serviço; interface fora do preço base; regras verificadas |
| `COCRDUPC` | online | 25 | alto | lógica em serviço; interface fora do preço base; dado compartilhado: operação paralela; regras verificadas |
| `COTRTUPC` | online | 32 | crítico | lógica em serviço; interface fora do preço base; dado compartilhado: operação paralela; regras verificadas |
| `COTRTLIC` | online | 34 | crítico | lógica em serviço; interface fora do preço base; dado compartilhado: operação paralela; regras verificadas |
| `CBTRN01C` | unknown | 4 | baixo | sem ponto de entrada: confirmar se ainda é usado; regras verificadas |

### Onda 1 (7 programas)

| Programa | Papel | Nota | Faixa | Observações |
|---|---|---|---|---|
| `COBSWAIT` | batch | 4 | baixo | chama Assembler; regras verificadas |
| `CBACT01C` | batch | 8 | baixo | chama Assembler; regras verificadas |
| `CBSTM03A` | batch | 24 | alto | regras verificadas |
| `CORPT00C` | online | 11 | médio | lógica em serviço; interface fora do preço base; regras verificadas |
| `COPAUS1C` | online | 14 | médio | lógica em serviço; interface fora do preço base; regras verificadas |
| `COTRN02C` | online | 21 | alto | lógica em serviço; interface fora do preço base; dado compartilhado: operação paralela; regras verificadas |
| `COACTUPC` | online | 36 | crítico | lógica em serviço; interface fora do preço base; dado compartilhado: operação paralela; regras verificadas |

## 9. Pendências para a Fase 2

| Item | Detalhe | Bloqueia |
|---|---|---|
| Opções de compilação | nenhuma CBL/PROCESS nos fontes; 21 programas têm aritmética decimal ou binária que depende de TRUNC/ARITH/NUMPROC. Coletar das listagens de compilação. | sim |
| Fonte ausente: COCRDSEC | programa sem fonte (1 referência(s)) | sim |
| Assembler | COBDATFT, MVSWAIT: reescrita manual, orçada à parte. | não |
| DD ausente: CBIMPORT/STEP01 CARDOUT | CBIMPORT abre CARDOUT, que o JCL não declara (app/jcl/CBIMPORT.jcl:22) | não |
| Ordem dos jobs | 9 pares de jobs usam o mesmo dado sem ordem declarada no agendador; confirmar com a operação. | não |
| Jobs fora do agendador | 29 jobs sem agendamento nos fontes: confirmar se rodam sob demanda ou se o agendador exportado está incompleto. | não |
| Perguntas ao negócio | 300 perguntas abertas nas regras extraídas. | não |
| Acesso à LPAR de teste | necessário para capturar as referências (oráculo) da Fase 2. É o item mais burocrático: começar já. | sim |
| Dados de teste | pedido formal de dados reais anonimizados; enquanto isso, casos sintéticos a partir do dicionário de dados. | não |

## Anexo: arquivos de apoio

| Arquivo | Conteúdo |
|---|---|
| `inventory.json` / `.csv` | cada arquivo do fonte: tipo, codificação, linhas, SHA-256 |
| `facts.json` | definições e referências extraídas, com arquivo e linha |
| `graph.json` / `graph.dot` | grafo de dependências (programas, jobs, transações, dados) |
| `analysis.json` | faltantes, papéis, DDs, uso de dados, agendador, ondas, ilhas |
| `risk.json` / `.csv` | fatores de risco por programa, com pontos e local no fonte |
| `datadict.json` / `.csv` | layouts com posição e tamanho; conferências com IDCAMS e DBD |
| `rules/<PROGRAMA>/` | requisição, resposta da IA, verificação e documento de cada programa |
| `report.json` | os dados deste relatório |
