# Previsão de rotatividade de clientes — rede de academias Model Fitness

**Objetivo:** prever quais clientes têm maior chance de cancelar no mês seguinte e propor ações de retenção.

**O que foi feito:**
- Análise exploratória das características dos clientes que ficam e que saem.
- Modelos de classificação: regressão logística e floresta aleatória (acurácia, precisão, revocação, F1, ROC AUC).
- Agrupamento de clientes (dendrograma e K-means com 5 clusters) e taxa de rotatividade por cluster.

**Principais resultados:**
- A regressão logística teve o melhor desempenho (acurácia 0,92; precisão 0,85; revocação 0,84; ROC AUC 0,97).
- A rotatividade mensal é de cerca de 26,5% e se concentra nos primeiros meses. Entre os clusters, varia de 3% a 51%: o maior risco está nos novatos com contrato mensal; os mais leais têm contratos longos ou alta frequência.

**Ferramentas:** pandas, scikit-learn, SciPy, seaborn, Matplotlib.
