```C++ 
map < double, int > map 
```

O map é um contêiner que armazena elementos em pares chave-valor. Ele armazena apenas chaves exclusivas, existindo apenas um valor para cada chave. Internamente, os elementos em um map são sempre ordenados por sua chave seguindo um critério de ordenação fraco estrito específico indicado por seu objeto de comparação interno. No exemplo de declaração acima, o valor chave é o double e o valor mapeado é o inteiro.
Para inserir dados no map usa-se a função insert, passando como parâmetros o par de dados que deseja-se inserir. Para acessar é necessário utilizar um iterator que pega o começo do map com a função begin. A partir desse acesso, é possível excluir por meio da função erase. As operações de pesquisa, remoção e inserção têm complexidade logarítmica.

```C++ 
unordered_map < double, int > umap 
```

O unordered map, como o próprio nome indica, é um map onde o elemento não é classificado em nenhuma ordem específica em relação a seu valor-chave ou valor mapeado, ou seja, desordenado. Ele é implementado usando tabelas hash em C++.

A estrutura de ambos pode ser melhor vizualidade na imagem abaixo:
<div align="center">
<img src="https://github.com/thaissavitoria/ComparacaoEntreArvores/blob/main/imgs/teoria/map.jpg" width=500px>
  </div>

Quando comparamos o map e unordered map obtemos as seguintes conclusões:

<p></p>
<div align="center">

|                        | Map                                            |  Unordered Map                                                           |                  
| -----------------------| -----------------------------------------------|------------------------------------------------------------------------- |
|  Ordenação             | ordem crescente (por padrão)                   |  não tem                                                                 |
|  Implementação         | auto balanceamento como o da árvore Red-Black  |  Tabela Hash                                                             |
|  Tempo de pesquisa     | log(n)                                         | O(n) no pior caso                                                        |
|  Tempo de inserção     | log(n) + Rebalanceamento                       | mesmo da pesquisa                                                        |
|  Tempo de deleção      | log(n) + Rebalanceamento                       | mesmo da pesquisa                                                        |
</div>
