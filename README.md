# 📊 Análise de Pedidos de Delivery

Este repositório contém um projeto completo de ciência de dados focado na limpeza, tratamento e análise exploratória (EDA) de dados de pedidos de um serviço de delivery. O projeto aborda desde o diagnóstico inicial de qualidade dos dados brutos até a geração de insights estratégicos e recomendações de negócios.

---

## 📂 Estrutura do Repositório

```text
projeto-pedidos-delivery/
├── .gemini/               # Configurações e definições de agentes de IA
│   ├── agents/
│   │   ├── data_engineer.md  # Agente focado em limpeza e engenharia de dados
│   │   └── eda_analyst.md    # Agente focado em análise exploratória e visualizações
│   └── GEMINI.md
├── Dados/
│   └── pedidos_delivery.csv  # Base de dados em formato CSV (pedidos reais)
├── .gitignore             # Arquivos ignorados pelo Git
├── main.ipynb             # Notebook Jupyter principal com o código e análises
└── README.md              # Documentação do projeto
```

---

## ⚙️ Tecnologias Utilizadas

O projeto foi desenvolvido em **Python 3** utilizando as seguintes bibliotecas:

* **Manipulação e Processamento de Dados:**
  * [Pandas](https://pandas.pydata.org/)
  * [NumPy](https://numpy.org/)
* **Visualização de Dados (Estática e Interativa):**
  * [Matplotlib](https://matplotlib.org/)
  * [Seaborn](https://seaborn.pydata.org/)
  * [Plotly](https://plotly.com/python/) (para séries temporais interativas)

---

## 🔄 Fases do Projeto

O notebook [`main.ipynb`](file:///Users/thiagosantana/projeto-pedidos-delivery/main.ipynb) está dividido em duas etapas principais:

### 1. Limpeza e Tratamento de Dados (Data Wrangling)
Identificou e corrigiu **9 problemas de qualidade de dados** na base original:
* **Padronização de Datas:** Tratamento de formatos de data mistos (`YYYY-MM-DD` e `DD/MM/YYYY`) e criação de variáveis temporais (`dia_semana`, `dia_do_mes`).
* **Normalização Categórica:** Ajuste de inconsistências de *case* (maiúsculas/minúsculas) e correção de termos (ex: mapeamento da forma de pagamento, abreviações de status, e padronização de nomes de restaurantes).
* **Tratamento de Inconsistências:** Valores negativos em colunas monetárias e de tempo foram sinalizados e convertidos para `NaN` para não distorcer as análises.
* **Detecção de Outliers:** Sinalização de tempos de entrega anormalmente altos (> 120 minutos) por meio de uma flag indicativa (`is_outlier_tempo`).
* **Eliminação de Duplicatas:** Remoção de registros duplicados redundantes mantendo a integridade histórica.

### 2. Análise Exploratória de Dados (EDA)
Exploração estatística e visual dos dados limpos, englobando:
* **Distribuição de Pedidos por Dia da Semana** (destacando dias de pico).
* **Análise de Faturamento** (faturamento total por restaurante e ticket médio por categoria).
* **Logística e Tempo de Entrega** (análise por bairro de entrega e identificação de gargalos).
* **Qualidade de Serviço e Avaliações** (relação entre tempo de entrega e avaliações dos clientes).
* **Preferências de Pagamento** (proporção de uso e ticket médio por método de pagamento).
* **Análise de Cancelamentos** (fatores logísticos associados a desistências).
* **Correlação Multivariada** (heatmap de correlações entre valores, taxas, tempos e avaliações).

---

## 📈 Principais Insights Obtidos

* **🏆 Liderança de Faturamento:** A categoria de **Culinária Japonesa** lidera o faturamento do serviço, impulsionada pelo ticket médio elevado do restaurante *Sushi House*.
* **⚡ Logística vs. Satisfação:** Existe uma correlação negativa clara entre o tempo de entrega e a avaliação dos clientes. Quanto mais demorado o pedido, menor a nota dada.
* **💳 Digitalização:** O **PIX** consolidou-se como a forma de pagamento predominante na plataforma, refletindo a rapidez e digitalização dos pagamentos.
* **❌ Motivo de Cancelamentos:** Pedidos cancelados apresentaram tempos de entrega previstos significativamente maiores do que os pedidos entregues com sucesso, sugerindo falha logística antes da desistência do cliente.

---

## 🚀 Como Executar o Projeto

1. **Clone o repositório:**
   ```bash
   git clone https://github.com/thiago2608santana/projeto-pedidos-delivery.git
   cd projeto-pedidos-delivery
   ```

2. **Crie um ambiente virtual (opcional, mas recomendado):**
   ```bash
   python -m venv .venv
   source .venv/bin/activate  # No Linux/macOS
   # ou
   .venv\Scripts\activate     # No Windows
   ```

3. **Instale as dependências necessárias:**
   ```bash
   pip install pandas numpy matplotlib seaborn plotly notebook
   ```

4. **Abra o Jupyter Notebook:**
   ```bash
   jupyter notebook main.ipynb
   ```
