A configuração da CPU onde o programa foi executado se encontram abaixo:

  <div align="center">
<img src="https://github.com/thaissavitoria/ComparacaoEntreArvores/blob/main/imgs/resultados/configpc.png" width=600px>
  </div>

O arquivo de consulta possuía aproximadamente 5900 nós do arquivo de 500 mil entradas, se compararmos em questão percentual, temos aproximadamente 1,2 % do arquivo de entradas no arquivo de consultas.

Nessas condicões, os tempos de **inserção** para cada quantidade de entrada de dados(500, 5 mil, 50 mil e 500 mil) foram:
<div align="center">

|                 |    Binária      | AVL     |  Red Black    |   Map    | Unordered Map   | Vector        |
| ----------------|-----------------| --------|---------------|----------|-----------------|---------------|
|  500            |   31 ms         | 1 ms    |   0 ms        |    1 ms  |    1 ms         |     1 ms      |
|  5000           |   5 ms          | 6 ms    |   5 ms        |   8 ms   |    7 ms         |    12 ms      |
|  50000          |   76 ms         | 101 ms  |   68 ms       |  115 ms  |   92 ms         |   131 ms      |
|  500000         |   962 ms        | 940 ms  |   666 ms      |  994 ms  |   633 ms        |   1149 ms     |

</div>

Essa tabela nos gera o seguinte gráfico:

  <div align="center">
<img src="https://github.com/thaissavitoria/ComparacaoEntreArvores/blob/main/imgs/resultados/inser.jpg" width=600px>
  </div>

A diferença na inserção na árvore binária de 500 entradas para as outras se deve ao fato de que ela foi a primeira a ser executada após a compilação, então é compreensível o atraso. 

Os tempos de busca para cada quantidade de entrada de dados(500, 5 mil, 50 mil e 500 mil), onde o nó encontrado, foram:

<div align="center">

|                 |    Binária      | AVL     |  Red Black    |   Map    | Unordered Map   | Vector (com set)       |
| ----------------|-----------------| --------|---------------|----------|-----------------|------------------------|
|  500            |   40 ms         | 6 ms    |   4 ms        |    8 ms  |   7 ms          |     8 ms               |
|  5000           |   14 ms         |  8 ms   |   5 ms        |  13 ms   |   9 ms          |    14 ms               |
|  50000          |   16 ms         |  8 ms   |   64 ms       |  21 ms   |   10 ms         |    21 ms               |
|  50000          |   19 ms         |  13 ms  |    12 ms      |  20 ms   |    10 ms        |  23 ms                 |

</div>
 <div align="center">
<img src="https://github.com/thaissavitoria/ComparacaoEntreArvores/blob/main/imgs/resultados/pesq.jpg" width=600px>
  </div>

Os tempos de pesquisa foram parecidos, a implementação do vector com o set ajudou na diminuição do tempo de execução da pesquisa no vector. Na primeira tentativa de implementação desse projeto, onde usou-se o vector com ajuda do binary_search e do sort, a pesquisa de 500 mil dados estava com um tempo bem maior se comparado as outras estruturas, algo em torno de 50 segundos. A decisão pelo set foi após detectar que o vector insere valores repetidos, e as outras estruturas não, então, para que a comparação fosse justa, tentou-se procurar um meio do vector não inserir valores repetidos, o set foi a solução escolhida.

Os tempos de pesquisa também estão dentro do esperado, pois o pesquisar deles gira em torno da implementação de uma pesquisa binária.

Os tempos de busca + remoção, que foram coletados juntos porque para remover algo precisa-se encontrar ele na estrutura, para cada quantidade de entrada de dados(500, 5 mil, 50 mil e 500 mil), foram:

<div align="center">

|                 |    Binária      | AVL     |  Red Black    |   Map    | Unordered Map   | Vector        |
| ----------------|-----------------| --------|---------------|----------|-----------------|---------------|
|  500            |    7 ms         | 5 ms    |   4 ms        |   10 ms  |    9 ms         |     11 ms     |
|  5000           |   12 ms         |  9 ms   |   8 ms        |  14 ms   |   10 ms         |    14 ms      |
|  50000          |   16 ms         | 11 ms   |   12 ms       |  19 ms   |    9 ms         |     21 ms     |
|  50000          |   18 ms         | 18 ms   |    15 ms      |   25 ms  |    15 ms        |     22 ms     |

</div>

Os tempos de busca e remoção foram parecidos também para todas, inclusive, em concordância com as informações supracitadas, parecidos com o tempo de suas pesquisas também. A disposição de tempos nos gera o seguinte gráfico:

 <div align="center">
<img src="https://github.com/thaissavitoria/ComparacaoEntreArvores/blob/main/imgs/resultados/pesqeremo.jpg" width=600px>
  </div>

Analisando quais fatores agiram sobre o custo de tempo de execução, percebe-se que a disposição dos dados do arquivo gerado aleatoriamente permitiu um bom desempenho das estruturas no geral, a porcentagem de números que deveriam ser removidos também ajudam no baixo tempo de pesquisa e remoção. Para um trabalho futuro, vale avaliar o comportamento das estruturas quando se precisa pesquisar mais.  
Então, vimos que, as outras estruturas podem ser consideradas quase que igualmente boas para o desenvolvimento do problema. O map e unordered map seriam mais fáceis de serem aplicados por terem funções já prontas e mostrarem bom tempo de inserção, pesquisa e remoção, mas nada impediria de usar as estruturas em árvore. Pessoalmente, analisando os tempos, aplicaria o unordered map, pelo fato de sua fácil implementação e de ele ter apresentado um custo geral um pouco menor na inserção e remoção de valores.
