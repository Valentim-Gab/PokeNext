<div align="center">

# PokeNext

Português | [English](README.en.md)

Pokédex com os 251 primeiros Pokémon, consumindo a PokéAPI. É o projeto final do curso de Next.js do Hora de Codar, reescrito para o **App Router do Next.js 13**.

![Next.js](https://img.shields.io/badge/Next.js_13-000000?style=for-the-badge&logo=nextdotjs&logoColor=white)
![React](https://img.shields.io/badge/React-61DAFB?style=for-the-badge&logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)
![Sass](https://img.shields.io/badge/Sass-CC6699?style=for-the-badge&logo=sass&logoColor=white)

</div>

## Sobre

Projeto de estudo. O curso ensina Next.js com o Pages Router; aqui eu adaptei o projeto final para o modelo novo do App Router, com Server Components buscando os dados direto no servidor, rotas dinâmicas por pasta e TypeScript.

## Funcionalidades

- Página inicial com os cards dos 251 primeiros Pokémon.
- Página de detalhes (`/pokemon/[id]`) com número, tipos, altura e peso.
- Título e descrição da página de detalhes gerados com `generateMetadata`.
- Tela de carregamento com uma pokébola animada (`loading.tsx`), página 404 personalizada e página "sobre".

## Tecnologias e o que pratiquei

| Tecnologia | O que pratiquei |
|---|---|
| Next.js 13 (App Router) | Server Components assíncronos, rotas dinâmicas, `loading.tsx`, `not-found.tsx` e `generateMetadata` |
| `next/image` | Imagens remotas liberadas por domínio em `next.config.js` |
| TypeScript | Interface `Pokemon` e tipagem das props das páginas |
| Camada de serviço | `PokemonService` com `getAll` e `get` sobre a PokéAPI |
| Variáveis de ambiente | URLs da API e do domínio de imagens fora do código |
| Tailwind CSS + Sass | Utilitários combinados com estilos por componente |

## Como executar

1. Copie `.env.example` para `.env` e preencha:

```env
POKEMON_API_URL=https://pokeapi.co/api/v2/pokemon
POKEMON_INFO_API_URL=assets.pokemon.com
```

2. Instale e rode:

```bash
pnpm install
pnpm dev
```

## Autor

**Gabriel Valentim Xavier de Arruda**, desenvolvedor de software Full Stack e Tech Lead, com foco em Frontend.

[![Portfólio](https://img.shields.io/badge/Portfólio-valentim.software-8B6CF0?style=flat-square)](https://valentim.software)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-valentim--gab-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/valentim-gab)
[![GitHub](https://img.shields.io/badge/GitHub-Valentim--Gab-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/Valentim-Gab)
