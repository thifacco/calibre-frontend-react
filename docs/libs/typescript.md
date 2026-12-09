# typescript — 5.9.3 (+ @types/node, @types/react, @types/react-dom)

Tipagem estática. No projeto, o TypeScript **só verifica tipos**: quem transpila é o compilador do Next (SWC/Turbopack).

- **Tipo:** dependências de desenvolvimento
- **Documentação consultada:** Context7 `/microsoft/typescript-website`. A 5.9.3 **não estava indexada** e veio a documentação atual.

| Pacote | Versão | Papel |
|---|---|---|
| `typescript` | 5.9.3 | Compilador e verificador (`tsc`) |
| `@types/node` | 20.19.43 | Tipos do Node (`process.env` no `next.config.ts`) |
| `@types/react` | 19.2.18 | Tipos do React 19 |
| `@types/react-dom` | 19.2.4 | Tipos do React DOM 19 |

> Os `@types/*` são só declarações de tipo (DefinitelyTyped) e não têm documentação própria no Context7. Eles seguem a versão maior do pacote que tipam.
>
> `@types/node` está na linha 20, enquanto o projeto exige Node 22+. Na prática não quebra nada (só `process.env` é usado), mas alinhar para `^22` evitaria esconder APIs novas do Node.

## Configuração relevante (`tsconfig.json`)

```jsonc
{
  "compilerOptions": {
    "strict": true,
    "noEmit": true,
    "paths": { "@/*": ["./*"] }
  }
}
```

### `noEmit`

Não gera JS, source map nem declarações. Deixa a conversão para outra ferramenta (aqui, o Next), e o TypeScript fica como verificador de tipos e integração com o editor. É o que o script `npm run typecheck` (`tsc --noEmit`) faz.

### `strict`

Liga a família de verificações estritas: `strictNullChecks`, `noImplicitAny`, `noImplicitThis`, `alwaysStrict` e as que versões futuras acrescentarem. Por isso, atualizar o TypeScript pode revelar erros novos. Cada flag pode ser desligada individualmente, mas o projeto não desliga nenhuma.

### `paths`

`@/*` → raiz do projeto. É o que permite `import { cn } from "@/lib/utils"`. **O `paths` não reescreve os imports na saída**: ele só informa ao TypeScript que outra ferramenta faz o mapeamento em runtime (aqui, o Next lê o `tsconfig`).

## Particularidade do Next 16

Os tipos de rota são gerados pelo Next. O `app/layout.tsx` usa `LayoutProps<"/">` sem importar nada: é um tipo global gerado. O arquivo `next-env.d.ts` também é gerado e não deve ser editado.
