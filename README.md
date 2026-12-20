# Finanças Quantitativas e suas fórmulas

> **Modelagem Matemática, Gestão de Risco e Estratégias de Mercado**  
> Material teórico, fórmulas, exercícios resolvidos e implementação prática em Python com foco em dados reais da B3 e mercados internacionais.

> Material didático estruturado em **6 módulos** e aplicação de fórmula adaptado para o contexto do mercado brasileiro via colab (https://colab.research.google.com/drive/15RMJjUdey0Nv6f-NNkI2GWiW8rkHjSzQ#scrollTo=kUHAOR6lI-73).

## Links de outros repositórios similares

| Recurso | Link |
| :--- | :--- |
| **Analista de Mercado (Indicadores)** | Aplicativo ([streamlit.app](https://github.com/anicetoestevam/ANALISTA-MERCADO)) |
| **Renda Fixa** | Renda Fixa com Python ([GitHub](https://github.com/anicetoestevam/RENDA-FIXA-COM-PYTHON)) |
| **Renda Variável** | Renda Variável com Python  ([GitHub](https://github.com/anicetoestevam/RENDA-VARIAVEL-PYTHON))|


---


## Sumário

- [Objetivos](#-objetivos)
- [Estrutura do Projeto](#-estrutura-do-projeto)
- [Conteúdo Programático](#-conteúdo-programático)
- [Pré-requisitos e Instalação](#-pré-requisitos-e-instalação)
- [Como Utilizar](#-como-utilizar)
- [Ativos Utilizados](#-ativos-utilizados)
- [Boas Práticas, Limitações e Notas](#-boas-práticas-limitações-e-notas)
- [Referências Bibliográficas](#-referências-bibliográficas)
- [Contribuições](#-contribuições)

---

## Objetivos

- Compreender os principais modelos matemáticos aplicados à precificação, otimização e gestão de risco.
- Implementar algoritmos em Python sobre séries históricas reais (B3, NYSE e criptoativos).
- Avaliar sensibilidades, dimensionamento de posição e limites de perda diária.
- Conectar a teoria estatística à construção e ao monitoramento prático de estratégias de trading.

---

## Estrutura do Projeto

```text
Documentos/
└── Modelagem_Matemática,_Gestão_de_Risco_e_Estratégias_de_Mercado.ipynb  # Implementações em Python (Colab/Jupyter)
└── fórmulas-e-exercícios.html                                      # Teoria, fórmulas (MathJax) e exercícios
├── README.md
```

---

## Conteúdo Programático

Cada módulo traz a fundamentação teórica, as fórmulas matemáticas, um cenário de aplicação prática no mercado financeiro, o código em Python com dados reais e exercícios de fixação com gabarito comentado.

| Mód. | Tema | Código no notebook |
|---|---|---|
| 01 | Modelagem de Volatilidade e GARCH(1,1) | Célula 1: Calibragem GARCH com arch (PETR4) |
| 02 | Precificação de Opções (Black-Scholes) e as Gregas | Célula 2: Precificadora de Call e cálculo das Gregas |
| 03 | Otimização de Portfólio e Decorelação (Markowitz) | Célula 3: Maximização do Índice de Sharpe com scipy |
| 04 | Critério de Kelly e Volatility Drag | Célula 4: Cálculo de alocação ótima e impacto da variância |
| 05 | Value at Risk (VaR) e Gestão de Risco | Célula 5: VaR Paramétrico e Histórico (IVVB11)) |
| 06 | Filtro de Kalman e Estratégias de Mean Reversion | Célula 6: Estimativa de preço justo e Z-Score com pykalman |
| 07 | Resumo e Fórmulas-Chave | Tabela resumo de aplicações e fórmulas principais |

---

## Pré-requisitos e Instalação

Para os exercícios, recomenda-se o uso do Python 3.8+, preferencialmente via Google Colab ou Jupyter Notebook para execução interativa. Caso precise instalar as bibliotecas, utilize o pip abaixo.


```bash
pip install yfinance pandas numpy scipy arch matplotlib pykalman
```
| Pacote | Função no Projeto |
|---|---|
| yfinance | Coleta de séries históricas de mercado (B3, índices, ETFs e cripto) |
| pandas | Manipulação de séries temporais e dataframes | 
| numpy | Álgebra linear e cálculos numéricos vetorizados | 
| scipy | Otimização (minimize) e distribuições estatísticas (norm) | 
| arch | Estimação e modelagem de arquétipos ARCH/GARCH | 
| matplotlib | Visualização de volatilidade, z-score e diagnósticos | 
| pykalman | Filtragem e suavização de séries com Filtro de Kalman | 


---

## Como Utilizar

Abra o arquivo 'formulas-e-exercicios.html' em qualquer navegador moderno. Ele contém os conceitos, fórmulas renderizadas via MathJax, exemplos numéricos passo a passo, exercícios classificados por nível (iniciante, intermediário e avançado) e gabaritos comentados.
Abra o arquivo 'Modelagem_Matemática,_Gestão_de_Risco_e_Estratégias_de_Mercado.ipynb' no Jupyter ou diretamente no Google Colab e execute as células em ordem. O notebook guiará você pelo download dos dados, calibração de parâmetros, geração de gráficos e interpretação das saídas.

---

## Ativos Utilizados

| Ativo | Ticker | Módulo / Uso Principal |
|---|---|---|
| Petrobras | PETR4.SA | GARCH(1,1), Black-Scholes e Otimização de Portfólio |
| Vale | VALE3.SA | Otimização de Portfólio |
| Itaú Unibanco | ITUB4.SA | Otimização de Portfólio |
| Ambev | ABEV3.SA | Otimização de Portfólio |
| WEG | WEGE3.SA | Filtro de Kalman (Mean Reversion) |
| iShares S&P 500 | IVVB11.SA | Value at Risk (Paramétrico e Histórico) |
| Bitcoin | BTC-USD | Critério de Kelly e Volatility Drag |


---

## Boas Práticas, Limitações e Notas

- Nota sobre Dados e Calibração: As séries são obtidas via yfinance e variam conforme a data da execução. Para estimativas estatísticas mais estáveis, prefira janelas históricas de pelo menos 2 anos.
- Ambiente Produtivo: Os scripts fornecidos têm fins estritamente didáticos. Eles não incorporam custos de transação, slippage, impostos, restrições de liquidez ou mecanismos de recalibração periódica, que são essenciais em sistemas de trading reais.
- Premissas dos Modelos:

  - Black-Scholes: Assume volatilidade constante. No mercado real, trabalha-se com superfícies de volatilidade implícita e modelos estocásticos (ex: Heston).
  - VaR Paramétrico: Assume distribuição normal dos retornos. Em ativos com caudas pesadas (fat tails), prefira comparar com o VaR Histórico ou CVaR (Expected Shortfall).
  - Critério de Kelly: O Kelly pleno maximiza o crescimento geométrico assintótico, mas às custas de drawdowns severos. Na prática, gestões profissionais utilizam Half-Kelly (f*/2) ou Quarter-Kelly (f*/4).


---
## Referências Bibliográficas

  - Black, F., Scholes, M., & Merton, R. (1973). The Pricing of Options and Corporate Liabilities.
  - Markowitz, H. (1952). Portfolio Selection.
  - Engle, R. (1982). Autoregressive Conditional Heteroscedasticity.
  - Bollerslev, T. (1986). Generalized Autoregressive Conditional Heteroskedasticity.
  - Kelly, J. (1956). A New Interpretation of Information Rate.
  - Kalman, R. (1960). A New Approach to Linear Filtering and Prediction Problems.
  - Paolucci, R. Quant Guild Library (https://github.com/romanmichaelpaolucci/Quant-Guild-Library?spm=a2ty_o01.46894297.0.0.6c13c921oMabOd)



---
## Contribuições

Este é um material de fins educacionais. Pull Requests, correções de fórmulas, sugestão de novos exercícios ou melhorias nos notebooks são muito bem-vindos! Sinta-se à vontade para abrir uma Issue ou enviar sua contribuição.
