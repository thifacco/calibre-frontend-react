# tailwind-merge — 3.6.0

Junta strings de classes Tailwind resolvendo conflitos: a última classe de um mesmo grupo vence.

- **Tipo:** dependência de produção
- **Documentação consultada:** Context7 `/dcastil/tailwind-merge`, v3.6.0 (a versão exata)
- **Compatibilidade:** a linha 3.x é a que suporta Tailwind 4, que é o que o projeto usa

## Onde o projeto usa

Só em `lib/utils.ts`, no helper `cn` (ver [clsx.md](clsx.md)):

```ts
export function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs));
}
```

Isso é o padrão recomendado pela própria documentação para fazer o `twMerge` aceitar os mesmos tipos de argumento do `clsx`: envolver o `twMerge` em outra função que normaliza a entrada.

## Por que importa

Sem ele, `cn("px-2", "px-4")` geraria `"px-2 px-4"`, e quem vence é a ordem no CSS gerado, não a ordem na string. Com ele:

```ts
twMerge("px-2 py-1 bg-red-500", "p-3 bg-blue-500"); // 'p-3 bg-blue-500'
```

É isso que permite a um componente do shadcn receber `className` e sobrescrever a classe da variante do `cva`.

## API

| Função | Uso |
|---|---|
| `twMerge(...classLists)` | Junta e resolve conflitos |
| `twJoin(...classLists)` | Só junta, sem resolver conflitos; é um subconjunto do `clsx` sem suporte a objetos, menor e mais rápido |
| `extendTailwindMerge(config)` | Ensina grupos de classes customizados |

## Limitação a conhecer

Classes customizadas cujo nome parece utilitário do Tailwind podem ser interpretadas como conflito e removidas:

```ts
// ✅ use prefixos que não colidam
twMerge("text-lg typography-custom"); // 'text-lg typography-custom'

// ✅ ou mantenha a parte customizada fora do merge
<Component className={twJoin(twMerge("text-lg", props.className), "text-custom")} />
```

No Calibre, as cores vêm de tokens declarados no `@theme inline` do `globals.css` (`bg-primary`, `text-muted-foreground`). Eles seguem o padrão de nome do Tailwind e são resolvidos corretamente.
