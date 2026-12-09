# eslint — 9.39.5 / eslint-config-next — 16.3.1

Linter do projeto, com **flat config** (`eslint.config.mjs`) e os presets oficiais do Next.

- **Tipo:** dependências de desenvolvimento
- **Documentação consultada:**
  - `eslint`: Context7 `/eslint/eslint`. A 9.39.5 **não estava indexada**; veio a v9.39.3, a mais próxima da mesma linha.
  - `eslint-config-next`: Context7 `/vercel/next.js` (página de configuração do ESLint), docs da v16.3.6, que é a mesma linha 16.3.

## Configuração do projeto

```js
// eslint.config.mjs
import { defineConfig, globalIgnores } from "eslint/config";
import nextVitals from "eslint-config-next/core-web-vitals";
import nextTs from "eslint-config-next/typescript";

const eslintConfig = defineConfig([
  ...nextVitals,
  ...nextTs,
  globalIgnores([".next/**", "out/**", "build/**", "next-env.d.ts"]),
]);

export default eslintConfig;
```

É exatamente o arquivo que o `create-next-app --typescript` gera na linha 16.

## `defineConfig` e `globalIgnores` (de `eslint/config`)

- **`defineConfig([...])`** recebe um array de objetos de configuração (`files`, `languageOptions`, `plugins`, `rules`, `extends`) e dá autocompletar e checagem de tipo no editor.
- **`globalIgnores([...])`** ignora arquivos para **todas** as configurações. Os padrões são somados aos ignores padrão (`**/node_modules/`, `.git/`).

```js
export default defineConfig([globalIgnores([".config/*"])]);
```

> Um objeto com **só** `ignores` funciona como ignore global; um objeto com `ignores` junto de outras chaves vale só para aquele bloco. O `globalIgnores()` deixa essa intenção explícita.

## Presets do `eslint-config-next`

| Preset | Conteúdo |
|---|---|
| `eslint-config-next` | Base: regras do Next, do React e do React Hooks, para JS e TS |
| `eslint-config-next/core-web-vitals` | A base mais regras que afetam Core Web Vitals promovidas de *warning* para *error*. **Recomendado**, e é o que o projeto usa |
| `eslint-config-next/typescript` | Regras de TypeScript baseadas em `plugin:@typescript-eslint/recommended` |

As regras de **React Hooks** do preset são as que mais importam para o projeto: `exhaustive-deps` avisa quando falta dependência em `useCallback`/`useEffect`. Isso protege o `useInfiniteScroll` do loop de paginação descrito em [react.md](react.md).

## Uso

```bash
npm run lint    # roda `eslint` na raiz, usando eslint.config.mjs
```

No Next 16, o `next build` **não roda mais o lint**, e o comando `next lint` foi removido. O lint é um passo separado, pelo script acima. Fonte: `node_modules/next/dist/docs/`, porque o Context7 não trouxe esse trecho.
