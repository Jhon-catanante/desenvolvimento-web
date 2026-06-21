# Código Vivo — Landing Page

![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white)
![Bootstrap](https://img.shields.io/badge/Bootstrap-5.3-7952B3?logo=bootstrap&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-ES6-F7DF1E?logo=javascript&logoColor=black)

Landing page de um bootcamp de programação fictício, focada em conversão. Projeto estático (HTML/CSS/JS) construído sobre Bootstrap, com identidade visual própria e interações em JavaScript puro.

## Stack

- HTML5 semântico
- CSS3 (custom properties, grid, animações via `@keyframes` e `IntersectionObserver`)
- Bootstrap 5.3 (grid e reset base)
- JavaScript vanilla (sem frameworks)
- Google Fonts: Space Grotesk, JetBrains Mono, Inter

## Estrutura

```
codigovivo2/
├── index.html
└── assets/
    ├── style.css
    └── script.js
```

## Rodando localmente

Projeto 100% estático, sem build step. Basta abrir o `index.html` no navegador, ou servir com qualquer servidor local:

```bash
npx serve .
```

## Recursos da página

- Faixa de "commits ao vivo" em loop no topo
- Seção de módulos em formato de log (não cards em grid)
- Depoimentos em marquee horizontal
- Bloco de preço em destaque
- FAQ com `<details>` nativo
- Scroll reveal e contadores animados via `IntersectionObserver`
- Acessível: respeita `prefers-reduced-motion`, navegação por teclado, contraste AA

## Deploy

Projeto estático, pronto para deploy em Netlify, Vercel ou GitHub Pages sem configuração adicional.

---

Projeto fictício, criado para fins de portfólio.
