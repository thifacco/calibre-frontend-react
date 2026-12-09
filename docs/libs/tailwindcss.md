# tailwindcss / @tailwindcss/postcss — 4.3.3

Framework de CSS utilitário, na **versão 4**, com configuração feita em CSS.

- **Tipo:** dependências de desenvolvimento
- **Documentação consultada:** Context7 `/tailwindlabs/tailwindcss.com`. A 4.3.3 **não estava indexada** e veio a documentação atual (linha 4).

## Diferença de configuração em relação ao Tailwind 3

- **Não existe `tailwind.config.js`.** O tema é declarado no CSS com `@theme`.
- O plugin do PostCSS virou um pacote separado, `@tailwindcss/postcss`.
- `postcss-import` e `autoprefixer` não são mais necessários: o import de CSS e os prefixos de fornecedor já vêm embutidos.

## Configuração no projeto

```js
// postcss.config.mjs
const config = { plugins: { "@tailwindcss/postcss": {} } };
export default config;
```

```css
/* app/globals.css */
@import "tailwindcss";
@import "tw-animate-css";
@import "shadcn/tailwind.css";

@custom-variant dark (&:is(.dark *));

@theme inline {
  /* tokens da paleta, fontes, raios... */
}
```

## `@theme` e `@theme inline`

`@theme` declara variáveis de tema, e o Tailwind gera os utilitários a partir delas: `--color-neon-pink` vira `bg-neon-pink`, `text-neon-pink` etc.

```css
@theme {
  --color-neon-pink: oklch(71.7% 0.25 360);
  --breakpoint-3xl: 1920px;
}
```

Use **`@theme inline`** quando a variável de tema **referencia outra variável**: o utilitário passa a usar o valor diretamente, em vez de resolver `var(...)` no escopo errado. É o caso do projeto, em que a paleta (`:root`/`.dark`) e as fontes do `next/font` são variáveis definidas fora do tema:

```css
@theme inline {
  --font-sans: var(--font-inter);
  --color-canvas: var(--acme-canvas-color);
}
```

## `@custom-variant`

Redefine ou cria variantes. O projeto faz a variante `dark:` depender da classe `.dark` em um ancestral, e não de `prefers-color-scheme`:

```css
@custom-variant dark (&:is(.dark *));
```

Como o `<html>` sempre leva `dark`, todo `dark:` dos componentes shadcn está sempre ativo, e isso é intencional (tema único escuro).

## Regras do projeto

- **Nenhuma cor literal em componente.** Só os tokens do `globals.css` (`bg-primary`, `text-muted-foreground`...). Ver "Design system" no `ARQUITETURA.md`.
- Mudança de paleta é feita no `globals.css`, não em componentes.
