As árvores binárias de pesquisa são, em alguns casos, pouco recomendáveis para as operações básicas (inserção, remoção e busca). Pois, quando as árvores binárias de pesquisa estão desbalanceadas, as operações básicas se tornam mais lentas (O(n)). Garantindo o balanceamento, as consultas, inserções e remoções apresentarão custo em O(logn).
As árvores AVL são um exemplo de árvores balanceadas, elas foram introduzidas por Adelson Velskii e Landis em 1962, seu nome inclusive é a junção da inicial de seus criadores. Para garantir o balanceamento, a AVL calcula o desequilíbrio a partir da profundidade (nível) do nó mais distante de cada subárvore. Caso esse se encontre com um índice de desbalanceamento maior ou igual a 2, a árvore é recomposta por rotações. Esse cálculo é refeito para cada inserção e remoção. No caso de pesquisa e caminhamento em árvores AVL os métodos são os mesmos que os da árvores de busca binária.

### Cálculo de balanceamento 

Para obter o cálculo:
- Começamos atribuindo zero para todo nó folha da árvore
- Subimos um nível e somamos a subárvore a direita e subárvore esquerda
   - Ao avaliar a altura leve em conta que a subárvore direita leva para seu pai, sempre, valores positivos enquanto a subárvore esquerda leva valores negativos.
- Verifica-se se o resultado do calculo excede em uma unidade e, se exceder, a árvore estará desbalanceada e deve ser recomposta.

Por questões de eficiência, o valor obtido do balanceamento, para cada nível processado, é armazenado junto aos dados de cada nó, sendo esse atualizado a cada operação.

Exemplo de um árvore AVL:

<div align="center">
<img src="https://github.com/thaissavitoria/ComparacaoEntreArvores/blob/main/imgs/teoria/avl.jpg" width=500px>
 </div>

### Rotações
As rotações acontecem quando a árvore está desbalanceada e elas podem ser de quatro tipos: simples à esquerda, simples à direita, dupla à esquerda e dupla à direita.

- **Simples à esquerda:** pai do nó vira o filho esquerdo do nó, pai do nó passa a ser o pai do pai do nó e o filho direito do antigo pai do nó passa a ser o filho esquerdo do nó, se houver.

- **Simples à direita:** pai do nó vira o filho direito do nó, pai do nó passa a ser o pai do pai do nó e o filho esquerdo do antigo pai do nó passa a ser o filho direito do nó, se houver.

- **Dupla à esquerda:** aplica-se uma rotação simples à direita no filho direito do nó, e posteriormente, aplica-se um rotação simples à esquerda no nó desbalanceado.

- **Dupla à direita:** aplica-se uma rotação simples à esquerda no filho esquerdo do nó, e posteriormente, aplica-se um rotação simples à direita no nó desbalanceado.

Exemplo de rotação simples à direita:

<div align="center">
<img src="https://github.com/thaissavitoria/ComparacaoEntreArvores/blob/main/imgs/teoria/simdir.jpg" width=500px>
  </div>

Exemplo de rotação dupla à esquerda:

<div align="center">
<img src="https://github.com/thaissavitoria/ComparacaoEntreArvores/blob/main/imgs/teoria/dupesq.jpg" width=500px>
  </div>

### Inserção e remoção:
Os processos de remoção e inserção em árvores AVL são similares à aos de uma árvore binária de busca. Todavia, é preciso verificar o balanceamento e, se necessário, aplicar algumas das rotações.