# Sistema Bancário Otimizado com Python 🐍

Este projeto foi desenvolvido como parte do bootcamp de Python da [DIO (Digital Innovation One)](https://www.dio.me/). O objetivo principal foi refatorar um sistema bancário inicial para aplicar conceitos de funções, modularização e regras de argumentos em Python.

## 📋 Funcionalidades

O sistema permite realizar as principais operações bancárias através de um menu interativo:

- **Depósito:** Recebe valores positivos e atualiza o saldo. (Implementado com argumentos *positional-only*).
- **Saque:** Realiza saques respeitando o limite por operação, limite diário de saques e saldo disponível. (Implementado com argumentos *keyword-only*).
- **Extrato:** Exibe todas as movimentações e o saldo atual de forma formatada.
- **Gerenciamento de Usuários:** Permite cadastrar novos clientes (vinculados por CPF único).
- **Gerenciamento de Contas:** Permite criar contas correntes numeradas e vinculá-las a um usuário existente.
- **Listagem:** Lista todas as contas cadastradas no sistema.

## 🛠️ Tecnologias Utilizadas

- **Python 3.x**
- Biblioteca `textwrap`: Utilizada para formatar a interface do menu e strings multilinhas.

## 🧠 Conceitos Aplicados

Nesta versão do projeto, foram explorados recursos avançados da linguagem:

1.  **Argumentos Posicionais (`/`):** Utilizados na função de depósito para garantir uma sintaxe limpa.
2.  **Argumentos Nomeados (`*`):** Utilizados na função de saque para evitar erros de passagem de valores em funções com muitos parâmetros.
3.  **Híbrido:** Funções que misturam ambos os tipos de argumentos para maior flexibilidade.
4.  **Estruturas de Dados:** Uso intensivo de Listas e Dicionários para simular um banco de dados em memória.

## 🚀 Como Executar

1. Certifique-se de ter o Python instalado em sua máquina.
2. Clone este repositório ou copie o código para um arquivo chamado `sistema_bancario.py`.
3. Abra o terminal e execute:
   ```bash
   python sistema_bancario.py