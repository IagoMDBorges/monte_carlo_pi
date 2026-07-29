# Estimativa de π pelo Método de Monte Carlo

Estimativa do valor de π por simulação de Monte Carlo, com análise da taxa de convergência do erro em função do número de pontos amostrados.

## Descrição

O método consiste em sortear pontos aleatórios uniformemente distribuídos em um quadrado de lado 2 (de -1 a 1 em x e y) e verificar quantos caem dentro do círculo unitário inscrito. A razão entre pontos dentro do círculo e o total de pontos sorteados é proporcional a π/4:

```
π ≈ 4 · (pontos dentro do círculo) / (pontos totais)
```

Além da simulação em si, o projeto analisa como o erro da estimativa decai com o número de pontos `N`, ajustando uma lei de potência ao erro médio (obtido por repetições da simulação) e comparando com a previsão teórica de convergência `∝ 1/√N`, característica de métodos de Monte Carlo.

## Estrutura

```
.
├── notebooks_Método_de_Monte_Carlo_para_Pi.ipynb   # Notebook principal com implementação e análise
└── imagens/
    ├── grafico_1.png
    └── grafico_2.png
```

## Resultados

### Distribuição dos pontos sorteados

Visualização dos pontos sorteados no quadrado, coloridos conforme caem dentro (azul) ou fora (rosa) do círculo unitário. A proporção entre as duas regiões é a base da estimativa de π.

![Distribuição dos pontos](imagens/grafico_1.png)

### Convergência do erro

Erro médio da estimativa de π (sobre 30 repetições) em função do número de pontos `N`, em escala log-log. O ajuste de lei de potência resulta em um expoente próximo de -0.5, consistente com a taxa de convergência teórica `1/√N` esperada para métodos de Monte Carlo.

![Convergência do erro](imagens/grafico_2.png)

## Requisitos

- Python 3.8+
- NumPy
- Matplotlib

Instale as dependências com:

```bash
pip install numpy matplotlib
```

## Como executar

Abra o notebook com Jupyter:

```bash
jupyter notebook notebooks_Método_de_Monte_Carlo_para_Pi.ipynb
```

## Autor

Iago
