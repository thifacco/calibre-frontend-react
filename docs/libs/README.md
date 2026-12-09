# Bibliotecas de terceiros

Inventário das dependências do `calibre-frontend-react`, com a documentação relevante de cada uma para o uso que o projeto faz dela.

- **Fonte dos dados:** a lista vem do `package.json`, as versões do que está instalado em `node_modules` e o uso, dos imports em `app/`, `domain/`, `components/` e `lib/`. O projeto **não tem pasta `src/`**.
- **Fonte da documentação:** os trechos e as referências de API foram buscados no [Context7](https://context7.com). Cada arquivo indica o ID da biblioteca consultada e a versão da documentação que veio. Quando o Context7 não tinha a versão exata indexada, o arquivo informa isso.
- **Data do levantamento:** 2026-12-09.

> A fonte da verdade das dependências é o `package.json` (e o `package-lock.json`). Estes arquivos são documentação: se uma versão mudar lá, atualize aqui.

## Produção (`dependencies`)

| Biblioteca | Versão | Para que serve no Calibre | Doc |
|---|---|---|---|
| `next` | 16.3.1 | Framework: App Router, proxy de `/api`, fontes, navegação | [next.md](next.md) |
| `react` / `react-dom` | 19.2.8 | Componentes e hooks; `ApiContext` da sessão | [react.md](react.md) |
| `radix-ui` | 1.6.7 | Primitivos acessíveis por trás do shadcn (`Dialog`, `Label`, `Slot`) | [radix-ui.md](radix-ui.md) |
| `lucide-react` | 1.32.0 | Ícones | [lucide-react.md](lucide-react.md) |
| `sonner` | 2.0.8 | Toasts. **Instalado, mas sem uso hoje** | [sonner.md](sonner.md) |
| `next-themes` | 0.4.6 | Tema, só como dependência do `sonner.tsx`. **Sem uso hoje** | [next-themes.md](next-themes.md) |
| `class-variance-authority` | 0.7.1 | Variantes do `Button` | [class-variance-authority.md](class-variance-authority.md) |
| `clsx` | 2.1.1 | Composição condicional de classes (`cn`) | [clsx.md](clsx.md) |
| `tailwind-merge` | 3.6.0 | Resolve conflito de classes Tailwind (`cn`) | [tailwind-merge.md](tailwind-merge.md) |
| `tw-animate-css` | 1.4.0 | Animações de entrada e saída do `Sheet` | [tw-animate-css.md](tw-animate-css.md) |

## Desenvolvimento (`devDependencies`)

| Biblioteca | Versão | Para que serve no Calibre | Doc |
|---|---|---|---|
| `tailwindcss` / `@tailwindcss/postcss` | 4.3.3 | Estilo; tema em CSS, sem `tailwind.config.js` | [tailwindcss.md](tailwindcss.md) |
| `shadcn` | 4.18.0 | CLI que gera `components/ui/` e o `shadcn/tailwind.css` | [shadcn.md](shadcn.md) |
| `typescript` + `@types/*` | 5.9.3 | Tipagem e `npm run typecheck` | [typescript.md](typescript.md) |
| `eslint` / `eslint-config-next` | 9.39.5 / 16.3.1 | Lint com flat config | [eslint.md](eslint.md) |

## Achados do levantamento

- **`sonner` e `next-themes` estão instalados, mas nada os usa.** O `components/ui/sonner.tsx` foi gerado pelo shadcn, mas nenhum arquivo monta `<Toaster />` nem chama `toast()`. O `useTheme()` que ele usa também não tem `ThemeProvider` acima. Ou o projeto passa a usar toasts, ou dá para remover os dois pacotes e o arquivo.
- **O Context7 não tinha a versão exata indexada** de `react` 19.2.8, `tailwindcss` 4.3.3, `typescript` 5.9.3, `lucide-react` 1.32.0 e `eslint` 9.39.5. Nesses casos veio a documentação atual ou a da versão mais próxima, como cada arquivo indica.
- Os pacotes `@types/*` não têm documentação própria no Context7: são só declarações de tipo. Ficaram descritos dentro de [typescript.md](typescript.md).
