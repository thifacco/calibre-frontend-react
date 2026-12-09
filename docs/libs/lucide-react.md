# lucide-react — 1.32.0

Biblioteca de ícones SVG como componentes React. É a `iconLibrary` configurada no `components.json` do shadcn.

- **Tipo:** dependência de produção
- **Documentação consultada:** Context7 `/lucide-icons/lucide`. A 1.32.0 **não estava indexada**; veio a 1.38.0, a mais próxima da mesma linha.

## Ícones usados no projeto

| Ícone | Arquivo | Função |
|---|---|---|
| `HeartIcon`, `RepeatIcon`, `CircleHelpIcon` | `domain/collection-item/components/ReactionBar.tsx` | Botões de reação |
| `MessageCircleIcon` | `domain/collection-item/components/ItemActions.tsx` | Comentário |
| `ChevronDownIcon` | `domain/collection-item/components/CollectionItemRow.tsx` | Indicador do `<details>` |
| `SearchIcon` | `domain/feed/components/FeedSearch.tsx` | Campo de busca |
| `MenuIcon`, `XIcon`, `LogOutIcon` | `domain/shared/components/MainNavSheet.tsx` | Menu e saída |
| `XIcon` | `components/ui/sheet.tsx` | Fechar o `Sheet` |
| `CircleCheckIcon`, `InfoIcon`, `TriangleAlertIcon`, `OctagonXIcon`, `Loader2Icon` | `components/ui/sonner.tsx` | Ícones de toast (o arquivo não é usado hoje) |

O projeto usa a forma com sufixo `Icon` (`HeartIcon`), que é um alias equivalente a `Heart`.

## Props

```ts
interface LucideProps {
  size?: number | string;      // padrão 24
  color?: string;              // padrão currentColor
  strokeWidth?: number;        // padrão 2
  absoluteStrokeWidth?: boolean;
  [key: string]: any;          // qualquer outro atributo SVG
}
```

No projeto o tamanho costuma vir do Tailwind (`size-4`). O `Button` do shadcn aplica `[&_svg:not([class*='size-'])]:size-4` a todo ícone que não declara tamanho.

## Acessibilidade

- Por padrão o ícone sai com `aria-hidden="true"`: é decorativo e os leitores de tela o ignoram.
- Passar `aria-label` **no ícone** remove o `aria-hidden` e o expõe como imagem com nome.

Regra do projeto (AI-first): **todo botão que é só ícone leva `aria-label` no `<button>`**, não no SVG. O ícone continua decorativo, e o nome acessível fica no elemento interativo, que é o que o Claude in Chrome e os leitores de tela procuram.

```tsx
// como está em domain/shared/components/MainNavSheet.tsx
<button type="button" aria-label="Abrir menu" data-testid="botao-menu">
  <MenuIcon />
</button>
```
