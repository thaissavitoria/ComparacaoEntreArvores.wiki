<div align="justify">
As árvores vermelho e preta, bem como a AVL, são modelos que se enquadram no grupo de estruturas de árvores balanceadas. Elas contém, além da variável para representar o conteúdo do nó, os ponteiros para os filhos direitos e esquerdos, como as outras ávores, elas tem um ponteiro para o pai e um bit para representar a cor (vermelho ou preto).

Ao restringir suas inserções e remoções pela coloração de seus nós, a árvore vermelho e preta garante que nenhum de seus caminhos terá comprimento maior que duas vezes (2x) o comprimento de qualquer outro caminho existente na árvore. Esse fator faz com que esse modelo de estrutura seja aproximadamente balanceada.
</div>

## Propriedades:
- Todo nó é vermelho ou preto;
- A raiz é sempre preta, mesmo sendo o único nó;
- Todo nó folha define seus filhos em null como sendo pretos;
- Se um nó é vermelho, então ambos os vizinhos são pretos;
- Para todo nó, todos os caminhos até as folhas apresentam o mesmo número de nós pretos;
- Para cada nova inserção, o nó criado começa com a cor vermelha;

## Inserção:

A operação de inserção pode ser realizada em uma árvore vermelho e preta em tempo de O(logn)
Os passos para executar essa operação são definidos abaixo:
- Faça uso do método de inserção da árvore binária para inserir um novo nó x na árvore t e deixe-o com a cor vermelha
- Para garantir que a árvore se encontra balanceada, o método de inserção é modificado para trabalhar com rotações e validação das colorações de cada nó.

Nessa estrutura são necessárias somente as rotações simples a direita e a esquerda.

O que ocorre com a árvore para manter seu balanceamento após uma inserção depende da cor dos nós de seus vizinhos. Para compreender seu balanceamento precisamos voltar a avaliar suas propriedades. As propriedades que mais exigem do algoritmo são a 2ª e 4ª, que precisam ser verificadas e avaliadas sob três casos distintos.

#### Caso 1
Quando o pai e o tio de um nó a ser inserido são vermelhos, basta trocar a cor do pai e do tio para preta e do avô (pai do pai) para vermelha. O avô se torna o novo item da recursão e os ponteiros são reorganizados um nível acima. Veja no exemplo a inserção do 4 na árvore:

<div align="center">
<img src="https://github.com/thaissavitoria/ComparacaoEntreArvores/blob/main/imgs/teoria/inscaso1_1.jpg" width=500px>
  </div>
  
  <div align="center">
<img src="https://github.com/thaissavitoria/ComparacaoEntreArvores/blob/main/imgs/teoria/inscaso1_2.jpg" width=500px>
  </div>
  
A situação acima nos leva para o caso 2.
 
 #### Caso 2
 Quando o tio de um item é preto, o item e seu pai são vermelhos e o item é o filho da direita, acontece uma rotação para a esquerda a partir da posição do pai e do item.
 
  <div align="center">
<img src="https://github.com/thaissavitoria/ComparacaoEntreArvores/blob/main/imgs/teoria/inscaso2.jpg" width=500px>
  </div>
  
A situação acima nos leva para o caso 3.

#### Caso 3
Quando o tio de um item é preto, o item e seu pai são vermelhos e o item é o filho da esquerda, deve-se modificar a cor do item do nível acima e gerar uma rotação para a direita.

  <div align="center">
<img src="https://github.com/thaissavitoria/ComparacaoEntreArvores/blob/main/imgs/teoria/inscaso3.jpg" width=500px>
  </div>
  
Assim, temos a nossa árvore do exemplo em acordo com as propriedades da Red Black.

## Remoção:

A operação de remoção também pode ser realizada em uma árvore vermelho e preta em tempo de O(logn).
Na remoção, temos 5 casos.

#### Caso 1
Quando o nó a ser removido é vermelho e possui apenas um filho ou não possui filhos, a remoção é análoga a de uma ávore binária comum. Veja no exemplo a remoção do 18 na árvore:

<div align="center">
<img src="https://github.com/thaissavitoria/ComparacaoEntreArvores/blob/main/imgs/teoria/remcaso1.jpg" width=500px>
  </div>
  

 #### Caso 2
 Quando o nó a ser removido é vermelho e seu sucessor também é vermelho, a remoção também é análoga a de uma árvore binária comum. Veja no exemplo a remoção do 33 na árvore:
 
  <div align="center">
<img src="https://github.com/thaissavitoria/ComparacaoEntreArvores/blob/main/imgs/teoria/remcaso2.jpg" width=500px>
  </div>
  
A situação acima nos leva para o caso 3.

#### Caso 3
Quando o nó a ser removido é preto e seu sucessor é vermelho, removemos o nó, substituimos pelo sucesso e pintamos o sucessor de preto. Veja no exemplo a remoção do 38 na árvore:

  <div align="center">
<img src="https://github.com/thaissavitoria/ComparacaoEntreArvores/blob/main/imgs/teoria/remcaso3.jpg" width=500px>
  </div>
  
#### Caso 4
Problema do duplo preto (quando retiramos um nó preto), foge da propriedade do mesmo número de pretos até o final da árvore e podemos ter mais 4 casos.
Para compreendê-lo, considere a seguinte nomenclatura:

- z: O nó a ser removido.
- y: o sucessor de z.
- x: O filho do sucessor antes de qualquer modificação.
- w: O irmão de x antes da remoção de z

**Caso 4.1:** O irmão w de x é vermelho. Troca-se as cores de w e x.pai e realiza-se rotação à esquerda tendo como ponto de observação x.pai. Isso nos leva aos demais casos citados.

  <div align="center">
<img src="https://github.com/thaissavitoria/ComparacaoEntreArvores/blob/main/imgs/teoria/remcaso4_1.jpg" width=500px>
  </div>
  
**Caso 4.2:** O irmão w de x é preto e ambos os filhos de w são pretos. Atualiza-se w para vermelho e x levando-se para o se pai. Repete-se o processo a partir do novo x.

  <div align="center">
<img src="https://github.com/thaissavitoria/ComparacaoEntreArvores/blob/main/imgs/teoria/remcaso4_2.jpg" width=500px>
  </div>
  
**Caso 4.3:** O irmão w de x é preto, o filho esquerdo de w é vermelho e o da direita preto. Troca-se a cor de w e de seu filho esquerdo. Rotaciona a árvore para a direita usando como pivô w. Neste ponto, o novo irmão wde x é preto com o filho da direita na cor vermelha, o que nos leva ao caso 4.4.

  <div align="center">
<img src="https://github.com/thaissavitoria/ComparacaoEntreArvores/blob/main/imgs/teoria/remcaso4_3.jpg" width=500px>
  </div>
  
**Caso 4.4:** O irmão w de x é preto e o filho direito de w é vermelho. Rotaciona a árvore para a esquerda usando como pivô x.pai. w é pintado com a cor de x.pai
x.pai é pintado de preto. Pinta-se o filho direito de w de preto.

  <div align="center">
<img src="https://github.com/thaissavitoria/ComparacaoEntreArvores/blob/main/imgs/teoria/remcaso4_4.jpg" width=500px>
  </div>
  
#### Caso 5
Quando o nó a ser removido é vermelho e x, irmão de sucessão, é preto, pinta-se o x de vermelho e resolve-se os problemas pelos casos 4.