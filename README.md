# Código Vivo | Landing Page

![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white)
![Bootstrap](https://img.shields.io/badge/Bootstrap-5.3-7952B3?logo=bootstrap&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-ES6-F7DF1E?logo=javascript&logoColor=black)

Landing page de conversão para um bootcamp de programação fictício, o Código Vivo.

## Sobre

Desenvolvi esta página para praticar design de landing page com foco em conversão, fugindo do
visual padrão de template Bootstrap. Usei o Bootstrap só como base de grid e reset; a identidade
visual, a tipografia e as interações são minhas.

A ideia de design foi aproximar a página do universo de quem programa: a lista de módulos aparece
como um log de terminal e o topo tem uma faixa de "commits ao vivo" em loop.

## Destaques

- Faixa de commits em loop no topo.
- Módulos do curso apresentados em formato de log, em vez de cards em grade.
- Depoimentos em marquee horizontal e bloco de preço em destaque.
- FAQ com `<details>` nativo, sem JavaScript.
- Scroll reveal e contadores animados com `IntersectionObserver`.
- Acessibilidade: navegação por teclado, contraste AA e respeito a `prefers-reduced-motion`.

## Stack

- HTML5 semântico
- CSS3 com custom properties, grid e animações em `@keyframes`
- Bootstrap 5.3 (grid e reset)
- JavaScript sem framework
- Tipografia: Space Grotesk, JetBrains Mono e Inter

## Estrutura

```
index.html
assets/
├── style.css
└── script.js
```

Projeto estático, sem etapa de build.

## Autor

**João Victor Catanante**: [GitHub](https://github.com/Jhon-catanante)
