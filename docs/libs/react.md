# react / react-dom — 19.2.8

Biblioteca de UI. O `react-dom` faz a renderização no browser e no servidor; o projeto não o importa diretamente, quem usa é o Next.

- **Tipo:** dependências de produção (versões travadas, sem `^`, alinhadas ao Next 16)
- **Documentação consultada:** Context7 `/websites/react_dev_reference` (react.dev). O Context7 **não tinha a 19.2.8 indexada** e serviu a documentação atual.

## Hooks usados no projeto

Contagem de ocorrências em `app/`, `domain/` e `components/`:

| Hook | Ocorrências | Papel no Calibre |
|---|---|---|
| `useCallback` | 50 | Estabilizar funções passadas como prop ou como dependência de outro hook |
| `useState` | 40 | Estado local (`loading`, `error`, dados, campos) |
| `useEffect` | 16 | Ler o `localStorage` da sessão, assinar o `IntersectionObserver` |
| `useRef` | 7 | Sentinela da rolagem infinita, timers do debounce |
| `useMemo` | 2 | Valor do contexto |
| `createContext` / `useContext` | 2 / 2 | `ApiContext`, a sessão |

> **`useId()` é proibido** para `id`/`name` de formulário (requisito AI-first: os ids precisam ser estáveis e previsíveis). Hoje ele só aparece em comentários que explicam essa regra.

## `useCallback(fn, dependencies)`

Guarda a mesma instância da função entre renders enquanto as dependências não mudam (a comparação é feita com `Object.is`).

```tsx
const createOptions = useCallback(() => ({ serverUrl, roomId }), [roomId]);

useEffect(() => {
  const connection = createConnection(createOptions());
  connection.connect();
  return () => connection.disconnect();
}, [createOptions]); // só roda de novo quando roomId muda
```

Este é exatamente o motivo da regra do projeto: sem `useCallback`, o `useInfiniteScroll` recebe uma função nova a cada render, reassina o `IntersectionObserver` e pode entrar em loop de paginação.

Restrições: só pode ser chamado no nível de topo do componente ou de um hook (nunca dentro de `if` ou laço), e a lista de dependências precisa ser escrita inline e ter tamanho fixo.

## `createContext` / `useContext`

```tsx
const ApiContext = createContext<ApiContextValue | null>(null);

// React 19: o próprio contexto funciona como provider (o <Ctx.Provider> continua válido)
<ApiContext value={value}>{children}</ApiContext>

const ctx = useContext(ApiContext);
```

Cuidados da documentação que valem para o `ApiContext`:

- O provider precisa estar **acima** de quem chama `useContext`. Um provider devolvido pelo próprio componente não conta.
- Todo consumidor re-renderiza quando o `value` muda (por `Object.is`), e `memo` não impede isso. Por isso o `value` deve ser memoizado (`useMemo`) e as funções `signIn`/`signOut` estabilizadas com `useCallback`.
- Se o mesmo módulo de contexto for carregado duas vezes (symlink, por exemplo), provider e consumidor deixam de se enxergar.

## Particularidade do projeto: `status: "loading"`

No primeiro render o contexto ainda não leu o `localStorage`: isso só acontece em um `useEffect`, depois da hidratação. Por isso a sessão tem três estados (`loading`, `authenticated`, `anonymous`), e o `RequireAuth` espera sair de `loading` antes de decidir. Tratar "sem sessão no primeiro render" como anônimo expulsaria o usuário logado a cada F5.
