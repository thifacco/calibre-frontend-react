# sonner — 2.0.8

Biblioteca de notificações toast para React.

- **Tipo:** dependência de produção
- **Documentação consultada:** Context7 `/emilkowalski/sonner`, v2.0.8 (a versão exata)

## Situação no projeto: instalado, mas sem uso

O shadcn gerou o `components/ui/sonner.tsx` (um wrapper do `Toaster` com ícones do Lucide e tema via `next-themes`), mas **nenhum arquivo monta `<Toaster />` nem chama `toast()`**. Hoje o feedback de erro e sucesso vive em alertas e mensagens de campo dentro dos próprios formulários.

As saídas possíveis são duas: passar a usar toasts, conforme abaixo, ou remover `sonner`, `next-themes` e `components/ui/sonner.tsx`.

## Como se usa

1. Monte `<Toaster />` **uma vez**, perto da raiz. É ali que todos os toasts aparecem.
2. Chame `toast()` de qualquer lugar.

```tsx
import { Toaster, toast } from "sonner";

function App() {
  return (
    <div>
      <Toaster />
      <button onClick={() => toast("My first toast")}>Give me a toast</button>
    </div>
  );
}
```

As variantes mais comuns são `toast.success()`, `toast.error()`, `toast.info()`, `toast.warning()`, `toast.loading()` e `toast.promise(promise, { loading, success, error })`.

## Se for adotar no Calibre

- Monte o `Toaster` do wrapper (`@/components/ui/sonner`), não o do pacote, para herdar ícones e tokens de cor.
- O wrapper chama `useTheme()` do `next-themes`. Sem `ThemeProvider` o hook devolve o tema padrão; como o produto é de tema único escuro, dá para fixar `theme="dark"` no `Toaster` (ver [next-themes.md](next-themes.md)).
- Respeite o fluxo **componente → hook → service**: quem decide disparar o toast é o hook ou o componente ao reagir ao resultado, nunca o service, que não importa React.
- Toast não substitui erro de campo: o 409 de e-mail duplicado continua no campo `email`, porque o leitor de tela e o agente precisam achar o erro junto do campo.
