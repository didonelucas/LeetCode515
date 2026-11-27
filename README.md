# Lucas Didoné de Oliveira
# LeetCode515 
O exercício feito foi o 515 do LeetCode, Find Largest Value in Each Tree.
No meu código feito em aula eu acreditava que estava no caminho certo mas estava dando falha de segmentação pois estava acessando posições inexistentes na memória.
Quando cheguei em casa ajustei o código tentando manter a lógica que eu estava utilizando em aula, precisei adicionar um parâmetro na função que foi o i para representar o nivel atual do nodo da árvore, daí a variável nível passou a controlar quantos níveis já foram registrados no vetor.
Na versão feita em aula, eu comparava diretamente os filhos esquerdo e direito do nó raiz, mas isso não cobria todos os casos, daí eu mudei para comparar o valor do nodo atual com o maior valor já armazenado no vetor para aquele nível, daí se fosse maior eu substituia.
Esses 2 foram os principais pontos que corrigi para o meu código passar a funcionar.
