# Relatório de Paralelização com MPI — Similaridade de Jaccard

**Disciplina:** Programação Concorrente e Distribuída  
**Aluno(s):** Marcelo Vaz Oliveira  
**Turma:** 4° Sem. S.I.  
**Professor:** Rafael  
**Data:** 08/04/2026  

---

## 1. Descrição do Problema

O programa tem como objetivo calcular a similaridade entre perguntas utilizando o **coeficiente de Jaccard**. Para isso, é realizada uma comparação entre todos os pares possíveis de perguntas — trata-se de um problema clássico de comparação "todos contra todos", no qual cada pergunta é comparada com todas as demais.

| Aspecto | Detalhe |
|---|---|
| Objetivo | Calcular a similaridade entre pares de perguntas |
| Volume de dados | 5.000 perguntas |
| Total de comparações | 12.497.500 pares |
| Algoritmo | Força bruta (comparação exaustiva de todos os pares) |
| Complexidade | O(n²) |
| Estratégia de paralelização | MPI via `mpi4py` |

A paralelização foi realizada com MPI com o objetivo de reduzir o tempo total de execução distribuindo as comparações entre múltiplos processos. Cada processo recebe uma fatia das perguntas e realiza as comparações referentes à sua partição, com os resultados consolidados ao final pelo processo raiz.

---

## 2. Ambiente Experimental

| Item | Descrição |
|---|---|
| Processador | Intel Core i7-12700 — 12 threads |
| Número de núcleos/threads | 12 |
| Memória RAM | 16 GB |
| Sistema Operacional | Windows 11 |
| Linguagem utilizada | Python 3 |
| Biblioteca de paralelização | MPI (`mpi4py`) |
| Versão do interpretador | Python 3.x |

---

## 3. Metodologia de Testes

Os experimentos foram conduzidos executando o programa em diferentes configurações de paralelismo: 1, 2, 4, 8 e 12 processos.

O tempo de execução foi medido com `time.time()`, considerando o tempo total da execução (da leitura dos dados à consolidação dos resultados). Foi utilizada uma entrada fixa de 5.000 perguntas em todos os testes, garantindo comparabilidade entre as configurações.

Cada configuração foi executada em condições semelhantes de carga do sistema. Os tempos apresentados são representativos (ou média aproximada) das execuções realizadas. A máquina não era necessariamente dedicada, podendo haver interferência externa de processos do SO.

---

## 4. Resultados Experimentais

Tempos médios de execução obtidos para cada configuração:

| Nº Processos | Tempo de Execução (s) |
|:---:|:---:|
| 1 | 21,12 |
| 2 | 22,70 |
| 4 | 15,35 |
| 8 | 10,81 |
| 12 | 9,90 |

> Nota: o tempo com 2 processos foi **superior** ao serial, evidenciando overhead de comunicação MPI que superou o ganho de paralelismo nessa configuração.

---

## 5. Cálculo de Speedup e Eficiência

### Fórmulas utilizadas

**Speedup:**

$$Speedup(p) = \frac{T(1)}{T(p)}$$

**Eficiência:**

$$Eficiência(p) = \frac{Speedup(p)}{p}$$

Onde `T(1)` é o tempo serial, `T(p)` é o tempo com `p` processos, e `p` é o número de processos.

---

## 6. Tabela de Resultados

| Processos (p) | Tempo (s) | Speedup | Eficiência |
|:---:|:---:|:---:|:---:|
| 1 | 21,12 | 1,00 | 1,00 |
| 2 | 22,70 | 0,93 | 0,46 |
| 4 | 15,35 | 1,38 | 0,34 |
| 8 | 10,81 | 1,95 | 0,24 |
| 12 | 9,90 | 2,13 | 0,18 |

---

## 7. Gráfico de Tempo de Execução

```
Tempo (s)
  25 |
     |  ■ 22.70
  20 |■ 21.12
     |
  15 |        ■ 15.35
     |
  10 |                ■ 10.81  ■ 9.90
     |
   5 |
     +----+----+----+----+----→ Processos
         1    2    4    8   12
```

O tempo de execução reduz de forma consistente a partir de 4 processos, porém com ganhos decrescentes.

---

## 8. Gráfico de Speedup

```
Speedup
  12 |                              * (ideal)
     |                         *
   8 |                    *
     |               *
   4 |          *
     |     *
   2 |  *                              ■ 2,13
     |                          ■ 1,95
   1 |■ 1,00        ■ 1,38
     |  ■ 0,93
     +----+----+----+----+----→ Processos
         1    2    4    8   12

  ■ Speedup real     * Speedup ideal (linear)
```

O speedup real está muito aquém do ideal linear. Com 12 processos, atingiu-se apenas **2,13×** de um máximo teórico de **12×**.

