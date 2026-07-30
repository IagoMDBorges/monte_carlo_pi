# Estimativa de π pelo Método de Monte Carlo

Estimativa estocástica do valor de π e verificação empírica da taxa de convergência do erro de amostragem em função do número de pontos, contrastando o resultado com a previsão teórica O(1/√N) de métodos de Monte Carlo.

## Motivação

Métodos de Monte Carlo estimam quantidades determinísticas — aqui, a área do círculo unitário — a partir de amostragem aleatória, com erro estatístico que decai como `1/√N` independentemente da dimensão do problema, ao contrário de métodos de quadratura determinística, cujo erro degrada exponencialmente com a dimensão. A estimativa de π por sorteio geométrico é o exemplo canônico dessa classe de métodos, sendo útil tanto como introdução ao formalismo quanto como verificação numérica direta da taxa de convergência teórica.

## Formulação do problema

Pontos (x, y) são sorteados uniformemente no quadrado [-1, 1] × [-1, 1], de área 4. A probabilidade de um ponto cair dentro do círculo unitário inscrito, de área π, é

```
P(dentro) = π / 4
```

Logo, para N pontos sorteados e n_in pontos dentro do círculo, o estimador de Monte Carlo para π é

```
π_simulado = 4 · n_in / N
```

Por ser uma média de variáveis de Bernoulli i.i.d., o Teorema do Limite Central garante que o erro do estimador decai como

```
|π_simulado - π| ~ 1/√N
```

previsão testada diretamente neste projeto.

## Estrutura

```
.
├── notebooks_Método_de_Monte_Carlo_para_Pi.ipynb   # Implementação do estimador e análise de convergência
└── imagens/   # gráficos gerados 
```

## Resultados

### Amostragem geométrica

Pontos sorteados no quadrado, classificados conforme caem dentro (azul) ou fora (rosa) do círculo unitário. A fração de pontos na região azul, multiplicada por 4, fornece a estimativa de π.

![Distribuição dos pontos](imagens/grafico_1.png)

### Convergência do erro

Erro médio da estimativa de π — obtido sobre 30 repetições independentes para cada valor de N, com barras de desvio padrão amostral — em função do número de pontos, em escala log-log. Um ajuste de lei de potência ao erro médio resulta em expoente α = -0.502 ± 0.008, em excelente concordância com a previsão teórica α = -0.5, confirmando a taxa de convergência O(1/√N) característica de métodos de Monte Carlo.

![Convergência do erro](imagens/grafico_2.png)

## Requisitos

- Python 3.8+
- NumPy
- Matplotlib

## Como executar

Abra o notebook com Jupyter:

```bash
jupyter notebook notebooks_Método_de_Monte_Carlo_para_Pi.ipynb
```

