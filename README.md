<div align="center">

# 🎨 Art Portfolio

**Portfólio de arte — em construção.**

![Status](https://img.shields.io/badge/status-em_construção-orange?style=for-the-badge)
![Next.js](https://img.shields.io/badge/Next.js_16-000000?style=for-the-badge&logo=next.js&logoColor=white)
![React](https://img.shields.io/badge/React_19-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript_5-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_4-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white)

</div>

---

## 📖 Status

Este repositório está no **estágio inicial**: o projeto Next.js está configurado com TypeScript e Tailwind 4, mas a página inicial ainda é um placeholder. Não há galeria, rotas de obra ou conteúdo implementado.

O ambiente já está pronto para receber o conteúdo — é só começar a construir a partir de `app/page.tsx`.

## 🗺️ Roadmap

- [ ] Estrutura de dados das obras (título, ano, técnica, dimensões, imagem)
- [ ] Grade da galeria com layout responsivo
- [ ] Página individual por obra
- [ ] Modo claro/escuro (a base já está em `page.tsx` com `dark:`)
- [ ] Otimização de imagens com `next/image`
- [ ] Metadata e Open Graph para compartilhamento

## 🛠️ Stack

| Tecnologia | Versão | Uso |
| ---------- | ------ | --- |
| [Next.js](https://nextjs.org/) | 16 | Framework React (App Router) |
| [React](https://react.dev/) | 19 | Biblioteca de UI |
| [TypeScript](https://www.typescriptlang.org/) | 5 | Tipagem estática |
| [Tailwind CSS](https://tailwindcss.com/) | 4 | Estilização utilitária |

## 🚀 Como rodar localmente

### Pré-requisitos

- [Node.js](https://nodejs.org/) 18 ou superior
- npm, yarn, pnpm ou bun

### Instalação e execução

```bash
git clone https://github.com/Jlvieira0909/art-portfolio.git
cd art-portfolio
npm install

npm run dev      # desenvolvimento
npm run build    # build de produção
npm run start    # servir o build
npm run lint     # ESLint
```

Abra [http://localhost:3000](http://localhost:3000).

## 📁 Estrutura

```
art-portfolio/
├── app/
│   ├── page.tsx        # placeholder
│   ├── layout.tsx
│   └── globals.css
├── next.config.ts
└── tsconfig.json
```

## 🧩 Projetos relacionados

Enquanto este não fica pronto, o trabalho visual está em:

- [**thegallery**](https://github.com/Jlvieira0909/thegallery) — galeria de arte digital em formato de parede de museu
- [**portfolio**](https://github.com/Jlvieira0909/portfolio) — portfólio principal, com interface de sistema operacional

---

<div align="center">

Feito com ❤️ por [João Luiz Vieira](https://github.com/Jlvieira0909)

</div>
