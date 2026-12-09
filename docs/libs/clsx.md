# clsx — 2.1.1

Utilitário minúsculo para montar `className` condicionalmente.

- **Tipo:** dependência de produção
- **Documentação consultada:** Context7 `/lukeed/clsx`, v2.1.1 (a versão exata)

## Onde o projeto usa

Só em `lib/utils.ts`, dentro do helper `cn`, que é o que os componentes de fato chamam:

```ts
import { clsx, type ClassValue } from "clsx";
import { twMerge } from "tailwind-merge";

export function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs));
}
```

`clsx` normaliza as entradas em uma string, e `twMerge` resolve os conflitos de Tailwind. Em componente, use `cn`, não `clsx` direto.

## API: `clsx(...input): string`

Aceita qualquer número de argumentos de tipos misturados: string, objeto, array (aninhado) e booleano.

```js
clsx("foo", true && "bar", "baz");                 // 'foo bar baz'
clsx({ foo: true, bar: false, baz: isTrue() });    // 'foo baz'
clsx(["foo", 0, false, "bar"]);                    // 'foo bar'
clsx("foo", [1 && "bar", { baz: false }, ["hello", ["world"]]], "cya");
// 'foo bar hello world cya'
```

- **Todo valor falsy é descartado:** `false`, `""`, `null`, `undefined`, `0`, `NaN`. Booleanos sozinhos também.

```js
clsx(true, false, "", null, undefined, 0, NaN); // ''
```

- Importação nomeada (`import { clsx }`) ou default (`import clsx`): as duas funcionam.
- O tipo `ClassValue` descreve qualquer entrada aceita e é o que o `cn` usa na assinatura.
