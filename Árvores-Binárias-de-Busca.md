Uma árvore binária de busca é uma árvore que possui elementos menores que a raiz armazenados na sub-árvore da esquerda e elementos maiores que a raiz na subárvores da direita.

### Inserção:

- O primeiro elemento inserido assumirá o papel de raiz da árvore;
- Todo novo elemento entrará na árvore como uma folha;
- Se o elemento for menor ou igual à raiz será inserido no ramo da esquerda. Caso contrário, no ramo da direita.

### Remoção:
- Se o elemento a ser removido é um nó folha (sem filhos à esquerda e à direita), basta apontar o ramo onde ele se encontra do nó pai para null;
- Se o elemento a ser removido possui apenas um filho (à direita ou à esquerda), o filho assume seu lugar no ramo onde ele se encontra do nó pai;
- Se o elemento a ser removido possui dois ou mais filhos nos dois ramos, temos dois casos:
  - Se o elemento está no ramo direito de seu pai, pega-se o filho direto desse elemento, anda-se o mais a esquerda possível e substitui-se;
  - Se o elemento está no ramo esquerdo de seu pai, pega-se o filho esquerdo desse elemento, anda-se o mais a direita possível e substitui-se.

### Pesquisa:
- Verifica se a árvore é diferente de null;
- Compara a chave que está na raiz:
  - Se a chave for menor, vai para subárvore esquerda;
  - Se a chave for maior, vai para subárvore direita;
- Repete-se o processo recursivamento até que a chave procurada seja encontrada ou um nó folha seja atingido.
  
### Percorrer:
- Profundidade:
  - **Pré-ordem:** raiz, sub-árvore esquerda, sub-árvore direita
  - **Central (ou em ordem):** sub-árvore esquerda, raiz, sub-árvore direita
  - **Pós-ordem:** sub-árvore esquerda, sub-árvore direita, raiz

- Largura: imprime por níveis, da raiz para baixo. Utiliza uma fila de apoio.

Exemplo:

 <div align="center">

<img src="https://github.com/thaissavitoria/ComparacaoEntreArvores/blob/main/imgs/teoria/caminhamento.jpg" width=600px>

</div>