---

## 9. Gráfico de Eficiência

```
Eficiência
  1,0 |■ 1,00
      |
  0,8 |
      |
  0,6 |
      |  ■ 0,46
  0,4 |
      |        ■ 0,34
  0,2 |                ■ 0,24  ■ 0,18
      |
  0,0 +----+----+----+----+----→ Processos
          1    2    4    8   12
```

A eficiência cai drasticamente já no segundo ponto de medição (2 processos) e continua declinando, atingindo apenas 18% com 12 processos.

---

## 10. Análise dos Resultados

### O speedup obtido foi próximo do ideal?

Não. O speedup máximo obtido foi de **2,13×** com 12 processos, enquanto o ideal linear seria de **12×**. Isso representa um aproveitamento de apenas 17,7% do potencial teórico de paralelismo.

### A aplicação apresentou escalabilidade?

A aplicação apresenta **escalabilidade fraca**. Embora o tempo de execução diminua com o aumento do número de processos, o ganho é sublinear e a eficiência cai continuamente. Para ser considerada escalável de forma adequada, a eficiência deveria manter-se acima de aproximadamente 70% até o número de núcleos físicos disponíveis.

### Em qual ponto a eficiência começou a cair?

A eficiência já começa a cair no primeiro ponto de paralelização: com **2 processos**, ela caiu para 46% — e o programa foi até mais lento que a execução serial (22,70s vs 21,12s). Isso indica que o overhead de comunicação MPI superou os ganhos desde o início.

### O número de threads ultrapassa o número de núcleos físicos?

O i7-12700 possui 12 threads de hardware. O teste com 12 processos MPI utiliza exatamente esse limite, sem superar a capacidade física da máquina. Portanto, não há contexto de _oversubscription_ neste experimento.

### Houve overhead de paralelização?

Sim, de forma clara. O principal indicador é o tempo com 2 processos ser maior que o serial. Os overheads identificados são:

**Desbalanceamento de carga** — o principal gargalo. A divisão de trabalho por linhas distribui partes iguais da lista de perguntas, mas o número de comparações por linha decresce à medida que o índice cresce (a linha 0 compara com 4.999 outras; a linha 4.999 compara com 0). Isso resulta em uma distribuição extremamente desigual:

| Processo | Comparações aproximadas |
|:---:|:---:|
| 0 | ~5.400.000 |
| 1 | ~3.700.000 |
| 2 | ~2.100.000 |
| 3 | ~780.000 |

O tempo total é sempre limitado pelo processo mais lento (Processo 0), que processa até **7× mais** que o Processo 3.

**Overhead de comunicação MPI** — as operações `bcast` (distribuição das 5.000 perguntas para todos os processos) e `gather` (consolidação dos resultados) possuem custo crescente com o número de processos. Com 2 processos, esse custo foi suficiente para anular completamente o ganho de paralelismo.

**Natureza serial residual** — a etapa de consolidação (`gather`) e possível pós-processamento é executada serialmente pelo processo raiz, limitando o speedup máximo atingível (Lei de Amdahl).

---

## 11. Conclusão

O experimento demonstrou que a paralelização com MPI trouxe ganhos modestos de desempenho para o problema de similaridade de Jaccard com 5.000 perguntas. O melhor resultado foi obtido com **12 processos** (9,90s), representando uma redução de ~53% no tempo em relação à execução serial (21,12s). Contudo, o speedup de **2,13×** é bastante inferior ao ideal teórico de 12×.

O programa **não escala bem** com o aumento do paralelismo. A eficiência, que é de 100% no caso serial, cai para 18% com 12 processos, indicando que a maior parte do tempo paralelo é desperdiçada em espera e comunicação.

As principais causas para o baixo desempenho são o **desbalanceamento de carga** (distribuição desigual de comparações entre processos) e o **overhead de comunicação MPI** (especialmente o `bcast` das perguntas).

### Melhorias propostas

Para versões futuras da implementação, recomenda-se:

1. **Distribuição por pares de índices triangulares** — em vez de dividir por linhas, distribuir os pares `(i, j)` garantindo que cada processo receba exatamente o mesmo número de comparações;
2. **Padrão master/worker com balanceamento dinâmico** — processos ociosos recebem novos blocos de trabalho sob demanda, eliminando o problema de desbalanceamento estático;
3. **Redução do volume de comunicação** — transmitir apenas índices em vez das strings completas, reduzindo o custo do `bcast`;
4. **Pré-processamento dos conjuntos de tokens** — calcular os sets de palavras uma única vez antes da distribuição, evitando recomputação em cada processo.

Com essas melhorias, seria razoável esperar um speedup próximo de 6–8× com 12 processos para esse volume de dados.