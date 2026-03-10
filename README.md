A empresa Telecom X quer antecipar o problema da evasão. 
Esse é um projeto de machine learning que vai prever a evasão e ajudar a empresa a tomar decisões estratégicas.

Como o objetivo da análise é prever o churn, o modelo de regressão linear balanceado consegue mais true positive (294) e menos false negative (80)
O false  negative é o mais crítico na análise de churn.
Nesse modelo balanceado a acurácia é menor, mas o recall é maior, então esse modelo é melhor para o nosso objetivo, pq ele prevê mais quem vai sair e a empresa consegue agir.

As variáveis que tem um forte impacto no churn são: tipo de contrato e tempo na empresa.
