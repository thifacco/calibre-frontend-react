# tw-animate-css — 1.4.0

Coleção de utilitários de animação para Tailwind 4, em CSS puro. Substitui o plugin `tailwindcss-animate`, que dependia do `tailwind.config.js` do Tailwind 3.

- **Tipo:** dependência de produção (a documentação sugere `-D`; aqui foi instalada pelo shadcn como dependência normal, e funciona igual)
- **Documentação consultada:** Context7 `/wombosvideo/tw-animate-css`, v1.4.0 (a versão exata)

## Onde o projeto usa

Não há import em TS: ele entra pelo CSS, na linha 2 do `app/globals.css`:

```css
@import "tailwindcss";
@import "tw-animate-css";
@import "shadcn/tailwind.css";
```

As classes aparecem nos componentes do shadcn, principalmente no `components/ui/sheet.tsx`:

```
data-open:animate-in  data-open:fade-in-0   data-[side=right]:data-open:slide-in-from-right-10
data-closed:animate-out data-closed:fade-out-0 data-[side=right]:data-closed:slide-out-to-right-10
```

## Utilitários principais

| Classe | Efeito |
|---|---|
| `animate-in` | **Obrigatória** para animação de entrada: ativa o keyframe `enter` |
| `animate-out` | **Obrigatória** para animação de saída: ativa o keyframe `exit` |
| `fade-in-*` / `fade-out-*` | Opacidade inicial e final |
| `zoom-in-*` / `zoom-out-*` | Escala |
| `slide-in-from-{top,bottom,left,right}-*` / `slide-out-to-*` | Translação em unidades de espaçamento (`-8` = 2rem) |
| `spin-in-*` / `spin-out-*` | Rotação |
| `duration-*`, `delay-*`, `ease-*` | Duração (padrão 150ms), atraso e curva |

```html
<div class="animate-in fade-in slide-in-from-top-8 duration-500">...</div>
```

Como funciona: `animate-out` aplica `animation: exit var(--tw-duration, 150ms) var(--tw-ease, ease)`, e as classes modificadoras só preenchem variáveis CSS (`--tw-exit-opacity`, `--tw-exit-translate-x`...). Por isso dá para compor várias.

## Relação com o bug aparente do `Sheet`

O Radix só desmonta o `Sheet` depois do `animationend` da animação `animate-out`. Em aba oculta o browser não roda animação CSS, então o evento nunca chega e o menu continua montado. Em aba visível tudo funciona (ver `CLAUDE.md` e [radix-ui.md](radix-ui.md)).
