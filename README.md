<div align="center">

<img src="assets/svg/logo.svg" width="110" height="110" alt="Logo Clipboard"/>

# Clipboard

**Landing Page desenvolvida a partir de um desafio do Frontend Mentor**

*Projeto de estudo e prática com arquitetura AXIS*

[![Status](https://img.shields.io/badge/status-concluído-e8e4de?style=flat-square&labelColor=10b981&color=1c1b2e)](https://lvcascouto.github.io/lp-clipboard/)&nbsp;
[![Desenvolvido com AXIS](https://img.shields.io/badge/desenvolvido%20com-AXIS-e8e4de?style=flat-square&labelColor=3437e6&color=1c1b2e)](https://github.com/lvcascouto/axis)&nbsp;
[![Finalidade](https://img.shields.io/badge/finalidade-estudo-e8e4de?style=flat-square&labelColor=orange&color=1c1b2e)](https://github.com/lvcascouto/axis)&nbsp;
[![Licença](https://img.shields.io/badge/licença-MIT-e8e4de?style=flat-square&labelColor=ef4444&color=1c1b2e)](./LICENSE)

</div>

<p align="center">
  <a href="#projeto">Sobre</a>&nbsp;&nbsp;&nbsp;|&nbsp;&nbsp;&nbsp;
  <a href="#o-que-pratiquei">O que pratiquei</a>&nbsp;&nbsp;&nbsp;|&nbsp;&nbsp;&nbsp;
  <a href="#tecnologias">Tecnologias</a>&nbsp;&nbsp;&nbsp;|&nbsp;&nbsp;&nbsp;
  <a href="#estrutura">Estrutura</a>
</p>

<br>

## PROJETO 

Solução desenvolvida para o desafio [Clipboard Landing Page](https://www.frontendmentor.io/challenges/clipboard-landing-page-5cc9bccd6c4c91111378ecb9) do **Frontend Mentor**, utilizada como exercício prático para aplicar e validar o [AXIS](https://github.com/lvcascouto/axis), minha arquitetura Sass própria.

O objetivo foi além da reprodução visual do layout. O projeto foi desenvolvido para consolidar práticas de organização de estilos, utilização de design tokens, criação de componentes e construção de uma interface responsiva com uma estrutura modular.

A implementação também serviu como oportunidade para aplicar conceitos de acessibilidade, SEO e otimização de CSS em um projeto front-end completo.

🌐 [Acesse o projeto](https://lvcascouto.github.io/lp-clipboard/)

## O QUE PRATIQUEI

- **Arquitetura AXIS** — aplicação das cinco camadas da arquitetura: abstracts, base, layout, components e sections
- **Design tokens semânticos** — organização de cores, tipografia, espaçamento e motion por meio de partials
- **Tipografia fluida** — utilização da escala Major Third, com `clamp()` para adaptação dos tamanhos
- **Responsividade desktop-first** — aplicação de breakpoints por meio do mixin `respond()`
- **Acessibilidade** — uso de atributos ARIA, `sr-only`, `focus-visible` e `prefers-reduced-motion`
- **SEO e compartilhamento social** — configuração de meta tags, Open Graph, Twitter Card e URL canônica
- **Otimização de produção** — utilização de PurgeCSS purgado e minificado via Live Sass Compiler para produção

## TECNOLOGIAS

| Tecnologia | Uso |
|---|---|
| HTML5 | Estrutura semântica e acessível, com metadados de SEO e Open Graph |
| Sass/SCSS | Arquitetura AXIS, organização modular e criação de estilos |
| CSS3 | Layout, responsividade, tipografia fluida e microinterações |
| Live Sass Compiler | Compilação dos arquivos Sass/SCSS |
| PurgeCSS | Remoção de estilos não utilizados na versão de produção |
| Git/GitHub | Versionamento e publicação do projeto |

## ESTRUTURA

```
lp-clipboard/
├── assets/
│   ├── favicon/             → favicon.png e apple-touch-icon.png
│   ├── fonts/               → ClashDisplay-Variable.ttf
│   ├── media/img/           → Backgrounds do hero e imagens de conteúdo
│   └── svg/                 → Logo e ícones
├── dist/
│   └── main.min.css         → CSS minificado e purgado (produção)
├── src/
│   ├── css/
│   │   └── main.css         → CSS compilado (desenvolvimento)
│   └── sass/
│       ├── abstracts/       → Tokens, funções e mixins (AXIS)
│       ├── base/            → Reset, tipografia, estilos globais e utilitários (AXIS)
│       ├── layout/          → Container e estruturas de layout (AXIS)
│       ├── components/      → Componentes reutilizáveis (AXIS)
│       ├── sections/        → Estilos específicos de cada seção
│       └── main.scss        → Ponto de entrada da arquitetura
└── index.html               → Página principal
```

## LICENÇA

O código deste projeto está licenciado sob a licença MIT — veja o arquivo [LICENSE](./LICENSE).  
O design original pertence ao [Frontend Mentor](https://www.frontendmentor.io) e está sujeito aos [termos de uso](https://www.frontendmentor.io/terms) da plataforma.

## AUTOR

Desenvolvido por [Lucas Couto](https://linkedin.com/in/lucascouto-dev).  
Veja meu trabalho em [Lucas Code](https://lvcascode.com.br).
