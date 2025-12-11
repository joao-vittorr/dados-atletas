# 🏋️‍♂️ Dados dos Atletas

Projeto de certificação 2 (DEVstart) focado em **Programação Orientada a Objetos (POO)** com JavaScript. A aplicação gerencia os dados de atletas, calculando automaticamente IMC, média de notas e categoria de competição.

## 📋 Sobre o Projeto

Os organizadores da competição de ginástica precisavam de um software mais robusto para cadastrar os atletas. Este projeto implementa a classe `Atleta`, responsável por centralizar os atributos (dados pessoais) e métodos (cálculos) de cada competidor.

A aplicação é capaz de:
1. **Calcular a Categoria** baseada na idade (Infantil, Juvenil, Intermediário, Adulto).
2. **Calcular o IMC** (Índice de Massa Corporal).
3. **Calcular a Média Válida**, eliminando a maior e a menor nota dos jurados.

## 🚀 Tecnologias Utilizadas

* **JavaScript** (ES6+)
* Conceitos de Classes e Objetos (`class`, `constructor`, `this`).
* Métodos de Arrays (`sort`, `slice`, `reduce`).

## 🧠 Como funciona

A classe `Atleta` recebe os dados no momento da criação (instanciação) e fornece métodos para recuperar informações processadas:

* `calculaCategoria()`: Verifica a idade e retorna a categoria correspondente.
    * *Infantil: 9 a 11 anos*
    * *Juvenil: 12 e 13 anos*
    * *Intermediário: 14 e 15 anos*
    * *Adulto: 16 a 30 anos*
* `calculaIMC()`: Aplica a fórmula $peso / (altura \times altura)$.
* `calculaMediaValida()`: Ordena as notas, descarta as extremas e faz a média das centrais.

## 💻 Como Executar o Projeto

### Pré-requisitos
Certifique-se de ter o [Node.js](https://nodejs.org/) instalado em sua máquina.

### Passo a passo

1. Clone este repositório:
```bash
git clone [https://github.com/joao-vittorr/dados-atletas.git](https://github.com/joao-vittorr/dados-atletas.git)
```

2. Acesse a pasta do projeto:
```bash
cd dados-atletas
```

3. Execute o arquivo principal:
```bash
node dados-atletas.js
```

## 📊 Exemplo de Saída

### Ao executar a aplicação, o console exibirá:
```
Nome: Cesar Abascal
Idade: 30
Peso: 80
Altura: 1.7
Notas: 10,9.34,8.42,10,7.88
Categoria: Adulto
IMC: 27.68166089965398
Média válida: 9.253333333333334
```

## Autor
Desenvolvido por João Vitor Alexandre Ribeiro (joao-vittorr).
