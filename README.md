📰 Classificação de Notícias da BBC com TF-IDF, Regressão Logística e Árvore de Decisão

Este projeto desenvolve e analisa modelos de classificação multiclasse aplicados ao conjunto de notícias da BBC. O objetivo é prever a categoria de um artigo jornalístico com base em seu conteúdo textual, utilizando técnicas clássicas de aprendizado supervisionado, com foco em TF-IDF, Regressão Logística com Gradient Descent e uma implementação completa de Árvore de Decisão.

🗂️ Dataset

BBC News Articles Dataset
Fonte: Kaggle
Total: 2.225 artigos
Classes: 5 categorias

Sport

Business

Politics

Tech

Entertainment

Atributos disponíveis:

Category: classe alvo (multiclasse)

Text: conteúdo textual completo da notícia (não estruturado)

📌 Pré-processamento e Preparação dos Dados

Limpeza básica de texto: remoção de pontuação, lowercasing, normalização

Divisão dos dados:

60% treino

20% validação

20% teste

Conversão do texto usando TF-IDF (matriz de features de alta dimensionalidade)

🔍 Estudo Exploratório da Base de Dados

O projeto inclui:

✔️ Análise de Distribuição das Classes

Verificação de balanceamento entre as cinco categorias

Impacto do desbalanceamento no processo de treino

✔️ Exploração do texto

Tamanho médio dos artigos

Palavras mais frequentes por categoria

TF-IDF como ferramenta para capturar relevância semântico-estatística

🤖 Modelos Aplicados
📘 1. Regressão Logística (com Gradient Descent)

Treinada usando TF-IDF como entrada

Testada em 4 variações:

Sem regularização

Regularização Ridge (L2)

Regularização Lasso (L1)

Elastic Net (L1 + L2)

Utilizada para:

Avaliação de convergência

Construção das curvas de aprendizado

Análise comparativa entre regularizações

🌳 2. Árvore de Decisão (implementada do zero)

Implementação própria dos módulos de:

Treinamento

Predição

Critério de divisão: entropia ou Gini

Controle de profundidade máxima

Utilizada para curva de aprendizado aumentando a profundidade da árvore

📊 Análise de Consistência

Para comparar robustez e estabilidade, ambos os algoritmos (LR-GD e Árvore de Decisão) foram treinados com:

30% do conjunto de treino original

60% do conjunto de treino original

90% do conjunto de treino original

Mantendo validação e teste fixos.

Isso permite observar:

Overfitting

Underfitting

Sensibilidade à quantidade de dados

Impacto da regularização

📈 Curvas de Aprendizado

Foram gerados 5 gráficos:

LR-GD sem regularização

LR-GD com Ridge

LR-GD com Lasso

LR-GD com Elastic Net

Árvore de Decisão (variando a profundidade)

Cada gráfico exibe:

Erro no treino

Erro na validação

Comportamento conforme aumenta a quantidade de dados (no caso da AD, conforme aumenta a profundidade)

✔️ Avaliação no Conjunto de Teste

Para todos os modelos e variações, foram calculadas:

Precision

Recall

F1-score (micro)

F1-score (macro)

Essas métricas permitem comparar o desempenho entre:

Regularizações da LR

Comportamento da árvore

Sensibilidade a desbalanceamento

Performance geral no texto

🧩 Matrizes de Confusão

Foram selecionados os três modelos mais significativos (melhores resultados globais) e exibidas suas matrizes de confusão para:

Entender padrões de erro

Ver quais classes são confundidas entre si

Avaliar cobertura por categoria

Observar fraquezas específicas (ex.: Business x Politics)

🚀 Como Executar

Clone o repositório:

git clone https://github.com/mariogcqueiroz/IAProjeto2Classificacao.git
cd IAProjeto2Classificacao





Execute o notebook:

jupyter notebook notebooks/IA2.ipynb

🧠 Tecnologias Utilizadas

Python

NumPy

Pandas

Scikit-Learn (apenas para TF-IDF e utilidades)

Matplotlib / Seaborn

NLTK / spaCy (opcional)

Jupyter Notebook