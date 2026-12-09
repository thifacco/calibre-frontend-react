# next — 16.3.1

Framework React com App Router. É a base do projeto inteiro.

- **Tipo:** dependência de produção
- **Documentação consultada:** Context7 `/vercel/next.js`, docs da v16.3.6, que é a mesma linha 16.3
- **Aviso:** é **Next 16**, não 15. Antes de escrever código de rota, layout ou configuração, consulte também `node_modules/next/dist/docs/` (ver `AGENTS.md`)

## Onde o projeto usa

| API | Arquivo(s) | Uso |
|---|---|---|
| `rewrites()` em `next.config.ts` | `next.config.ts` | Proxy de `/api/*` para o back-end (porta 4000), que não tem CORS |
| `next/font/google` | `app/layout.tsx` | `Inter`, `Playfair_Display` e `Geist_Mono` expostas como CSS variables |
| `Metadata` (tipo) | `app/layout.tsx`, `app/cadastro/page.tsx`, `app/dashboard/page.tsx` | `title` e `description` por rota |
| `useRouter` de `next/navigation` | `RequireAuth`, `useLogin`, `useRegister`, `useSession`, `useComment`, `useReaction` | Redirecionar após login/cadastro e mandar para `/cadastro` em caso de 401 |
| `Link` de `next/link` | `AppHeader`, `MainNavSheet` | Navegação do shell |

## Proxy de API com `rewrites`

É o padrão que a documentação recomenda para substituir o campo `proxy` do CRA: o servidor Next encaminha a requisição, e o browser só enxerga a mesma origem.

```ts
// next.config.ts — como está no projeto
const apiProxyTarget = process.env.API_PROXY_TARGET ?? "http://localhost:4000";

const nextConfig: NextConfig = {
  async rewrites() {
    return [{ source: "/api/:path*", destination: `${apiProxyTarget}/api/:path*` }];
  },
};
```

- Os parâmetros capturados em `source` (`:path*`) podem ser reaproveitados em `destination`.
- Existe também a forma `{ beforeFiles, afterFiles, fallback }`. O projeto não usa porque nenhuma rota do Next colide com `/api`.

## Fontes com `next/font/google`

A opção `variable` gera uma CSS custom property em vez de aplicar a fonte direto. A classe `.variable` vai no `<html>`, e o Tailwind 4 consome a variável via `@theme inline`:

```tsx
const sans = Inter({ variable: "--font-sans", subsets: ["latin"], display: "swap" });
// <html className={`${sans.variable} ...`}>
```

```css
/* globals.css */
@theme inline {
  --font-sans: var(--font-sans);
}
```

> No projeto, renomear a `variable` no layout desliga a fonte em silêncio: o build não quebra, só a fonte some.

## `useRouter` (`next/navigation`)

Só funciona em Client Components (`"use client"`). Métodos:

| Método | Efeito |
|---|---|
| `router.push(href, { scroll?, transitionTypes? })` | Navega e **adiciona** uma entrada ao histórico |
| `router.replace(href, ...)` | Navega **sem** adicionar entrada; é o certo para redirecionar quem não tem sessão, porque o "voltar" não deve cair de novo na rota protegida |
| `router.refresh()` | Refaz a requisição ao servidor e re-renderiza os Server Components sem perder o estado do cliente |
| `router.prefetch(href)` | Pré-carrega a rota |
| `router.back()` / `router.forward()` | Histórico |

> Não confunda com `next/router`, que é da API do Pages Router e não funciona no App Router.

## `Metadata`

```ts
import type { Metadata } from "next";
export const metadata: Metadata = { title: "Calibre", description: "..." };
```

Não adicione `<title>` ou `<meta>` à mão no layout raiz: a Metadata API faz o streaming e remove duplicatas.

## Regras do projeto que tocam o Next

- `app/**/page.tsx` são Server Components finos: só compõem componentes de `/domain`.
- Nenhum dado é buscado no servidor nesta fase.
- Todo componente de `/domain` que usa hook, estado ou evento precisa de `"use client"`.
