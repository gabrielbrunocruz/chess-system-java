# ♟️ Sistema de Jogo de Xadrez

Sistema de jogo de xadrez desenvolvido em **Java** para execução via console, estruturado em camadas e aplicando os principais conceitos de Programação Orientada a Objetos (POO).

## ✨ Funcionalidades

- **Interface em terminal:** exibição do tabuleiro com cores ANSI, destaque para os movimentos possíveis de cada peça e listagem de peças capturadas.
- **Regras completas de movimentação:** implementação da lógica de todas as peças (Rei, Dama, Torre, Bispo, Cavalo e Peão).
- **Controle de partida:** alternância de turnos, validação de jogadas e tratamento de exceções personalizadas.
- **Condições de jogo:** detecção automática de **Xeque** e **Xeque-mate**.
- **Jogadas especiais:**
  - **Roque** (pequeno e grande)
  - **En Passant**
  - **Promoção** de peão

## 🏗️ Estrutura do Projeto

- **`boardlayer`**: camada responsável pela estrutura genérica do tabuleiro, posições e peças base.
- **`chess`**: camada de regras do xadrez, lógica da partida e implementação das peças.
- **`application`**: camada de execução e interface do jogo no console.

## 🛠️ Tecnologias e Conceitos Utilizados

- **Java**
- **Programação Orientada a Objetos:** encapsulamento, herança, polimorfismo, classes e métodos abstratos, enumerações e sobrescrita.
- **Estruturas de Dados:** matrizes e listas.
- **Tratamento de Exceções:** exceções personalizadas por camada.
