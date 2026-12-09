# radix-ui — 1.6.7

Primitivos React sem estilo e acessíveis (foco, teclado, ARIA). É o pacote **unificado** `radix-ui`, que exporta todos os primitivos de um ponto só, em vez dos antigos `@radix-ui/react-*` separados.

- **Tipo:** dependência de produção
- **Documentação consultada:** Context7 `/websites/radix-ui_primitives` (radix-ui.com/primitives)
- **Quem importa:** só os componentes gerados pelo shadcn em `components/ui/`. O código de `/domain` não importa `radix-ui` direto.

## Onde o projeto usa

| Primitivo | Arquivo | Vira |
|---|---|---|
| `Dialog` | `components/ui/sheet.tsx` | `Sheet`, a gaveta do `MainNavSheet` |
| `Label` | `components/ui/label.tsx` | `Label` dos formulários |
| `Slot` | `components/ui/button.tsx` | Suporte a `asChild` no `Button` |

```ts
import { Dialog as SheetPrimitive } from "radix-ui";
import { Label as LabelPrimitive } from "radix-ui";
import { Slot } from "radix-ui";
```

## Dialog (base do `Sheet`)

Anatomia:

```tsx
<Dialog.Root>
  <Dialog.Trigger />
  <Dialog.Portal>
    <Dialog.Overlay />
    <Dialog.Content>
      <Dialog.Title />
      <Dialog.Description />
      <Dialog.Close />
    </Dialog.Content>
  </Dialog.Portal>
</Dialog.Root>
```

- `Dialog.Portal` renderiza overlay e conteúdo em `document.body`. As props são `container` e `forceMount`.
- `Dialog.Title` é o nome acessível anunciado ao abrir. Pode ficar visualmente oculto, mas precisa existir.
- `Dialog.Close` fecha o diálogo e aceita `asChild`.
- Teclado: `Esc` fecha e devolve o foco ao `Trigger`; `Tab`/`Shift+Tab` circulam dentro do conteúdo.

> **Comportamento conhecido no projeto:** o Radix espera o evento `animationend` para desmontar o conteúdo. Em aba oculta (`document.hidden === true`, como na pane de browser embutida) a animação CSS não roda, e o `Sheet` fica com `data-state="closed"` mas montado. Não é bug: em aba visível ele desmonta normalmente. Ver `CLAUDE.md`.

## Label

`Label.Root` é baseado no `<label>` nativo: associa ao controle via `htmlFor` ou envolvendo o controle, e impede a seleção de texto no duplo clique. Para controles próprios funcionarem com ele, a base tem que ser elemento nativo (`button`, `input`), o que coincide com a regra AI-first do projeto (`<label for>` real).

## Slot e `asChild`

`Slot.Root` funde as próprias props no filho imediato. É assim que o `Button` aceita `asChild`:

```tsx
function Button({ asChild, ...props }) {
  const Comp = asChild ? Slot.Root : "button";
  return <Comp {...props} />;
}

// uso: botão estilizado que na verdade é um <Link>
<Button asChild><Link href="/dashboard">Minha coleção</Link></Button>
```

- Handlers `on*` são combinados, e o do **filho tem precedência**. Se um deles depende de `event.defaultPrevented`, a ordem importa.
- Com vários filhos, use `Slot.Slottable` para indicar qual recebe as props.
