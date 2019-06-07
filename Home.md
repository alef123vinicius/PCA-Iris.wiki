O PCA é utilizado para reduzir as dimensões de um conjunto de dados, projetando-o para
um sub-espaço dimensional a fim de aumentar a eficiência computacional, mantendo a maior
parte da informação. A partir da padronização dos dados e criação da matriz de covariância é
possível computar os vetores próprios (os principais componentes) de um conjunto de dados e
coletá-los em uma matriz de projeção. Cada um desses autovetores está associado a um
autovalor que pode ser interpretado como o "comprimento" ou "magnitude" do eigenvector
correspondente. Se alguns autovalores tiverem uma magnitude significativamente maior do que
outros, a redução do conjunto de dados por meio de PCA em um subespaço dimensional menor,
que neste exercício será mostrado como resultado da aplicação do PCA no conjunto iris.

Para compreender melhor primeiro foi realizado um histograma com as 4 características
diferentes, permitindo uma visualização dada pela figura 01 de como cada variável atua na
separação ou intersecção das classes. A partir da matriz obtida e encontrando os componentes
principais, determinou-se as direções do novo espaço de recurso e os autovalores determinam
sua magnitude. Em outras palavras, os autovalores explicam a variação dos dados ao longo dos
novos eixos da característica.

![](https://github.com/alef123vinicius/PCA-Iris/blob/master/histogramas.PNG)

O objetivo típico de um PCA é reduzir a dimensionalidade do espaço de recurso original,
projetando-o em um subespaço menor, onde os autovetores formam os eixos. No entanto, os
autovetores apenas definem as direções do novo eixo. A partir da figura 02 pode-se visualizar o
novo espaço que foi levado a partir dos dois componentes principais selecionados pelo
algoritmo, obtendo uma visão sobre o novo espaço que os dados foram levados.

![](https://github.com/alef123vinicius/PCA-Iris/blob/master/componentes_principais.PNG)