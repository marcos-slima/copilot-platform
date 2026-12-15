# Guia rápido de Git e GitHub para IIC, Copilot Platform e FISC

[Voltar ao tutorial](IIC_Git_GitHub_DevOps_Tutorial_Completo.md) · [Laboratório](IIC_GitHub_Lab.md) · [Matriz completa de erros](IIC_Git_GitHub_DevOps_Tutorial_Completo.md#9-diagnóstico-de-erros)

## Comandos

Execute na **raiz do clone**, exceto `clone`, que roda na pasta de projetos. Os exemplos que escrevem usam o laboratório. A base é `master` no IIC e no laboratório, e `main` na Copilot Platform e no FISC. Confira o remoto e a base antes de aplicar em outro projeto. **Consulta** só lê. **Local** muda arquivos ou referências do clone. **Remoto** altera referências compartilhadas. ⚠ indica possível perda ou reescrita.

| Comando | Efeito e verificação |
| --- | --- |
| `git clone "https://github.com/SEU_USUARIO/iic-github-lab.git"` | Local, cria pasta, baixa histórico e configura `origin`. Substitua `SEU_USUARIO` pelo dono do laboratório. Entre em `iic-github-lab` e use `git remote -v`. |
| `git status --short --branch` | Consulta a branch e alterações. Na saída curta, primeira coluna é staging, segunda é diretório de trabalho; `??` indica untracked. |
| `git switch master` | Local, muda branch de trabalho. Confirme com `git branch --show-current`. Se alterações impedirem a troca, preserve-as. |
| `git switch -c fix/improve-diagnosis-message` | Local, cria e seleciona branch a partir do commit atual. Confira a origem com `git log -1 --oneline` e o nome com `git branch --show-current`. |
| `git branch -a` | Consulta as branches locais e referências remotas conhecidas. `git fetch --prune origin` atualiza essa visão. |
| `git add diagnosis.py test_diagnosis.py` | Local, prepara o conteúdo atual desses arquivos. Use `git diff --cached`. Edições posteriores exigem novo `add`. |
| `git commit -m "fix: melhora mensagem de diagnóstico"` | Local, grava o conteúdo preparado e avança a branch. Use `git show --stat HEAD`. |
| `git fetch --prune origin` | Local, busca objetos e atualiza referências de acompanhamento, removendo as obsoletas desse remoto. Confira `git branch -r`. |
| `git pull --ff-only origin master` | Local, busca e avança **a branch atual** se for possível avançar sem divergência. Use em `master`; confira `git status -sb` e `git log -1 --oneline`. |
| `git push -u origin fix/improve-diagnosis-message` | Remoto, publica a branch e configura upstream. Confira com `git branch -vv` e a aba **Branches**. |
| `git log --graph --oneline --decorate --all -12` | Consulta o histórico recente e as referências conhecidas pelo clone. Use após fetch para visão atualizada. |
| `git diff -- diagnosis.py` / `git diff --cached` | Consulta, primeiro mostra edições fora do staging; segundo compara staging com HEAD. Para ver ambos em conjunto em arquivos rastreados, use `git diff HEAD`. |
| `git merge origin/master` | Local, integra a base conhecida à branch atual. Use na feature com estado limpo. Confira com `git status` e o log. Pode gerar conflito. |
| `git restore --staged -- diagnosis.py` | Local, retira arquivo do staging mantendo a edição no diretório de trabalho. Confira com `git status`. |
| `git restore -- diagnosis.py` | ⚠ Local, substitui a edição fora do staging pela versão no índice. Primeiro rode `git diff -- diagnosis.py`; confira depois com o mesmo comando. |
| `git revert HEAD` | Local, cria commit que inverte o último commit comum. Use em branch de correção e confira `git show HEAD`. Para merge, veja abaixo. |
| `git stash push -u -m "trabalho do laboratório"` | Local, guarda mudanças rastreadas e untracked temporariamente. Confira `git stash list`; restaure com `git stash apply`, verifique e só então considere `git stash drop stash@{0}`. |
| `git branch -d fix/improve-diagnosis-message` | Local, exclui a branch se Git a considerar integrada ao upstream configurado, ou a HEAD quando não há upstream. Antes, confira a integração na base com `git merge-base --is-ancestor fix/improve-diagnosis-message master` (0 confirma ancestralidade). Squash/rebase podem preservar o conteúdo com outros SHAs. |
| `git push origin --delete fix/improve-diagnosis-message` | ⚠ Remoto, remove a referência compartilhada da feature. Confirme o PR integrado e o alvo. Valide em **Branches** ou com `git ls-remote --heads origin refs/heads/fix/improve-diagnosis-message`. |
| `git reset --hard HEAD` | ⚠ Local, descarta mudanças rastreadas no índice e nos arquivos. Com outro SHA, pode mover a branch. Confira diffs antes e preserve trabalho. Pode apagar arquivos untracked que estiverem no caminho de arquivos restaurados. |
| `git rebase origin/master` | ⚠ Local, reaplica commits da feature sobre a base, normalmente com novos SHAs. Use em trabalho próprio coordenado. Verifique a suíte e o log. Em conflito, resolva, faça `git add` e `git rebase --continue`, ou aborte com `git rebase --abort`. |
| `git push --force` | ⚠ Remoto, pode sobrescrever história que outras pessoas publicaram. Evite em bases protegidas. Em feature própria e coordenada, se a política permitir reescrita, `--force-with-lease` oferece uma checagem de valor esperado da ref remota, com limites se refs locais forem atualizadas em segundo plano. |

[Referência oficial de comandos Git](https://git-scm.com/docs)

## Recuperação por PR

- **Conflito em feature.** Faça `git fetch origin`, confira `git branch --show-current` e rode `git merge origin/master` na feature com diretório limpo. Abra os arquivos em conflito, mantenha o resultado correto, rode os testes, prepare os arquivos resolvidos e conclua com `git merge --continue`. Para cancelar o merge em curso, use `git merge --abort`. Depois do commit, faça push da feature e veja o novo CI.
- **Commit comum já publicado.** Atualize a base local, crie uma branch de correção e use `git revert SHA_DO_COMMIT`. Substitua o marcador pelo SHA confirmado no histórico, valide o diff, faça push e abra PR.
- **Merge problemático.** Veja os pais com `git rev-list --parents -n 1 SHA_DO_MERGE`. Se o primeiro pai for a linha da base a preservar, em uma branch de correção use `git revert -m 1 SHA_DO_MERGE`. Rode a suíte, verifique os efeitos e integre por PR. O revert preserva a ancestralidade. Para reaplicar o conteúdo mais tarde, avalie reverter o revert ou construir novos commits.
- **Branch excluída.** Se o PR oferecer **Restore branch** e você tiver acesso, use o botão. Com o commit disponível localmente, use `git branch fix/improve-diagnosis-message SHA_DA_PONTA` e publique somente se necessário. Use o SHA do PR ou `git reflog` local para localizar a ponta. A retenção do reflog é limitada.
- **Atenção ao contexto.** Antes de restaurar ou excluir, use `git status -sb`, `git remote -v` e `git log -1 --oneline`. Ao avaliar um merge bloqueado, confira os gates no próprio PR.

## Proteção individual recomendada

| Controle | Ajuste sugerido |
| --- | --- |
| Base | Regra de nome exato para a branch padrão. |
| PR | Obrigatório, com zero aprovações externas enquanto houver apenas um mantenedor e nenhuma exigência formal. |
| Checks | Obrigatórios, com nomes únicos, fonte esperada quando possível e evidência da revisão atual. |
| Administradores | Aplicar as regras de merge também ao mantenedor. Documentar mudanças administrativas. |
| Force push e exclusão | Bloquear na base. Excluir branches temporárias após verificar a integração. |
| Integração | Método explícito. Se quiser merge commits, deixe histórico linear desativado. |
| Evidência | Guardar link do PR, SHAs, run, conclusão, versão de release e digest de deploy quando aplicável. |

**Respostas rápidas.** `Approval required` pede review elegível ou revisão autorizada da política. `Required status check is expected` pede confronto entre contexto exigido e contexto emitido. `403 Resource not accessible by integration` pede conferência do ator, instalação e permissões do endpoint. `Non-fast-forward` pede fetch e leitura da divergência antes de integrar. `Protected branch update failed` pede inspeção das regras da base e normalmente encaminha para PR.
