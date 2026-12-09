# shadcn — 4.18.0

CLI do shadcn/ui. Ele **não é uma biblioteca de componentes importada em tempo de execução**: copia o código-fonte dos componentes para dentro do projeto, em `components/ui/`, e instala as dependências deles (`radix-ui`, `class-variance-authority`, `lucide-react`...).

- **Tipo:** dependência de desenvolvimento
- **Documentação consultada:** Context7 `/shadcn-ui/ui`, `shadcn@4.18.0` (a versão exata)

## Onde o projeto usa

- **`components.json`**: configuração da CLI.
- **`components/ui/`**: `button`, `input`, `label`, `sheet`, `skeleton`, `sonner`, `textarea`. **Gerados pela CLI, não se editam à mão** (regra do `CLAUDE.md`).
- **`app/globals.css`**: `@import "shadcn/tailwind.css";` é a única parte do pacote consumida em runtime, como CSS base.
- **`lib/utils.ts`**: o helper `cn`, criado pelo `init`.

## Comandos

```bash
npx shadcn@latest add <componente>   # adiciona componente e dependências
npx shadcn@latest info               # mostra framework, versão do Tailwind, aliases e paths resolvidos
npx shadcn@latest docs <componente>  # links de documentação e exemplos
```

O `<componente>` pode ser um nome, uma URL ou um caminho local.

## `components.json` do projeto

```json
{
  "style": "radix-nova",
  "rsc": true,
  "tsx": true,
  "tailwind": {
    "config": "",
    "css": "app/globals.css",
    "baseColor": "neutral",
    "cssVariables": true
  },
  "iconLibrary": "lucide",
  "aliases": {
    "components": "@/components",
    "utils": "@/lib/utils",
    "ui": "@/components/ui",
    "lib": "@/lib",
    "hooks": "@/hooks"
  }
}
```

| Campo | Significado |
|---|---|
| `style` | Estilo visual; o prefixo `radix-` indica que a base dos primitivos é o Radix |
| `rsc` | Adiciona `"use client"` aos componentes que precisam |
| `tailwind.config` | **Vazio no Tailwind 4**, porque não há arquivo de config |
| `tailwind.css` | Onde ficam as variáveis CSS do tema, e onde a CLI escreve tokens novos |
| `tailwind.cssVariables` | `true` = tokens semânticos (`bg-primary`). **Não pode ser trocado depois do init** |
| `iconLibrary` | Define de onde os componentes importam ícones (`lucide-react`) |
| `aliases.*` | Para onde a CLI escreve e de onde os imports resolvem |

## Cuidados

- Antes de rodar `add`, confira se o componente não sobrescreve um arquivo já existente em `components/ui/`.
- `aliases.hooks` aponta para `@/hooks`, que não existe no projeto: os hooks vivem em `domain/*/hooks`. Se algum componente adicionado trouxer hook próprio, ele cairá em `hooks/` na raiz.
