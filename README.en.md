<div align="center">

# PokeNext

[Português](README.md) | English

A Pokédex with the first 251 Pokémon, consuming the PokéAPI. It is the final project of Hora de Codar's Next.js course, rewritten for the **Next.js 13 App Router**.

![Next.js](https://img.shields.io/badge/Next.js_13-000000?style=for-the-badge&logo=nextdotjs&logoColor=white)
![React](https://img.shields.io/badge/React-61DAFB?style=for-the-badge&logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)
![Sass](https://img.shields.io/badge/Sass-CC6699?style=for-the-badge&logo=sass&logoColor=white)

</div>

## About

A study project. The course teaches Next.js with the Pages Router; here I adapted the final project to the new App Router model, with Server Components fetching data directly on the server, folder-based dynamic routes and TypeScript.

## Features

- Home page with cards for the first 251 Pokémon.
- Details page (`/pokemon/[id]`) with number, types, height and weight.
- Details page title and description generated with `generateMetadata`.
- Loading screen with an animated Poké Ball (`loading.tsx`), a custom 404 page and an "about" page.

## Tech stack and what I practiced

| Technology | What I practiced |
|---|---|
| Next.js 13 (App Router) | Async Server Components, dynamic routes, `loading.tsx`, `not-found.tsx` and `generateMetadata` |
| `next/image` | Remote images allowed by domain in `next.config.js` |
| TypeScript | `Pokemon` interface and typed page props |
| Service layer | `PokemonService` with `getAll` and `get` over the PokéAPI |
| Environment variables | API and image domain URLs kept out of the code |
| Tailwind CSS + Sass | Utilities combined with per-component styles |

## Getting started

1. Copy `.env.example` to `.env` and fill in:

```env
POKEMON_API_URL=https://pokeapi.co/api/v2/pokemon
POKEMON_INFO_API_URL=assets.pokemon.com
```

2. Install and run:

```bash
pnpm install
pnpm dev
```

## Author

**Gabriel Valentim Xavier de Arruda**, Full Stack software developer and Tech Lead, focused on Frontend.

[![Portfolio](https://img.shields.io/badge/Portfolio-valentim.software-8B6CF0?style=flat-square)](https://valentim.software)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-valentim--gab-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/valentim-gab)
[![GitHub](https://img.shields.io/badge/GitHub-Valentim--Gab-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/Valentim-Gab)
