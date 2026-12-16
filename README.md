**Do Caos à Ordem: O Desafio das Oito Peças**

**1. Sobre o projeto**

Do Caos à Ordem é um jogo de quebra-cabeça baseado no clássico 8-Puzzle, desenvolvido na disciplina de Estruturas de Dados. O jogo apresenta um tabuleiro 3 × 3 com oito peças numeradas e um espaço vazio. O objetivo é organizar as peças em ordem crescente, utilizando o espaço vazio para movimentá-las. O projeto foi desenvolvido em linguagem C e utiliza a biblioteca Raylib para a interface gráfica.

**2. Objetivo do jogo**

O objetivo é organizar o tabuleiro até alcançar a seguinte configuração:

1 2 3

4 5 6

7 8 0

O número 0 representa o espaço vazio. O jogador pode movimentar uma peça adjacente ao espaço vazio, respeitando os limites do tabuleiro.

**3. Funcionalidades**

- Interface gráfica com Raylib.
- Identificação do jogador pelo nome.
- Geração de uma configuração inicial solucionável.
- Contagem de movimentos realizados.
- Cronômetro para acompanhar o tempo da partida.
- Funcionalidade de desfazer o último movimento (Undo).
- Cálculo do número mínimo de movimentos por meio de Busca em Largura (BFS).
- Ranking de resultados, ordenado pela quantidade de movimentos e, em caso de empate, pelo menor tempo.
- Possibilidade de iniciar novas partidas com o mesmo tabuleiro inicial para os jogadores da sessão.

**4. Estruturas de dados e algoritimos utilizados**

O projeto utiliza diferentes estruturas de dados, escolhidas de acordo com as necessidades de cada funcionalidade.

**Pilha**

Utilizada para armazenar o histórico de movimentos do jogador e permitir a funcionalidade de desfazer jogadas (Undo). Segue o princípio LIFO (Last In, First Out), em que o último movimento armazenado é o primeiro a ser retirado.

**Fila**

Utilizada no algoritmo de Busca em Largura (BFS), responsável por calcular a solução com o menor número de movimentos. Segue o princípio FIFO (First In, First Out), explorando os estados do tabuleiro na ordem em que são inseridos.

**Lista**

Utilizada para armazenar os resultados dos jogadores que concluíram a partida, formando a base do ranking. A implementação utiliza um vetor de resultados.

**Merge Sort**

Algoritmo utilizado para ordenar o ranking de acordo com a quantidade de movimentos e, em caso de empate, pelo tempo de resolução.

**Vetores e matrizes**

Utilizados para representar o tabuleiro, armazenar os estados explorados pela BFS e guardar os resultados do ranking.

**5. Tecnologias e ferramentas**

- Linguagem: C.
- Biblioteca gráfica: Raylib.
- Compilador: GCC.
- Ambiente de desenvolvimento: MSYS2 UCRT64.
- Fontes: Inter e JetBrains Mono.

**6. Organização dos arquivos**

| Arquivo | Responsabilidade |
| --- | --- |
| main.c | Coordenação principal e inicialização do jogo. |
| interface.c / interface.h | Interface gráfica e interação com o jogador. |
| jogo.c / jogo.h | Controle do jogador e da partida. |
| tabuleiro.c / tabuleiro.h | Representação e operações do tabuleiro. |
| pilha.c / pilha.h | Implementação da pilha utilizada no histórico de movimentos. |
| fila.c / fila.h | Implementação da fila utilizada na BFS. |
| lista.c / lista.h | Implementação da lista e operações do ranking. |
| ranking.h | Definição da estrutura e das operações do ranking. |
| solver.c / solver.h | Algoritmo BFS para calcular a solução ótima. |
| teste.integração.c | Testes de integração entre os módulos. |
| fontes/ | Arquivos de fontes utilizados na interface gráfica. |

**7. Como executar o projeto**

**Pré-requisitos**

Para compilar e executar o jogo, é necessário ter:

- Windows.
- MSYS2 com o ambiente UCRT64.
- Compilador GCC.
- Biblioteca Raylib instalada no ambiente UCRT64.

**Instalação da Raylib**

No terminal MSYS2 UCRT64, execute:

pacman -S mingw-w64-ucrt-x86_64-gcc mingw-w64-ucrt-x86_64-raylib

**Compilação**

1. Abra o terminal MSYS2 UCRT64.
2. Acesse a pasta do projeto:

cd caminho/para/"DO CAOS À ORDEM"

3. Execute o comando de compilação:

gcc -std=c11 main.c interface.c jogo.c tabuleiro.c pilha.c fila.c lista.c solver.c -o oito_pecas.exe -lraylib -lopengl32 -lgdi32 -lwinmm -lm

**Execução**

Após a compilação, execute:

./oito_pecas.exe

Também é possível informar uma semente numérica para gerar uma configuração inicial reproduzível:

./oito_pecas.exe 123

Com a mesma semente, o programa gera o mesmo tabuleiro inicial.

**Importante:** execute o programa a partir da pasta raiz do projeto, pois os arquivos de fontes são carregados pelo caminho relativo fontes/.

**8. Testes**

O projeto possui um arquivo de testes de integração (teste.integração.c), que utiliza a biblioteca assert.h para verificar o funcionamento conjunto de diferentes módulos.

Os testes incluem:

- Inicialização e identificação do jogador.
- Registro de movimentos inválidos e válidos.
- Funcionalidade de desfazer movimentos.
- Verificação da conclusão da partida.
- Inserção e ordenação dos resultados no ranking.

Para compilar e executar os testes:

gcc -std=c11 teste.integração.c jogo.c tabuleiro.c pilha.c lista.c -o teste_integracao.exe

./teste_integracao.exe

**Repositório**

O código-fonte do projeto está disponível publicamente no GitHub:

https://github.com/isadora-rodriguess/ED_8puzzles
