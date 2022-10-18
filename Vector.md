O vector é um contêiner que organiza elementos de um determinado tipo em uma sequência linear. Ele permite acesso aleatório rápido a qualquer elemento e adições e remoções dinâmicas de e para a sequência. A imagem abaixo exemplifica a estrutura de um vector do tipo double.

<div align="center">
<img src="https://github.com/thaissavitoria/ComparacaoEntreArvores/blob/main/imgs/teoria/vectorestru.jpg" width=500px>
  </div>
  
Ele possui algumas operações mais práticas e didáticas que podem ser combinadas a outras funções para facilitar o desenvolvimento de operações complicadas. Para inserir no final, por exemplo, basta usar a função push_back, passando como parâmetro o valor que deseja inserir. Já para remover de qualquer posição, basta usar o erase, combinado com o iterator retornado pela função begin, somado com a posição de onde se deseja retirar o elemento.
  
<div align="center">
<img src="https://github.com/thaissavitoria/ComparacaoEntreArvores/blob/main/imgs/teoria/vectorpush.jpg" width=600px>
  </div>
  
  Outro exemplo de facilidade são as funções utilizadas no presente algoritmo, ambas da biblioteca `algorithm`, as funções `sort` e `binary_search` , com a ajuda das funções end e begin, que indicam o começo e o fim do vector, realizam operações custosas sem a necessidade de subprogramas auxiliares.
  
  Sort:

  <div align="center">
<img src="https://github.com/thaissavitoria/ComparacaoEntreArvores/blob/main/imgs/teoria/vectorsort.jpg" width=600px>
  </div>
    
Binary Search + Erase:

  <div align="center">
<img src="https://github.com/thaissavitoria/ComparacaoEntreArvores/blob/main/imgs/teoria/vecbinera.jpg" width=600px>
  </div>