# 🚗 Predição de Compra de Carros com XGBoost

## 📊 Objetivo
Desenvolver um modelo de Machine Learning utilizando XGBoost para prever a propensão de clientes à compra de carros.

## 🗂 Base de Dados
A base contém as seguintes variáveis:
- Age
- AnnualSalary
- Gender
- Purchased (variável target)

## 🔎 Etapas do Projeto

1. Análise exploratória dos dados
2. Tratamento de variáveis categóricas (Label Encoding)
3. Matriz de correlação
4. Separação treino/teste
5. Treinamento com XGBoost
6. Avaliação do modelo
7. Feature Importance

## ⚙️ Modelo Utilizado
XGBoost Classifier com os seguintes hiperparâmetros:
- max_depth=3
- learning_rate=0.1
- n_estimators=100

## 📈 Resultados

- Acurácia: **90%**
- Precision média: 0.90
- Recall médio: 0.89
- F1-score médio: 0.90

## 🔥 Principais Insights

- Age foi a variável mais importante.
- AnnualSalary teve influência moderada.
- Gender teve baixa relevância no modelo.

## 🛠 Tecnologias Utilizadas

- Python
- Pandas
- Scikit-Learn
- XGBoost
- Matplotlib
- Seaborn

---

Projeto desenvolvido para prática de Machine Learning.
