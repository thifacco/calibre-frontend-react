# next-themes — 0.4.6

Troca de tema (claro/escuro/sistema) para Next.js, sem flash no carregamento.

- **Tipo:** dependência de produção
- **Documentação consultada:** Context7 `/pacocoursey/next-themes`, v0.4.6 (a versão exata)

## Situação no projeto: só é dependência transitiva de UI

O único uso é `useTheme()` dentro de `components/ui/sonner.tsx`, gerado pelo shadcn, e esse arquivo também não é usado (ver [sonner.md](sonner.md)). **Não há `ThemeProvider` montado.**

Isso é coerente com o produto: o Calibre é de **tema único e escuro** por identidade. O `<html>` recebe a classe `dark` fixa em `app/layout.tsx`, e `:root` e `.dark` têm os mesmos valores no `globals.css`. Não existe tema claro para alternar.

## Como a biblioteca funciona (para referência)

```tsx
// app/layout.tsx
import { ThemeProvider } from "next-themes";

export default function Layout({ children }) {
  return (
    <html suppressHydrationWarning>
      <body>
        <ThemeProvider attribute="class">{children}</ThemeProvider>
      </body>
    </html>
  );
}
```

- `ThemeProvider` é **Client Component**.
- `suppressHydrationWarning` no `<html>` é necessário porque a biblioteca altera esse elemento antes da hidratação. A flag vale só para um nível, então não esconde avisos de outros elementos.
- `attribute="class"` é o que o Tailwind espera para a variante `dark:`. O padrão da biblioteca é `data-theme`.

### Props do `ThemeProvider`

| Prop | Padrão | O que faz |
|---|---|---|
| `attribute` | `'data-theme'` | Atributo do `<html>` alterado (`class` ou `data-*`) |
| `defaultTheme` | `'system'` | Tema inicial |
| `forcedTheme` | — | Força um tema na página, sem salvar preferência |
| `enableSystem` | `true` | Segue `prefers-color-scheme` |
| `enableColorScheme` | `true` | Informa o esquema de cor ao browser (inputs nativos etc.) |
| `themes` | `['light', 'dark']` | Lista de temas |
| `storageKey` | `'theme'` | Chave no `localStorage` |
| `disableTransitionOnChange` | `false` | Desliga transições CSS na troca |
| `value`, `nonce`, `scriptProps` | — | Mapeamento de valores, CSP e props do script injetado |

## Recomendação

Se o projeto adotar o `sonner`, não vale montar um `ThemeProvider` só para isso: passe `theme="dark"` direto ao `Toaster`. Se não adotar, `next-themes` pode sair junto com o `sonner`.
