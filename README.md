# Calculadora - IMC

Uma calculadora simples de Índice de Massa Corporal (IMC), feita com HTML, CSS e JavaScript puro.
![Texto alternativo](./previeew.jpeg)

## 📋 Sobre o projeto

O usuário informa nome, altura e peso, e a aplicação calcula o IMC, exibindo o resultado junto com a classificação (abaixo do peso, peso ideal, sobrepeso, obesidade grau I/II/III).

## 🖥️ Funcionalidades

- Cálculo do IMC a partir de peso (kg) e altura (cm)
- Classificação automática segundo os parâmetros da OMS
- Validação de campos obrigatórios (nome, altura e peso)
- Limpeza automática dos campos após o cálculo

## 📐 Fórmula utilizada

```
IMC = peso (kg) / altura² (m)
```

A altura é informada em **centímetros** no formulário e convertida para metros internamente antes do cálculo.

## 📊 Tabela de classificação

| IMC             | Classificação          |
|-----------------|-------------------------|
| < 18.5          | Abaixo do peso           |
| 18.5 – 24.9     | Peso ideal                |
| 25 – 29.9       | Levemente acima do peso   |
| 30 – 34.9       | Obesidade grau I          |
| 35 – 39.9       | Obesidade grau II         |
| ≥ 40            | Obesidade grau III        |

## 🚀 Como usar

1. Clone ou baixe este repositório
2. Abra o arquivo `index.html` no navegador
3. Preencha os campos **Nome**, **Altura** (em cm) e **Peso** (em kg)
4. Clique em **Calcular**
5. O resultado será exibido logo abaixo do formulário

## 📁 Estrutura do projeto

```
├── index.html      # Estrutura da página
├── styles.css      # Estilização visual
├── scripts.js       # Lógica de cálculo do IMC
└── README.md        # Este arquivo
```

## 🛠️ Tecnologias utilizadas

- HTML5
- CSS3
- JavaScript (Vanilla)

## 📌 Possíveis melhorias futuras

- Validação de valores negativos ou iguais a zero
- Opção de escolher a unidade da altura (cm ou m)
- Histórico de cálculos anteriores
- Responsividade para diferentes tamanhos de tela

## 📄 Licença

Este projeto é livre para uso e modificação.