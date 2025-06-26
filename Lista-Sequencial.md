# Lista Sequencial

## Descrição

A ****Lista Sequencial**** é uma estrutura de dados linear baseada em um vetor com tamanho fixo, que permite armazenar elementos de forma contígua na memória. Sua implementação prioriza simplicidade e eficiência em operações de acesso por índice, inserção e remoção em posições específicas.

## Principais Operações

### Inicialização

* ``ls_inicializar(int capacidade)``
Aloca memória e cria uma lista com a capacidade desejada.

### Inserção

* ``ls_inserir_inicio(lista, item)``
Insere um item na primeira posição, deslocando os demais elementos.

* ``ls_inserir_fim(lista, item)``
Adiciona um item ao final da lista.

* ``ls_inserir_meio(lista, item, posicao)``
Insere um item em uma posição específica, deslocando os elementos subsequentes.

### Remoção

* ``ls_remover_inicio(lista)``
Remove o primeiro item da lista.

* ``ls_remover_fim(lista)``
Remove o último item.

* ``ls_remover_meio(lista, posicao)``
Remove um item de uma posição específica, ajustando os elementos restantes.

### Utilitários

* ``ls_exibir(lista)``
Imprime todos os elementos armazenados na lista.

* ``ls_buscar(lista, item)``
Retorna a posição (1-based) do item na lista, ou 0 se não for encontrado.

* ``ls_tamanho(lista)``
Retorna o número de elementos atuais.

* ``ls_capacidade(lista)``
Retorna a capacidade máxima da lista.

* ``ls_vazia(lista)``
Verifica se a lista está vazia.

* ``ls_cheia(lista)``
Verifica se a lista atingiu sua capacidade máxima.

* ``ls_limpar(lista)``
Remove todos os elementos sem desalocar a memória.

* ``ls_liberar(&lista)``
Libera toda a memória associada à lista.

## Observações

* A inserção e remoção em posições intermediárias têm custo O(n), pois requerem deslocamento dos elementos.
* A lista não se expande automaticamente — sua capacidade é fixa, definida na inicialização.
* Ideal para situações em que o número máximo de elementos é conhecido previamente.