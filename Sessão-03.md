## Data: 05/04/2018 às 10h00

### Participantes

* Presentes: Adrianne, Gesiel, Leonardo, Rafael Akiyoshi, Rafael Makaha, Thiago
* Ausentes: Afonso, João Pedro

### Pauta da sessão

1. Tentativas de utilização dos algoritmos Extra Tree Classifier, SGD e Kernel Aproximate;
2. Mudança no algoritmo utilizado anteriormente;
3. Definição da ordem do trabalho a ser apresentado;
4. Divisão de tarefas a serem realizadas pelos integrantes.

## Resultados 

### Uso dos algorítmos Extra Tree Classifier, SGD e Kernel Aproximate

A equipe notou que o Extra Tree Classifier não obteve um bom desempenho com os dados de treino e de teste, nesse quesito, o desempenho foi medido por meio da acurácia do método utilizando as features inicialmente propostas. Isso serviu para que a equipe obtivesse maior familiaridade com a relação de features selecionadas e algorítmos de classificação. Do mesmo modo, o Kernel aproximate apresentou uma relação de baixa acurácia (cerca de 50%). Entre os três, o SGD apresentou melhor performance, principalmente no quesito tempo de execução, dado o grande volume de dados.

### Mudança do Knn para o SGD

A equipe notou que a utilização do knn para um grande volumes de dados não funcionava (o que fica explícito no documento guia do sklearn), e que o mesmo guia orientava a utilização do SGD, nesse sentido, o processamento de dados foi consideravelmente mais rápido e os resultados de acurácia também foram melhores.

### Definição da ordem de conteúdos no trabalho a ser apresentado

Em conjunto, a equipe decidiu uma ordem de apresentação das decisões tomadas em um documento único, nomeado no github como trabalho1_particulas, de modo o mesmo contemplasse: 

* Introdução, descrevendo o problema e consequente classificação, os objetivos da equipe frente ao problema;
* Possíveis métricas a serem utilizadas para análise da solução, explicando o por que de cada uma delas;
* Resultados esperados a partir dos objetivos traçados;
* Informações a respeito do dataset;
* Explicação breve dos algoritmos de classificação utilizados pela equipe; 
* Análise das features;
* Uso do resultado de análise das features na execução dos algoritmos de classificação;
* Pré-Processamento com redução de features, relatando os métodos utilizados;
* Conclusão obtida com o uso dos algoritmos e;
* Apresentação dos resultados da solução apresentada.

### Divisão das tarefas

* Gesiel: fazer os gráficos de feature analysis
* Rafael Akiyoshi: implementação do Kernel Aproximate
* Thiago: Documentação no Jupyter-Notebook
* Adrianne: Exposição de motivos para a mudança da utilização do algoritmo KNN para o atual
* Leonardo: Descrição do problema
* Afonso e João Pedro: Documentação de Feature Reduction incluindo os métodos utilizados e os resultados obtidos
