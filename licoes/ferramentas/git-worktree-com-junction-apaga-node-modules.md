# No Windows, `git worktree remove --force` entra na junction e apaga o `node_modules` original

> **Em uma frase:** apague a junction antes de remover o worktree.

**Plataforma:** Git no Windows · **Impacto:** o `node_modules` do projeto principal foi apagado no meio de um deploy · **Visto em:** dez/2026

## O sintoma

Para fazer deploy só do que estava commitado, com alterações em andamento no projeto, foi criado um `git worktree`. Para não instalar tudo de novo, o `node_modules` do worktree era uma junction apontando para o do projeto principal. Ao terminar, `git worktree remove --force` apagou o `node_modules` do projeto principal.

## A causa

O Git no Windows tratou a junction como uma pasta comum: entrou nela e apagou o conteúdo, que era o do projeto original.

## Como resolver

Remova o link primeiro e o worktree depois:

```powershell
cmd /c rmdir C:\caminho\do\worktree\node_modules   # apaga só o link
git worktree remove C:\caminho\do\worktree
```

Para criar a junction, use o PowerShell:

```powershell
New-Item -ItemType Junction -Path .\worktree\node_modules -Target .\node_modules
```

O `mklink /J` chamado pelo Git Bash falha por causa da conversão de caminhos.

Se já apagou: `npm ci` no projeto principal.

## Como evitar desde o início

- Para deploy do que está commitado, um clone raso numa pasta temporária, com instalação própria, é mais seguro que worktree com link.
