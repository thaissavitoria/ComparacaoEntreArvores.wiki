Os arquivos de entrada e consulta foram gerados a partir dos arquivos geraArquivo .cpp e .hpp do projeto. Com a função uniform_real_distribution gera-se um double randômico no intervalo de 1 a 300 que é inserido no arquivo.
O vector foi aplicado com a classe set, que tem as mesmas características do vector, de ser um container, mas que se apresenta de maneira ordenada, não permite inserção de elementos repetidos e, na busca, com ajuda de iterator, aplica a busca binária por meio de uma estrutura de uma árvore binária.
Aplicando os métodos das estruturas detalhados anteriormente, as operações princpais ocorrem nos arquivos testes .cpp e .hpp.

- As funções iniciadas com a palavra cria, criam as estruturas a partir da quantidade de dados passada, lendo do arquivo de 500mil entrada, e retorna o tempo do processo. 
- As funções iniciadas com as palavras testSearch, realizam a pesquisa nas estrutura de acordo com os números lidos do arquivo e retorna o tempo do processo.
- As funções iniciadas com as palavras testRemove, realizam a pesquisa e remoção nas estrutura de acordo com os números lidos do arquivo e retorna o tempo do processo.
- As funções iniciadas com a palavra test seguida pelo nome de uma estrutura, são responsáveis por unir as duas acimas para cada tamanho de entrada de dados: 500, 5 mil, 50 mil e 500 mil. A única execeção é a do vector, onde o testSearch é chamado na função de criação da estrutura.

O main possui um menu feito com do while e switch onde é possível escolher qual estrutura será testada. Sendo 1 para Árvore Binária, 2 para AVL, 3 para Red Black, 4 para Map, 5 para Unordered Map, 6 para Vector e 0 para sair do programa.