# 💰 DevClub Convert Money

Um conversor de moedas desenvolvido com **HTML, CSS e JavaScript**, permitindo converter valores de **Real Brasileiro (BRL)** para **Dólar Americano (USD)** ou **Euro (EUR)**.

O projeto possui uma interface simples e interativa, permitindo que o usuário informe um valor, escolha a moeda desejada e visualize o resultado da conversão.

---

## 🎯 Sobre o Projeto

O **DevClub Convert Money** foi desenvolvido como um projeto de prática em **JavaScript**, trabalhando conceitos de manipulação do DOM, eventos, funções e formatação de valores monetários.

O usuário pode escolher entre:

* 🇧🇷 Real Brasileiro
* 🇺🇸 Dólar Americano
* 🇪🇺 Euro

A moeda de destino pode ser alterada através de um campo de seleção, atualizando também o nome e a imagem da moeda exibida na interface.

---

## 🚀 Funcionalidades

* 💵 Conversão de Real para Dólar
* 💶 Conversão de Real para Euro
* 🔄 Alteração dinâmica da moeda de destino
* 🖼️ Alteração da imagem da moeda
* 💰 Formatação dos valores monetários
* 🔢 Entrada de valores pelo usuário
* ⚡ Conversão através de botão
* 🎨 Interface visual personalizada

---

## 🛠️ Tecnologias Utilizadas

* **HTML5** — Estrutura da aplicação
* **CSS3** — Estilização da interface
* **JavaScript** — Lógica de conversão e interação
* **Google Fonts** — Fontes utilizadas na interface

As fontes utilizadas no projeto são **Oswald** e **Roboto**.

---

## 💱 Moedas

O conversor trabalha com as seguintes moedas:

| Moeda                | Código | Cotação utilizada |
| -------------------- | ------ | ----------------: |
| 🇧🇷 Real Brasileiro | BRL    |           R$ 1,00 |
| 🇺🇸 Dólar Americano | USD    |           R$ 5,20 |
| 🇪🇺 Euro            | EUR    |           R$ 6,20 |

> ⚠️ As cotações utilizadas no projeto são valores definidos diretamente no código e servem para fins de estudo. Elas não representam necessariamente as cotações atuais do mercado.

---

## 🧠 Como Funciona

O usuário informa um valor em Real e escolhe a moeda para a qual deseja realizar a conversão.

Por exemplo:

```text
R$ 100,00 → Dólar

100 ÷ 5,20 = US$ 19,23
```

Ou:

```text
R$ 100,00 → Euro

100 ÷ 6,20 = € 16,13
```

O resultado é formatado utilizando o recurso `Intl.NumberFormat`, permitindo apresentar os valores de acordo com o padrão monetário de cada país.

---

## 🔄 Alteração da Moeda

Ao selecionar outra moeda, a aplicação altera dinamicamente:

* Nome da moeda
* Imagem da moeda
* Valor convertido

A aplicação utiliza um evento `change` no campo de seleção para detectar a alteração feita pelo usuário.

---

## 📂 Estrutura do Projeto

```text
📁 DevClub-Convert-Money
│
├── 📁 assets
│   ├── 🖼️ logo.gif
│   ├── 🖼️ brasil 2.png
│   ├── 🖼️ estados-unidos (1) 1.png
│   ├── 🖼️ euro.png
│   └── 🖼️ Vector.png
│
├── 📄 index.html
├── 📄 style.css
└── 📄 scripts.js
```

Você também pode utilizar a extensão **Live Server** para visualizar o projeto durante o desenvolvimento.

---

## 📚 O que foi praticado

Durante o desenvolvimento deste projeto, foram praticados conceitos importantes de JavaScript:

* Variáveis
* Funções
* Condicionais `if`
* Manipulação do DOM
* `querySelector()`
* `getElementById()`
* `innerHTML`
* Alteração de atributos com `.src`
* Eventos com `addEventListener()`
* Evento `change`
* Evento `click`
* `Intl.NumberFormat()`
* Conversão de valores
* Seleção de elementos HTML
* Interação entre JavaScript e HTML

---

## 🎯 Objetivo

O principal objetivo do projeto foi praticar **JavaScript aplicado ao desenvolvimento Front-End**, criando uma aplicação capaz de receber informações do usuário, realizar cálculos e atualizar a interface dinamicamente.

---

## 👨‍💻 Autor

**Rian Lucas**

Desenvolvedor Front-End em costante aprendizado...

---

## 🔗 Link do Projeto

https://riannlucass.github.io/Projeto-conversor-de-moedas/

---

