---
name: speckit-commits
description: Cria commits Conventional Commits de uma linha (máx. 70 caracteres) em projetos Spec Kit, um docs para os artefatos da spec (spec.md, plan.md, tasks.md e demais) e um para cada user story do spec.md, mostrando os arquivos e a mensagem e pedindo permissão do usuário (que pode ajustar a mensagem) antes de cada commit, sem commitar na main e sem executar nenhuma outra ação git. Use quando o usuário pedir para commitar, versionar ou registrar o progresso em um projeto com specs/*/spec.md, .specify/ ou comandos /speckit.*.
---

# Commits por User Story (Spec Kit)

## Restrições

Esta skill **apenas cria commits**. Nada além disso.

Comandos git permitidos:

- Leitura: `git status`, `git diff`, `git log`, `git show`, `git branch --show-current`
- Escrita: `git add <arquivos>` e `git commit -m "<mensagem>"`

Proibido, mesmo que pareça útil:

- Criar, trocar, renomear ou apagar branches (`git branch <nome>`, `checkout`, `switch`)
- `merge`, `rebase`, `cherry-pick`, `reset`, `revert`, `stash`, `tag`, `push`, `pull`, `fetch`
- Reescrever commits (`commit --amend`, `--fixup`, `--no-verify`)
- Abrir ou alterar pull requests e issues (`gh`, MCPs de git hosting)
- Editar arquivos do projeto, incluindo os artefatos em `specs/`

Se a tarefa exigir alguma dessas ações, pare e diga ao usuário o que ele precisa fazer.

### Nunca commitar na main

Antes de qualquer `git add`, rode `git branch --show-current`:

- Se o resultado for `main` ou `master`, **pare**. Não faça stage nem commit e peça ao usuário que mude para a branch da feature por conta própria
- Se o resultado for vazio (HEAD destacado), pare e avise o usuário

Repita a checagem imediatamente antes de cada `git commit`.

### Nunca commitar sem permissão

Todo commit, inclusive os `docs`, precisa de uma aprovação explícita do usuário dada para **aquele** commit, seguindo a seção "Sequência de cada commit". Uma aprovação não vale para os commits seguintes, e um pedido genérico como "commita tudo" não dispensa a confirmação.

## Regras da mensagem

Toda mensagem de commit DEVE:

- Seguir o formato `<type>[(scope)]: <descrição>`
- Ter **no máximo 70 caracteres** no total
- Ser **uma única linha**: sem corpo, sem parágrafos, sem footers
- Estar em inglês, no imperativo, com a descrição começando em minúscula e sem ponto final

Types permitidos: `feat`, `fix`, `docs`, `style`, `refactor`, `perf`, `test`, `build`, `ci`, `chore`, `revert`.

Exemplos válidos:

```
feat: allow provided config object to extend other configs
docs: correct spelling of CHANGELOG
feat(auth): add login with email and password
```

Inválidos:

```
feat: Add login.                         # maiúscula e ponto final
feat: implement the complete user authentication flow with jwt tokens and refresh  # > 70
Added login                              # sem type
```

Sempre commitar com um único `-m`. Nunca usar `-m` múltiplos, editor, `BREAKING CHANGE:` ou `Co-authored-by:`.

```bash
git commit -m "feat(auth): add login with email and password"
```

## Artefatos da spec

Os comandos do Spec Kit geram arquivos em `specs/<###-feature-name>/`:

| Comando | Arquivos |
|---------|----------|
| `/speckit.specify`, `/speckit.clarify` | `spec.md` |
| `/speckit.plan` | `plan.md`, `research.md`, `data-model.md`, `quickstart.md`, `contracts/` |
| `/speckit.tasks` | `tasks.md` |
| `/speckit.checklist` | `checklists/` |

**Todo** arquivo novo ou alterado dentro de `specs/<feature>/` é um artefato da spec, inclusive arquivos não listados acima. O `.specify/feature.json` (gerado pelo `/speckit.specify` para apontar a feature ativa) também é tratado como artefato. Artefatos nunca entram em commits de story; eles vão sempre juntos em commits `docs` (passos 6 e 8 do workflow).

## Estrutura do spec.md

O `spec.md` é a fonte das user stories. Elas ficam na seção `## User Scenarios & Testing`:

```markdown
### User Story 1 - Login com email (Priority: P1)

O usuário acessa a aplicação informando email e senha.

**Independent Test**: ...

**Acceptance Scenarios**:

1. **Given** um usuário cadastrado, **When** informa email e senha válidos, **Then** acessa o painel
```

- Cada `### User Story N - <título> (Priority: Px)` gera **um commit**
- A descrição, o Independent Test e os Acceptance Scenarios indicam quais alterações pertencem à story
- `### Edge Cases` e `## Requirements` (FR-xxx) ajudam a classificar arquivos, mas não geram commits próprios

## Quando usar

O ideal é rodar a skill **logo após implementar cada user story**, para que cada commit contenha exatamente uma story e compile sozinho.

Se as alterações pendentes cobrirem mais de uma story, avise o usuário antes de commitar: arquivos compartilhados entre stories serão movidos para stories posteriores pela regra de dependência (passo 5), e algumas stories podem ficar com poucos arquivos ou sem commit. Recomende commitar por story nas próximas vezes.

## Workflow

```
Progresso:
- [ ] 1. Checar a branch atual (não pode ser main)
- [ ] 2. Localizar o spec.md da feature
- [ ] 3. Listar as user stories
- [ ] 4. Agrupar as alterações pendentes por user story
- [ ] 5. Aplicar a regra de dependência
- [ ] 6. Commitar os artefatos da spec, se ainda não estiverem no histórico
- [ ] 7. Commitar cada story, em ordem
- [ ] 8. Commitar as alterações nos artefatos, somente se a implementação estiver concluída
- [ ] 9. Verificar o histórico
```

Cada commit dos passos 6, 7 e 8 segue a "Sequência de cada commit": mostrar arquivos e mensagem, pedir permissão e só então fazer stage e commit.

**1. Checar a branch**: siga a seção "Nunca commitar na main".

**2. Localizar o spec.md**: a branch atual (ex.: `001-user-auth`) aponta para `specs/001-user-auth/spec.md`; o campo `**Feature Branch**` do spec confirma. Se a branch não indicar a feature, pergunte ao usuário qual spec usar.

**3. Listar as user stories**: registre número, título, prioridade e o comportamento descrito em cada `### User Story`.

**4. Agrupar as alterações**: rode `git status --porcelain --untracked-files=all` e `git diff` (e `git log --oneline` para ver quais stories já têm commit). Leia o conteúdo de cada arquivo alterado e associe-o à user story cujo comportamento ele implementa ou testa.

- Arquivos em `specs/<feature>/` e o `.specify/feature.json` são artefatos da spec e ficam fora dos grupos de story
- Arquivos compartilhados (models, configs, migrations, dependências) começam na primeira story, em ordem de número, que depende deles
- Arquivos sem relação com nenhuma story nem com a spec **não são commitados**; liste-os para o usuário no final
- Se a associação estiver ambígua, mostre o agrupamento proposto e peça confirmação antes de commitar

**5. Aplicar a regra de dependência**: nenhum commit pode importar um arquivo local que ainda não foi commitado.

- Para cada story, em ordem, leia os imports locais (`./`, `../`, aliases como `@/`) dos arquivos dela
- Se um arquivo importa algo que pertence a uma story **posterior**, mova o arquivo para essa story posterior (a que completa suas dependências)
- Repita para quem importa o arquivo movido (ex.: `App.tsx` importa `LoginForm.tsx`, que foi movido; `App.tsx` também é movido)
- Stories que ficarem sem arquivos são puladas; informe isso ao usuário

Exemplo: `LoginForm.tsx` (US1) importa `validation.ts` (US2) e `PasswordInput.tsx` (US3). Resultado: `LoginForm.tsx` e `App.tsx` vão para o commit da US3; a US1 fica só com `services/auth.ts`.

**6. Commitar os artefatos da spec**: rode `git log --oneline -- specs/<feature>/`. Se não houver nenhum commit, a spec ainda não foi versionada: commite **todos** os arquivos pendentes de `specs/<feature>/` (spec, plan, tasks e demais) e o `.specify/feature.json`, se estiver pendente, em um único commit, antes das stories, seguindo a "Sequência de cada commit".

```bash
git add specs/001-login-screen/ .specify/feature.json
git commit -m "docs: add login screen specification"
```

Se a pasta já tiver commits, pule este passo; as alterações pendentes nela são tratadas no passo 8.

**7. Commitar cada story**, em ordem de número, seguindo a "Sequência de cada commit" para cada uma. Stories sem alterações pendentes são puladas.

**8. Commitar alterações nos artefatos**: se a spec já estava versionada e algum arquivo de `specs/<feature>/` foi criado ou alterado durante a implementação (ex.: tasks marcadas `[X]` no `tasks.md`, ajustes no `plan.md`, um `/speckit.clarify` que mudou o `spec.md`), faça **um único** commit `docs: update` **somente quando a implementação de todas as stories estiver concluída**:

- Com `tasks.md`: a implementação está concluída quando **todas** as tasks estão marcadas `[X]` (incluindo Polish)
- Sem `tasks.md`: considere concluída quando todas as user stories do `spec.md` tiverem commit; se houver dúvida, pergunte ao usuário

Enquanto a implementação não estiver concluída, **não commite** os artefatos: deixe-os pendentes e informe ao usuário que eles entrarão no commit `docs: update` ao final. Quando estiver concluída, commite todos juntos, com o `.specify/feature.json` se estiver pendente, depois das stories, seguindo a "Sequência de cada commit":

```bash
git add specs/001-login-screen/ .specify/feature.json
git commit -m "docs: update login screen specification"
```

**9. Verificar**: `git log --oneline -n <qtd>` para confirmar que cada mensagem tem uma linha e até 70 caracteres. Rode `git status` e informe ao usuário o que ficou sem commit, incluindo commits pulados ou cancelados por ele.

## Sequência de cada commit

O stage só acontece **depois** da permissão. Assim, uma recusa não deixa nada no stage (a skill não pode usar `reset` nem `restore` para desfazer um `git add`).

1. Montar a proposta: a lista de arquivos do commit e a mensagem, já validada (seção "Validação da mensagem")
2. Mostrar a proposta e pedir permissão (abaixo)
3. Checar a branch novamente (o usuário pode tê-la trocado enquanto respondia)
4. `git add <arquivos aprovados>` (sempre por caminho; nunca `git add .` ou `git add -A`)
5. `git diff --cached --name-status` e conferir que o stage contém **exatamente** os arquivos aprovados. Se houver diferença (ex.: arquivos que o usuário já tinha no stage), pare sem commitar e mostre a diferença ao usuário
6. `git commit -m "<mensagem aprovada>"`

### Mostrar a proposta

Mostre no chat, antes de perguntar, qual commit é, os arquivos com o status do `git status --porcelain` (`A` novo, `M` alterado, `D` removido, `R` renomeado) e a mensagem com a contagem de caracteres:

```
Commit 2 de 4: User Story 1 - Editar nome (P1)

Arquivos:
  A  src/components/ProfileForm.tsx
  M  src/App.tsx

Mensagem (45/70):
  feat(profile): allow users to edit their name
```

### Pedir permissão

Use a ferramenta de perguntas de múltipla escolha (ex.: `AskQuestion`) quando ela estiver disponível; senão, pergunte no chat e **espere a resposta**. Repita na pergunta o número do commit e a mensagem, para que ela faça sentido sozinha. Opções:

| Opção | O que fazer |
|-------|-------------|
| Commitar com esta mensagem | Seguir para o passo 3 da sequência |
| Ajustar a mensagem | Pedir a nova mensagem ao usuário |
| Pular este commit | Não fazer stage nem commit; seguir para o próximo |
| Cancelar os commits restantes | Não fazer mais nenhum commit; ir para o passo 9 do workflow |

Se o usuário escrever uma mensagem no campo livre (ex.: "Other") em vez de escolher uma opção, trate o texto como a mensagem ajustada. Qualquer resposta que não seja uma aprovação clara conta como "não": não commite e pergunte de novo.

**Mensagem ajustada**: valide-a com as mesmas regras (seção "Validação da mensagem"). Se for inválida, diga qual regra ela quebra, sugira uma versão corrigida e pergunte de novo. Se for válida, mostre a proposta outra vez com a nova mensagem e peça permissão novamente; só commite após uma aprovação explícita da versão final. Nunca commite uma mensagem fora das regras, mesmo a pedido do usuário.

**Commit pulado**: os arquivos dele ficam pendentes. Antes do próximo commit, reaplique a regra de dependência (passo 5 do workflow): arquivos de stories seguintes que importam, direta ou indiretamente, um arquivo pulado também ficam fora, e a proposta do próximo commit já deve vir sem eles. Informe isso ao usuário.

## Escolha do type e da mensagem

- `feat` para stories que adicionam comportamento (o caso mais comum)
- `fix` se a story corrige um comportamento existente
- `test` se as alterações da story forem apenas testes
- `docs` para os commits dos artefatos da spec: `docs: add <feature> specification` antes das stories e `docs: update <feature> specification` ao final da implementação

Derive a descrição do **título e do objetivo da user story** (traduzidos para inglês e resumidos), não dos nomes de arquivos. O scope é opcional; use-o quando houver um módulo claro (ex.: `auth`, `cart`).

| User story no spec.md | Commit |
|-----------------------|--------|
| User Story 1 - Login com email (P1) | `feat(auth): add login with email and password` |
| User Story 2 - Recuperar senha (P2) | `feat(auth): allow users to reset forgotten password` |
| User Story 3 - Histórico de pedidos (P3) | `feat(orders): list order history for logged user` |

## Validação da mensagem

Antes de cada commit, valide a mensagem com esta regex e o limite de tamanho:

```
^(feat|fix|docs|style|refactor|perf|test|build|ci|chore|revert)(\([a-z0-9-]+\))?!?: [^A-Z\s].*[^.]$
```

```powershell
$msg = "feat(auth): add login with email and password"
($msg.Length -le 70) -and ($msg -cmatch '^(feat|fix|docs|style|refactor|perf|test|build|ci|chore|revert)(\([a-z0-9-]+\))?!?: [^A-Z\s].*[^.]$')
```

Se a mensagem passar de 70 caracteres, encurte a descrição (remova artigos, detalhes e o scope) em vez de quebrar em várias linhas.
