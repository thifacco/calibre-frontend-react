# class-variance-authority (cva) — 0.7.1

Cria funções que devolvem a string de classes de um componente a partir de variantes tipadas.

- **Tipo:** dependência de produção
- **Documentação consultada:** Context7 `/joe-bell/cva` (documentação da branch `main`; a primeira consulta, mais específica, não retornou trechos)

> O mesmo autor publica a próxima geração no pacote `cva`, com a API `cva({ base, variants })`. O projeto usa o pacote `class-variance-authority`, com a assinatura `cva(base, config)`. Não misture os exemplos dos dois.

## Onde o projeto usa

Só em `components/ui/button.tsx` (gerado pelo shadcn):

```ts
const buttonVariants = cva("inline-flex items-center ... [&_svg:not([class*='size-'])]:size-4", {
  variants: {
    variant: { default, outline, secondary, ghost, destructive, link },
    size:    { default, xs, sm, lg, icon, "icon-xs", "icon-sm", "icon-lg" },
  },
  defaultVariants: { variant: "default", size: "default" },
});
```

## API

```ts
import { cva, type VariantProps } from "class-variance-authority";

const button = cva(["font-semibold", "border", "rounded"], {
  variants: {
    intent: {
      primary: "bg-blue-500 text-white border-transparent",
      secondary: "bg-white text-gray-800 border-gray-400",
    },
    size: { small: "py-1 px-2 text-sm", medium: "py-2 px-4 text-base" },
    disabled: { false: null, true: "opacity-50 cursor-not-allowed" }, // variante booleana
  },
  compoundVariants: [
    { intent: "primary", disabled: false, class: "hover:bg-blue-600" },
  ],
  defaultVariants: { intent: "primary", size: "medium", disabled: false },
});

button();                                     // aplica os defaultVariants
button({ intent: "secondary", size: "small" });
button({ className: "w-full" });              // classe extra no fim
```

| Chave | O que faz |
|---|---|
| base (1º argumento) | Classes sempre aplicadas (string ou array) |
| `variants` | Cada variante mapeia valor → classes; `null` não aplica nada |
| `compoundVariants` | Classes aplicadas quando **várias** variantes casam ao mesmo tempo (`class` ou `className`) |
| `defaultVariants` | Valor usado quando a prop não é passada |

## Tipagem das props

```tsx
export interface ButtonProps
  extends React.ButtonHTMLAttributes<HTMLButtonElement>,
    VariantProps<typeof button> {}
```

`VariantProps<typeof x>` extrai as variantes como props opcionais e tipadas.

## Combinação com `cn`

O `cva` só concatena: ele não resolve conflitos de Tailwind. Por isso o `Button` faz `cn(buttonVariants({ variant, size }), className)`, e o `tailwind-merge` dentro do `cn` garante que a classe passada por quem usa o componente vença a da variante (ver [tailwind-merge.md](tailwind-merge.md)).
