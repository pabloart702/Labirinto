# Labirinto A*

Este projeto implementa um sistema de resolução de labirintos em C++ utilizando o *Algoritmo de Busca A (A-Estrela)**. Ele é capaz de encontrar o caminho mais curto entre dois pontos em uma grade, considerando movimentos ortogonais e diagonais, além de aplicar penalidades para suavizar o trajeto.

## Funcionalidades

- **Algoritmo A Realista:** Utiliza uma função heurística (distância de Chebyshev/Euclidiana adaptada) para otimizar a busca.
- **Geração Aleatória:** Cria labirintos automaticamente com base em um percentual de obstáculos definido.
- **Suavização de Caminho:** Aplica custos diferenciais para evitar mudanças bruscas de direção e proximidade excessiva com obstáculos (quinas).
- Persistência em Arquivo: Suporta a leitura e salvamento de mapas no formato personalizado `.txt`.
- **Interface Interativa:** Menu completo no console para gerenciar o mapa, definir origem/destino e visualizar o caminho calculado.

## Estrutura do Código

- `coord.h/cpp`: Define a `struct Coord` para manipulação de coordenadas cartesianas (linha, coluna) e operações aritméticas entre pontos.
- `labirinto.h/cpp`: Contém a lógica principal, incluindo a classe `Labirinto` e a `struct Noh` (usada para representar os estados na busca).
- `labirinto_main.cpp`: Ponto de entrada do programa com a interface de menu para o usuário.

## Como Compilar e Executar
Como o projeto é modular, você deve compilar todos os arquivos `.cpp` juntos:
```bash
# Compilação usando GCC
g++ coord.cpp labirinto.cpp labirinto_main.cpp -o labirinto

# Execução no linux/unix                # Execução no windows
./labirinto                             labirinto.exe
```

## Instruções de Uso
Ao iniciar o programa, você verá o mapa atual (ou um aviso de mapa vazio). Use os números para navegar:

1. **Gerar Mapa:** Cria uma nova grade com obstáculos aleatórios.
    <p align="left">
        <img src="Imagens/mapa.png" alt="Exemplo de mapa gerado" width="500">
    </p>
2. **Ler Mapa:** Carrega um arquivo de texto contendo a estrutura de um labirinto.
3. **Definir Origem:** Digite as coordenadas `lin col` para marcar o início (`Or`).
4. **Definir Destino:** Digite as coordenadas `lin col` para marcar o fim (`De`).
5. Calcular Caminho: Executa o algoritmo A*. Se houver solução, o caminho será marcado com `..` e as estatísticas de tempo e nós processados serão exibidas.
    <p align="left">
        <img src="Imagens/solucao.png" alt="Exemplo de mapa com a origem e destino definidos" width="500">
    </p>

## Detalhes Técnicos
- **Custo Total ($f = g + h$):** Onde $g$ é o custo do caminho percorrido e $h$ é a estimativa heurística até o destino.
- **Listas Aberto/Fechado:** Utiliza `std::list` e iteradores para gerenciar a fronteira de busca e os nós já visitados.
- **Movimentos:** Suporta 8 direções (N, S, L, O e diagonais), com validação para evitar que o caminho "atravesse" quinas de obstáculos.


