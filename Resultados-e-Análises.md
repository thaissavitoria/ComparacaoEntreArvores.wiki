A configuração da CPU onde o programa foi executado se encontram abaixo:

  <div align="center">
<img src="https://github.com/thaissavitoria/ComparacaoEntreArvores/blob/main/imgs/resultados/configpc.png" width=600px>
  </div>

O arquivo de consulta possuía 5825 nós do arquivo de 500 mil entradas, se compararmos em questão percentual, temos aproximadamente 1,2 % do arquivo de entradas no arquivo de consultas.

Nessas condicões, os tempos de **inserção** para cada quantidade de entrada de dados(500, 5 mil, 50 mil e 500 mil) foram:
<div align="center">

|                 |    Binária      | AVL     |  Red Black    |   Map    | Unordered Map   | Vector        |
| ----------------|-----------------| --------|---------------|----------|-----------------|---------------|
|  500            |   52 ms         | 0 ms    |   0 ms        |    1 ms  |    2 ms         |     0 ms      |
|  5000           |   5 ms          | 7 ms    |   5 ms        |  12 ms   |   11 ms         |     6 ms      |
|  50000          |   68 ms         | 96 ms   |   62 ms       |  112 ms  |   90 ms         |    77 ms      |
|  500000         |   744 ms        | 878 ms  |   611 ms      |  832 ms  |   590 ms        |    509 ms     |

</div>

Essa tabela nos gera o seguinte gráfico:

  <div align="center">
<img src="https://github.com/thaissavitoria/ComparacaoEntreArvores/blob/main/imgs/resultados/inser.jpg" width=600px>
  </div>

A grande diferença de inserção na árvore binária de 500 entradas para as outras se deve ao fato de que ela foi a primeira a ser executada após a compilação, então é compreensível o atraso. Ademais, os outros tempos estão em acordo com o esperado. O da AVL é o maior pois ela tem baixa tolerância a árvores desbalanceadas, o que a faz aplicar mais rotações ao processo de inserção e remoção. O tempo de inserção do map também está alto devido ao processo de ordenação que ele realiza.

Os tempos de busca + remoção para cada quantidade de entrada de dados(500, 5 mil, 50 mil e 500 mil), onde o nó encontrado é retornado para o usuário, foram:

<div align="center">

|                 |    Binária      | AVL     |  Red Black    |   Map    | Unordered Map   | Vector        |
| ----------------|-----------------| --------|---------------|----------|-----------------|---------------|
|  500            |   49 ms         | 9 ms    |   7 ms        |   16 ms  |    9 ms         |     12 ms     |
|  5000           |   14 ms         | 12 ms   |  11 ms        |  17 ms   |   15 ms         |    26 ms      |
|  50000          |   17 ms         | 28 ms   |   26 ms       |  34 ms   |   19 ms         |    945 ms     |
|  50000          |   36 ms         | 191 ms  |   154 ms      |  183 ms  |   149 ms        |  49712 ms     |

</div>

O tempo da binária estar menor deve-se principalmente ao fato de ela não necessitar rebalancear as árvores após a remoção e de sua raiz ser o número 240.195(o primeiro inserido do arquivo de entradas), o que de certa forma, gera um estrutura um pouco balanceada se analisarmos que o intervalo dos números é de 1 a 300 e o arquivo contém diversos números maiores que esse. Outros fatores que afetam nesses quantitativos é a disposição dos dados do arquivo de consulta, já que a busca pode ser facilitada se um nó estiver próximo da raiz. 
Analisando também o restante das estruturas, com exceção do vector, vemos que o tempo de todas ficou parecido na maioria dos casos, o que mostra uma certa equalidade entre elas quando aplicadas aos nossos arquivos.
Já o vector, como era esperado, apresentou um enorme tempo de remoção e busca quando submetido á entradas maiores. Isso se deve ao fato de ele necessitar percorrer toda estrutura para excluir um determinado valor. O tempo ainda foi otimizado pelo fato de usarmos um método de ordenação e de pesquisa binária sobre ele para verificar se o elemento existe. Porém ele ainda se mostrou desvantajoso para esse tipo de aplicação.

Nesse caso, como houve uma enorme diferença entre o tempo de pesquisa do vector na estrutura de 500 mil entrada em comparação com as outras estruturas, separamos a análise em dois gráficos, para que a visualização não seja comprometida. O primeiro gráfico, não inclui os tempos do vector e o segundo inclui.

  <div align="center">
<img src="https://github.com/thaissavitoria/ComparacaoEntreArvores/blob/main/imgs/resultados/buscaerem.jpg" width=600px>
  </div>
  
<div align="center">
<img src="https://github.com/thaissavitoria/ComparacaoEntreArvores/blob/main/imgs/resultados/buscaeremcomvector.jpg" width=600px>
  </div>

Então, vimos que, com exceção do vector, as outras estruturas podem ser consideradas quase que igualmente boas para o desenvolvimento do problema. O map e unordered map seriam mais fáceis de serem aplicados por terem funções já prontas e mostrarem bom tempo de inserção, pesquisa e remoção, mas nada impediria de usar as estruturas em árvore.
