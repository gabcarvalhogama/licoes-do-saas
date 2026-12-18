# Relógio atrasado no computador do usuário faz o token vencido continuar indo, e o 401 vira a tela errada

> **Em uma frase:** renove a sessão e repita o pedido quando a API devolver 401, e nunca trate "falhou ao carregar" como "não existe".

**Plataforma:** Supabase Auth (supabase-js) · **Impacto:** uma usuária via de vez em quando "sua conta não está vinculada a uma empresa" e achava que tinha perdido o acesso · **Visto em:** dez/2026

## O sintoma

Uma usuária relatava, de forma intermitente, a tela:

```
Acesso indisponível: sua conta não está vinculada a uma empresa
```

O vínculo dela no banco estava certo. Com os outros usuários da mesma empresa, nada acontecia. Nos logs do gateway (Kong) havia uma sequência de `401` vindos do IP dela.

## A causa

São dois bugs juntos.

1. O cliente de auth decide se o access token venceu olhando o relógio do navegador. O relógio do computador dela estava atrasado. O cliente achava que o token ainda valia, não renovava e mandava um token já vencido. O servidor respondia 401.
2. O código que carregava a empresa do usuário tratava qualquer erro como "não tem empresa" e mostrava a tela de acesso indisponível.

## Como resolver

**Renovar no 401.** Passe ao cliente do Supabase um `fetch` que, ao receber 401, renova a sessão e repete o pedido uma vez. Esboço:

```ts
const fetchQueRenova: typeof fetch = async (input, init) => {
  const resposta = await fetch(input, init);
  const url = typeof input === 'string' ? input : input instanceof URL ? input.href : input.url;
  if (resposta.status !== 401 || url.includes('/auth/v1/')) return resposta;

  const { data, error } = await supabase.auth.refreshSession();
  if (error || !data.session) return resposta;

  const headers = new Headers(init?.headers);
  headers.set('Authorization', `Bearer ${data.session.access_token}`);
  return fetch(input, { ...init, headers });
};

export const supabase = createClient(URL, CHAVE_PUBLICA, { global: { fetch: fetchQueRenova } });
```

**Separar erro de vazio.** No carregamento da empresa, três estados: carregou, não tem empresa, falhou. Falha mostra "Tentar de novo", nunca "sem acesso".

## Como evitar desde o início

- Todo app com sessão precisa de um caminho para o 401: renovar e repetir uma vez; se falhar de novo, mandar para o login.
- Estado de erro é diferente de estado vazio. A tela "você não tem X" só aparece quando a consulta deu certo e voltou vazia.
- Quando funciona para todo mundo menos para uma pessoa, conte os 401 dela no log do gateway antes de mexer em permissão. E lembre que esse log costuma estar em UTC.
