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