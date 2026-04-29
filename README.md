# 🔢 Contador - Desafio DIO Bootcamp Java

Projeto desenvolvido como parte do Bootcamp de Java da [Digital Innovation One (DIO)](https://www.dio.me/), com o objetivo de praticar o uso de **exceções customizadas** em Java.

---

## 📋 Sobre o Projeto

O programa solicita dois números inteiros ao usuário e realiza uma contagem entre eles. Caso o primeiro parâmetro seja maior que o segundo, uma exceção personalizada é lançada informando o erro ao usuário.

---

## ⚙️ Funcionalidades

- Leitura de dois parâmetros inteiros via terminal
- Validação dos parâmetros com lançamento de exceção customizada
- Contagem e impressão dos números no intervalo informado

---

## 🚀 Como Executar

### Pré-requisitos

- [Java JDK 11+](https://www.oracle.com/java/technologies/downloads/) instalado
- Terminal / CMD

### Passos

1. Clone o repositório:
   ```bash
   git clone https://github.com/marialuizakoerich/projeto-dio-java-controle-fluxo-contador
   ```

2. Acesse a pasta do projeto:
   ```bash
   cd projeto-dio-java-controle-fluxo-contador
   ```

3. Compile os arquivos:
   ```bash
   javac Contador.java ParametrosInvalidosException.java
   ```

4. Execute o programa:
   ```bash
   java Contador
   ```

---

## 🖥️ Exemplo de Uso

**Entrada válida:**
```
Digite o primeiro parâmetro
3
Digite o segundo parâmetro
8
```

**Saída:**
```
Imprimindo o número 1
Imprimindo o número 2
Imprimindo o número 3
Imprimindo o número 4
Imprimindo o número 5
```

**Entrada inválida (primeiro maior que segundo):**
```
Digite o primeiro parâmetro
10
Digite o segundo parâmetro
5
```

**Saída:**
```
O segundo parâmetro deve ser maior que o primeiro
```

---

## 🗂️ Estrutura do Projeto

```
📦 projeto
 ┣ 📄 Contador.java
 ┗ 📄 ParametrosInvalidosException.java
```

### Descrição das Classes

| Classe | Descrição |
|---|---|
| `Contador` | Classe principal com o método `main` e a lógica de contagem |
| `ParametrosInvalidosException` | Exceção customizada lançada quando o primeiro parâmetro é maior que o segundo |

---

## 🧠 Conceitos Praticados

- Exceções customizadas (`extends Exception`)
- Lançamento e captura de exceções (`throw` / `try-catch`)
- Leitura de dados via terminal com `Scanner`
- Estrutura de repetição `for`

---
