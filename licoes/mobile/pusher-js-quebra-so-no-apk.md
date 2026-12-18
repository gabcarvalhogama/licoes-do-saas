# `pusher-js` no React Native: o import default funciona na web e quebra só no APK

> **Em uma frase:** importe com `import * as` e use o `.Pusher` quando o default não for uma função; e tenha um ErrorBoundary na raiz do app.

**Plataforma:** React Native e Expo (Hermes), pusher-js · **Impacto:** o app Android abria em tela branca, em produção · **Visto em:** dez/2026

## O sintoma

O app Android abria, chegava à tela inicial e ficava branco. A versão web, gerada do mesmo código, funcionava, e os testes automatizados (Playwright, rodando na build web) passavam. No log do Android:

```
Object cannot be used as a constructor
```

## A causa

O pacote `pusher-js` tem um build para cada plataforma. Na web, o export default é a classe. No build de React Native (`dist/react-native`), o arquivo faz `module.exports.Pusher = Classe`. Com isso, `import Pusher from 'pusher-js'` recebe um objeto, e `new Pusher(...)` quebra.

O teste pela web não pega, porque a web carrega outro arquivo do pacote.

## Como resolver

```ts
import * as PusherModule from 'pusher-js';

const modulo = PusherModule as any;
const PusherClass = typeof modulo.default === 'function' ? modulo.default : modulo.Pusher;

const pusher = new PusherClass(CHAVE, { cluster: CLUSTER });
```

## A segunda lição: tela branca é falta de ErrorBoundary

Erro de render sem tratamento no APK vira tela branca: o usuário não vê mensagem e você não recebe rastro nenhum. Com Expo Router, exporte um `ErrorBoundary` no `_layout` raiz e mande o erro para o seu servidor (ou para o Sentry).

```tsx
// app/_layout.tsx
export function ErrorBoundary({ error, retry }: { error: Error; retry: () => Promise<void> }) {
  useEffect(() => {
    reportarErro(error);
  }, [error]);

  return <TelaDeErro mensagem="Algo deu errado." aoTentarDeNovo={retry} />;
}
```

## Como evitar desde o início

- Teste no aparelho, com build de release, toda vez que mexer em biblioteca que tem build por plataforma: tempo real, mapas, armazenamento, câmera.
- ErrorBoundary com envio de erro entra no primeiro commit de qualquer app.
