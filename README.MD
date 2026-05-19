# Prática de Clusterização (Clustering Demo)

## Sobre a Prática
Esta prática tem como objetivo aplicar, analisar e comparar diferentes algoritmos de agrupamento (clustering) e técnicas de redução de dimensionalidade utilizando o famoso conjunto de dados **Iris**. Durante a execução do projeto, exploramos os impactos do ajuste de hiperparâmetros, diferentes métodos de escalonamento e técnicas de projeção espacial para avaliação dos resultados.

## Técnicas Utilizadas
* **K-Means**: Algoritmo de clusterização que divide os dados em $K$ grupos distintos, minimizando a inércia (variância intra-cluster). Requer a definição prévia da quantidade de clusters e assume que as partições têm formato esférico ou convexo.
* **DBSCAN (Density-Based Spatial Clustering of Applications with Noise)**: Método de agrupamento baseado em densidade que une pontos vizinhos em regiões densas, identificando pontos isolados em regiões de baixa densidade como ruído. É ideal para descobrir clusters de formatos não lineares e arbitrários.
* **PCA (Principal Component Analysis)**: Algoritmo de redução de dimensionalidade linear que projeta os dados nas direções de máxima variância (componentes principais). É amplamente utilizado para permitir visualizações 2D e 3D.
* **t-SNE (t-Distributed Stochastic Neighbor Embedding)**: Técnica avançada de redução de dimensionalidade não linear focada em preservar a estrutura local das vizinhanças. Muito popular e poderosa para visualização de padrões complexos.
* **Escalonamento de Dados**:
  * `StandardScaler`: Padroniza os dados removendo a média e escalonando para variância unitária.
  * `MinMaxScaler`: Transforma os dados escalonando cada *feature* independentemente para um intervalo fixo (geralmente entre 0 e 1).

## Resultados dos Exercícios

A partir dos testes práticos realizados nas células do final do Notebook, observou-se os seguintes resultados:

1. **Ajuste de Parâmetros do DBSCAN (`eps` e `min_samples`)**:
   * Foi possível notar uma alta sensibilidade do DBSCAN a seus parâmetros. Valores baixos de `eps` (ex: 0.3) trataram quase todo o dataset como ruído (tamanho excessivamente restritivo para a vizinhança).
   * À medida que se aumenta o `eps` e se reduz os `min_samples`, o algoritmo encontra regiões densas mais expansivas. Porém, devido à sobreposição natural entre as espécies *versicolor* e *virginica*, configurações mais soltas tendem a aglutinar ambas as espécies num mesmo cluster enorme, demonstrando os desafios do agrupamento por densidade em domínios sobrepostos.

   ![alt text](images/img_ex1.png)

2. **MinMaxScaler vs StandardScaler no K-Means**:
   * A padronização dos atributos influencia a distância euclidiana que o K-Means calcula.
   * Ao aplicar o K-Means (`n_clusters=3`), a execução sobre a base convertida com `MinMaxScaler` apresentou uma qualidade de coesão levemente superior, resultando em um **Silhouette Score** de **~0.505**. Em contrapartida, o uso de `StandardScaler` rendeu um score de **~0.460**.
   * Para este conjunto onde todos os atributos são comprimentos e larguras (mesma unidade física de cm), trazer as magnitudes estritamente para o intervalo `[0,1]` ajudou o particionamento do K-Means a separar ligeiramente melhor os dados.

   ![alt text](images/img_ex2.png)

3. **Análise Visual Linear vs. Não Linear (PCA vs t-SNE)**:
   * **PCA**: O gráfico de componentes principais identificou um componente dominante bem definido (capturando a variação isolada da classe *setosa*). No entanto, o plano 2D gerado resulta num borramento/cruzamento visível na fronteira entre as duas outras espécies.
   * **t-SNE**: Como o t-SNE modela a probabilidade condicional de vizinhos para desenhar o mapeamento 2D, ele quebra a linearidade e foi capaz de aproximar pontos que realmente pertencem às mesmas classes (criando "ilhas" isoladas). As fronteiras visualizadas tornam-se menos ambíguas se comparadas à projeção linear do PCA.

   ![alt text](images/img_ex3.png)
