# 🏠 Previsão de Preços de Imóveis | Projeto Parceria EBAC × Semantix

## 📌 Problemática
Determinar o preço justo de um imóvel é um desafio que envolve diversas 
variáveis socioeconômicas e estruturais. Este projeto aplica análise de dados 
e machine learning para prever o preço de venda de residências nos EUA com 
base em características da região e do imóvel.

## 📦 Coleta de Dados
- **Fonte:** Kaggle — USA Housing Dataset
- **Arquivo:** house_price.csv
- **Registros:** 4.548 imóveis | **Variáveis:** 5 preditoras + 1 target
- **Valores nulos:** Nenhum | **Duplicatas:** Nenhuma
- **Faixa de preço:** $15.938 a $2.469.065 (média: $1.233.915)

| Variável | Descrição |
|---|---|
| Avg. Area Income | Renda média da área (USD) |
| House Age | Idade da casa (anos) |
| Number of Rooms | Número de cômodos |
| Number of Bedrooms | Número de quartos |
| Area Population | População da área |
| **Price** | 🎯 Preço de venda (USD) |

## 🔍 Análise Exploratória
- `Avg. Area Income` é a variável mais correlacionada com o preço
- `Price` possui distribuição levemente assimétrica → aplicada transformação log
- Nenhum valor nulo encontrado no dataset

![Correlação](images/correlacao_price.png)
![Renda vs Preço](images/renda_vs_preco.png)

## 🤖 Modelagem

| Técnica | Resultado |
|---|---|
| PCA | PC1+PC2 explicam ~40% da variância; 5 componentes = 100% |
| K-Means (K=3) | 3 segmentos de imóveis identificados |
| Regressão Linear | R² ≈ 0.92 |
| Ridge Regression | R² ≈ 0.92 |
| Gradient Boosting | R² ≈ 0.93 (melhor modelo) |

![PCA](images/pca_variancia.png)
![Clusters](images/kmeans_clusters.png)
![Predito vs Real](images/predito_vs_real.png)
![Feature Importance](images/feature_importance.png)

## ✅ Conclusões
- O **Gradient Boosting** foi o modelo com melhor desempenho (R²≈0.93)
- A variável mais impactante no preço foi **Avg. Area Income** (renda da área)
- A segmentação K-Means revelou 3 perfis distintos de imóveis por faixa de preço
- **Próximos passos:** engenharia de features com dados geográficos do endereço 
  e otimização de hiperparâmetros com GridSearchCV

---
> Projeto desenvolvido por **Henrique Michalsky** — Curso de Cientista de Dados EBAC