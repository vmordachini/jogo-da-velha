# Tic-Tac-Toe · Jogo da Velha

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white) ![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white) ![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)

[English](#english) · [Português](#português)

## English

The classic tic-tac-toe in plain HTML, CSS and JavaScript. The game logic lives in its own class, separate from the code that handles the page.

### Features

- Two players (X and O) on a 3x3 board.
- Player names can be set before the game starts.
- Automatic win and draw detection across rows, columns and diagonals.
- Responsive layout that highlights the current turn and the winner.
- Restart button that resets the board without reloading the page.

### Structure

- `index.html`: page structure, board and controls.
- `style.css`: layout with Flexbox, CSS variables for colors, hover effects.
- `js/TicTacToe.js`: the `TicTacToe` class with the game rules (board state, move validation, turn switching).
- `js/main.js`: controller that handles the DOM, captures clicks and updates the page from the game state.

### Running

No dependencies or server needed.

```bash
git clone https://github.com/vmordachini/jogo-da-velha.git
```

Open `index.html` in any browser.

## Português

O clássico jogo da velha em HTML, CSS e JavaScript puro. A lógica do jogo fica em uma classe própria, separada do código que cuida da página.

### Funcionalidades

- Dois jogadores (X e O) em um tabuleiro 3x3.
- Nomes dos jogadores definidos antes da partida.
- Detecção automática de vitória e empate em linhas, colunas e diagonais.
- Layout responsivo que destaca o turno atual e o vencedor.
- Botão de reinício que limpa o tabuleiro sem recarregar a página.

### Estrutura

- `index.html`: estrutura da página, tabuleiro e controles.
- `style.css`: layout com Flexbox, variáveis CSS para cores, efeitos de hover.
- `js/TicTacToe.js`: a classe `TicTacToe` com as regras do jogo (estado do tabuleiro, validação de jogadas, troca de turno).
- `js/main.js`: controlador que manipula o DOM, captura os cliques e atualiza a página a partir do estado do jogo.

### Como rodar

Não precisa instalar nada nem subir servidor.

```bash
git clone https://github.com/vmordachini/jogo-da-velha.git
```

Abra o `index.html` em qualquer navegador.
