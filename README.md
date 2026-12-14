# Análise de Leituras de Energia e Dimensionamento de Bateria — Google Colab

Este *notebook* (formato Jupyter/Colab `nbformat 4`) processa dados de leituras acumuladas de contadores energéticos (`readings.parquet`) de 11 clientes (`Casa_A` a `Casa_K`), interpola os dados para intervalos regulares de 15 minutos, compara tarifários elétricos (**Simples**, **Bi-Horária** e **Tri-Horária**), segmenta clientes com **K-Means**, simula o dimensionamento de baterias domésticas e inclui extensões de análise de sensibilidade, *benchmarking* (**DuckDB** vs. **PySpark**) e visualizações.

---

## Pré-requisitos no Google Colab

1. **Conta Google** com acesso ao **Google Colab**.
2. **Ligação à internet** ativa no *runtime* do Colab para descarregar o *dataset* (`readings.parquet.tar`) e os ficheiros de configuração externos (`tariffs.csv` e `battery_params.csv`) via GitHub Raw.
3. **Bibliotecas Python** (a maioria já vem pré-instalada no Colab, mas pode garantir a instalação caso necessário):
   * `duckdb`
   * `pyspark`
   * `numpy`
   * `pandas`
   * `matplotlib`
   * `seaborn`
   * `scikit-learn`

Se precisar de instalar ou atualizar algum pacote no Colab, execute numa célula:

```python
!pip install -q duckdb pyspark numpy pandas matplotlib seaborn scikit-learn
