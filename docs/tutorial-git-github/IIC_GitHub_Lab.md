# Laboratório 01 — Corrigindo uma funcionalidade do IIC utilizando GitHub e Pull Request

[Voltar ao tutorial](IIC_Git_GitHub_DevOps_Tutorial_Completo.md) · [Comandos e recuperação](IIC_GitHub_Cheat_Sheet.md)

**Exemplo fictício.** Ao receber uma descrição vazia, uma função de diagnóstico deve orientar o usuário a informar mais dados. O exercício usa Git, GitHub e Python 3 em Bash, com a biblioteca padrão e dados fictícios. Reserve cerca de uma hora. Para as operações remotas, use uma conta GitHub com administração do seu próprio repositório de treinamento e autenticação local por SSH já configurada ou HTTPS com um gerenciador de credenciais. O exercício não contém tokens, segredos de Actions ou credenciais de serviços. No GitHub Free, escolha um repositório **público** com apenas os arquivos fictícios para ter acesso à proteção de branch. Use um privado se o plano oferecer a proteção. [GitHub Docs sobre proteção](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches/about-protected-branches) · [Autenticação no GitHub](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/about-authentication-to-github)

Os comandos abaixo formam um único roteiro. Use os passos de interface para localizar a operação ou como alternativa onde indicado. Evite criar o mesmo commit pela interface e pelo terminal. O README e a função inicial entram na branch principal **antes** de ativar a proteção.

## 1. Criar o repositório de treinamento

**O que e por quê.** Hospedar a prática em `iic-github-lab` para isolar a experiência.
**Como.** No GitHub, **+ → New repository**, escolha sua conta, informe `iic-github-lab` e siga o passo 2 antes de clicar em **Create repository**. Git puro cria repositórios locais e usa remotos existentes.
**Resultado e verificação.** Após criar, confirme o endereço `SEU_USUARIO/iic-github-lab` no cabeçalho.
**Se der errado.** Se o nome já existir, confirme se é um laboratório vazio ou use outra conta autorizada para preservar o cenário.

## 2. Criar README e preparar master

**O que e por quê.** Criar o primeiro commit para que exista uma base de comparação.
**Como.** Na criação, habilite **Add a README file** e clique em **Create repository**. Se a branch inicial for `main`, abra **Code → Branches**, menu da branch **Rename branch**, e renomeie para `master`. Se o GitHub já criou `master`, siga para a clonagem. A partir de uma pasta de projetos, rode:

```bash
read -r -p 'Seu login no GitHub: ' LAB_OWNER
git clone "https://github.com/${LAB_OWNER}/iic-github-lab.git"
cd iic-github-lab
git status --short --branch
git log -1 --oneline
```

**Resultado e verificação.** A cópia fica em `master`, rastreando `origin/master`, com README e um commit. Confira também a marca de branch padrão no site.
**Se der errado.** Se clonou antes de renomear, a forma mais simples é clonar em uma nova pasta. Se o clone falhar, confirme proprietário, nome e acesso. Para SSH, use `git clone "git@github.com:${LAB_OWNER}/iic-github-lab.git"` no lugar do HTTPS.

## 3. Criar a função inicial

**O que e por quê.** Registrar o comportamento anterior para o PR mostrar a diferença.
**Como.** Na interface, **Code → Add file → Create new file** permite criar cada arquivo em `master` neste momento. Pelo terminal, na raiz do clone:

```bash
git config user.name "Pessoa do Laboratório"
git config user.email "lab@example.invalid"
cat > diagnosis.py <<'PY'
def diagnosis_message(description: str) -> str:
    if not description.strip():
        return "Erro."
    return "Diagnóstico recebido."
PY
cat > .gitignore <<'EOF_IGNORE'
__pycache__/
EOF_IGNORE
git add diagnosis.py .gitignore
git commit -m "chore: inicializa função de diagnóstico"
git push origin master
```

A identidade local fictícia é metadado dos commits. A autenticação usada no push é independente.
**Resultado e verificação.** `git status --short` fica vazio e o GitHub mostra `diagnosis.py` e `.gitignore` na `master`.
**Se der errado.** Se a identidade do commit estiver ausente, confira `git config --local --get user.email`. Se o push remoto falhar, confira em `git remote -v` o destino e autentique no gerenciador. Se usou a interface, sincronize com `git pull --ff-only origin master`.

## 4. Criar a branch de trabalho

**O que e por quê.** Dar um nome ao trabalho sem alterar o ponteiro da base.
**Como.** No seletor de branches de **Code**, digite `fix/improve-diagnosis-message` com `master` selecionada e escolha criar, ou faça localmente:

```bash
git switch master
git pull --ff-only origin master
git switch -c fix/improve-diagnosis-message
git branch --show-current
```

**Resultado e verificação.** O nome impresso é `fix/improve-diagnosis-message`.
**Se der errado.** Se a branch já existe localmente, use `git switch fix/improve-diagnosis-message`. Se a criou no site e ainda não existe localmente, use `git fetch origin` e `git switch --track origin/fix/improve-diagnosis-message`.

## 5. Alterar o código

**O que e por quê.** Trocar a mensagem vaga por uma orientação mantendo o caso válido.
**Como.** No site, o lápis edita `diagnosis.py` na branch de trabalho. Para praticar staging com o terminal, use o editor local ou:

```bash
cat > diagnosis.py <<'PY'
def diagnosis_message(description: str) -> str:
    if not description.strip():
        return "Informações insuficientes. Descreva o incidente para continuar."
    return "Diagnóstico recebido."
PY
git diff -- diagnosis.py
```

**Resultado e verificação.** O diff mostra uma linha funcional alterada.
**Se der errado.** Se editou na branch errada e ainda não fez commit, verifique `git status`, guarde o trabalho com `git stash push -u -m "correção do laboratório"`, troque de branch e rode `git stash apply`. Confira o diff antes de remover o stash.

## 6. Criar o teste

**O que e por quê.** Verificar a mensagem para entrada vazia ou com espaços e preservar o comportamento válido.
**Como.** Use **Add file → Create new file** na branch de trabalho ou crie localmente:

```bash
cat > test_diagnosis.py <<'PY'
import unittest

from diagnosis import diagnosis_message


class DiagnosisMessageTest(unittest.TestCase):
    def test_insufficient_information(self):
        expected = "Informações insuficientes. Descreva o incidente para continuar."
        for description in ("", "   "):
            with self.subTest(description=description):
                self.assertEqual(diagnosis_message(description), expected)

    def test_valid_description(self):
        self.assertEqual(diagnosis_message("Timeout simulado"), "Diagnóstico recebido.")
PY
git status --short
```

**Resultado e verificação.** `test_diagnosis.py` aparece como `??` antes do staging.
**Se der errado.** Se o arquivo ficou em outra pasta ou ganhou extensão `.txt`, mova para a mesma pasta de `diagnosis.py` e confira o nome.

## 7. Executar o teste localmente

**O que e por quê.** Detectar regressão antes de enviar o código.
**Como.** Abra o terminal integrado do VS Code na raiz do clone, ou qualquer Bash nessa pasta.

```bash
python3 -m unittest discover -v
```

**Resultado e verificação.** Esperado `Ran 2 tests` e `OK`. Para demonstrar a regressão, troque temporariamente a mensagem pelo texto antigo, confirme que o primeiro método falha e reaplique a etapa 5.
**Se der errado.** Se executar zero testes, confira a pasta e o prefixo `test_`. Se `python3` não existir, instale Python 3 ou use o executável Python 3 disponível no terminal.

## 8. Preparar a staging area

**O que e por quê.** Escolher os arquivos que entrarão no commit.
**Como.** No VS Code, painel **Source Control**, use **Stage Changes** nos dois arquivos. A edição web do GitHub cria commits diretamente. Pelo Git:

```bash
git add diagnosis.py test_diagnosis.py
git diff --cached
git diff --cached --check
```

**Resultado e verificação.** O diff preparado exibe correção e testes.
**Se der errado.** Para tirar um arquivo selecionado por engano, use `git restore --staged -- test_diagnosis.py`. As edições continuam locais. Revise e adicione de novo.

## 9. Criar o commit

**O que e por quê.** Gravar uma mudança identificável no histórico da branch.
**Como.** No painel **Source Control**, digite a mensagem e acione **Commit**, ou rode:

```bash
git commit -m "fix: orienta usuário quando faltam dados de diagnóstico"
git log -1 --oneline
git status --short
```

**Resultado e verificação.** O log mostra mensagem e SHA abreviado. Guarde o SHA para comparar com o PR.
**Se der errado.** Se aparecer `nothing to commit`, confira `git status` e `git diff --cached` antes de repetir.

## 10. Fazer push

**O que e por quê.** Publicar a branch para o GitHub conseguir comparar as alterações.
**Como.** VS Code **Publish Branch** publica uma branch local. No terminal:

```bash
git push -u origin fix/improve-diagnosis-message
git ls-remote --heads origin refs/heads/fix/improve-diagnosis-message
```

**Resultado e verificação.** A listagem devolve SHA e referência remota. `-u` configura o upstream para pushes futuros.
**Se der errado.** Para rejeição de autenticação, confira URL e conta. Para `non-fast-forward`, rode `git fetch origin` e inspecione o trabalho remoto antes de integrar ou tentar novo push.

## 11. Abrir o Pull Request

**O que e por quê.** Registrar a proposta, o teste e a comparação antes da integração.
**Como.** Abra **Compare & pull request** ou **Pull requests → New pull request**. Escolha base `master` e compare `fix/improve-diagnosis-message`. Título sugerido **Orienta o usuário quando faltam dados para diagnóstico**. Na descrição, informe a entrada vazia, a mensagem nova e `python3 -m unittest discover -v`. Clique **Create pull request**. Git puro não cria PR.
**Resultado e verificação.** PR aberto e `Files changed` mostra função e teste. A ausência inicial de CI é esperada.
**Se der errado.** Se não há diferenças, confira ordem de base/compare e se o commit chegou ao remoto.

## 12. Configurar GitHub Actions

**O que e por quê.** Executar a mesma suíte para atualizações do PR e para pushes que chegam a `master`.
**Como.** No site, use **Add file** na branch do PR e crie `.github/workflows/ci.yml`, ou rode estes comandos localmente. Os novos commits atualizam o PR existente.

```bash
mkdir -p .github/workflows
cat > .github/workflows/ci.yml <<'YAML'
name: CI do laboratório
on:
  pull_request:
    branches: [master]
  push:
    branches: [master]

permissions:
  contents: read

jobs:
  tests:
    name: Testes Python do laboratório
    runs-on: ubuntu-latest
    timeout-minutes: 5
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with:
          python-version: '3.12'
      - name: Executar testes
        run: python -m unittest discover -v
YAML
git add .github/workflows/ci.yml
git commit -m "ci: executa testes do laboratório no GitHub Actions"
git push
```

**Resultado e verificação.** O evento `synchronize` do PR dispara o job **Testes Python do laboratório**. O workflow de `pull_request` pode estrear em um PR da mesma origem com conteúdo apto a merge.
**Se der errado.** Em **Settings → Actions → General**, confirme Actions habilitado e actions oficiais permitidas. Se o job não aparece, cheque a base `master`, conflitos e sintaxe YAML. Se editou no site, sincronize localmente com `git pull --ff-only`.

## 13. Acompanhar o CI

**O que e por quê.** Conferir se a automação testou a revisão atual.
**Como.** No PR, abra **Checks → Testes Python do laboratório → Executar testes**. Também é possível acessar o run por **Actions**. Use `git rev-parse HEAD` para obter o SHA local da ponta e compare com o commit de origem associado ao run. Em `pull_request`, o checkout padrão pode usar o commit de merge de teste do GitHub.
**Resultado e verificação.** Dois testes passam e o check fica verde no PR atual.
**Se der errado.** Abra a primeira etapa vermelha. Se código ou YAML falhar, corrija e envie novo commit. Para falha transitória, use **Re-run failed jobs** e confirme se a revisão continua a mesma.

## 14. Simular o bloqueio de aprovação

**O que e por quê.** Observar um check verde coexistir com uma aprovação humana obrigatória.
**Como.** Como dono do laboratório, abra **Settings → Branches → Add branch protection rule** (use **Edit** se a regra já existir). Padrão exato `master`. Marque **Require a pull request before merging**, **Require approvals** com **1** e **Do not allow bypassing the above settings** para a simulação alcançar o administrador. Marque também **Require status checks to pass before merging** e adicione o contexto já emitido **Testes Python do laboratório**. Se houver opção de fonte, selecione **GitHub Actions**. Salve e volte ao PR. Git puro não configura a regra.
**Resultado e verificação.** O PR continua com CI verde e a caixa de merge indica aprovação pendente. Abra **Reviewers** para ver o que a sua conta oferece. A mensagem exata varia.
**Se der errado.** Se o botão continuar liberado, confira padrão, bypass, papel da conta e regras efetivas. Se o check não puder ser selecionado, reabra o run e confirme a emissão recente e o contexto. Se o plano não oferece proteção privada, use o laboratório público com dados fictícios.

## 15. Ajustar a proteção para projeto individual

**O que e por quê.** Exigir PR e CI com um fluxo que o mantenedor individual consiga concluir.
**Como.** Em **Settings → Branches**, edite a mesma regra. Desmarque **Require approvals**, mantenha **Require a pull request before merging**, o check obrigatório e **Do not allow bypassing**. Deixe **Allow force pushes** e **Allow deletions** desmarcados. Opcionalmente exija conversas resolvidas. Deixe **Require linear history** desmarcado neste exercício. Em **Settings → General → Pull Requests**, habilite merge commits.
**Resultado e verificação.** O PR passa a ficar apto a merge se check e demais condições estiverem válidos. Reabra a regra e confirme os campos.
**Se der errado.** Se persistir exigência de review, examine outros rulesets aplicáveis e o destino do PR. Se a base avançou e a regra exige atualização, use **Update branch** no PR quando disponível e aguarde novo CI.

## 16. Integrar o PR

**O que e por quê.** Registrar a integração e preservar os commits do laboratório como ancestrais de `master`.
**Como.** Revise **Files changed** e, no menu da caixa de merge, escolha **Create a merge commit → Merge pull request → Confirm merge**. `git merge` local não é equivalente à aprovação e integração do PR protegido.
**Resultado e verificação.** A timeline informa **Merged** e exibe o SHA do merge.
**Se der errado.** Verifique a mensagem, os checks e o método habilitado. Para conflito, sincronize a branch de trabalho com `origin/master`, resolva os arquivos, faça commit e push, e aguarde o CI.

## 17. Validar em master

**O que e por quê.** Conferir a alteração integrada e a segunda execução automática.
**Como.** Em **Code**, selecione `master` e abra `diagnosis.py`. Em **Actions**, abra o run de `push` associado ao SHA final. No clone, ainda sem trocar de branch:

```bash
git fetch origin
git show origin/master:diagnosis.py
git log -1 --oneline origin/master
```

**Resultado e verificação.** Mensagem nova em `origin/master`, SHA final coerente com o PR e CI pós-merge aprovado.
**Se der errado.** Se estiver vendo a branch errada, selecione a base. Se o CI pós-merge falhar, abra o log desse SHA e prepare correção por novo PR.

## 18. Excluir a branch remota

**O que e por quê.** Retirar a referência temporária após preservar seu histórico na base.
**Como.** Use **Delete branch** no PR integrado. Caso não tenha usado o botão e a branch ainda exista:

```bash
git push origin --delete fix/improve-diagnosis-message
git ls-remote --exit-code --heads origin refs/heads/fix/improve-diagnosis-message
```

**Resultado e verificação.** A consulta exata não retorna linhas e sai com código 2. Código diferente pode indicar problema de conexão.
**Se der errado.** Se a branch já foi excluída automaticamente, basta verificar. Se a exclusão for protegida, confira se o alvo é a branch temporária e examine a regra aplicável.

## 19. Sincronizar o repositório local

**O que e por quê.** Atualizar a base local e limpar referências obsoletas.
**Como.** Use **Fetch (Prune)** e depois **Pull** em `master` no VS Code, ou rode:

```bash
git switch master
git fetch --prune origin
git pull --ff-only origin master
git branch -d fix/improve-diagnosis-message
git status --short --branch
```

**Resultado e verificação.** `master` local acompanha `origin/master`. A branch temporária não aparece em `git branch -a`.
**Se der errado.** Se o pull recusar avanço direto, inspecione a divergência com `git log --left-right --oneline master...origin/master`. Se `-d` recusar, confira a ancestralidade antes de qualquer exclusão manual e preserve commits exclusivos.

## 20. Verificar o histórico

**O que e por quê.** Relacionar a alteração, o commit de CI e o merge, e confirmar o comportamento integrado.
**Como.** Veja **Code → Commits** da `master` e a timeline do PR. Pelo terminal:

```bash
git log --graph --oneline --decorate --all -12
git rev-list --parents -n 1 HEAD
python3 -m unittest discover -v
```

**Resultado e verificação.** O merge do PR tem dois pais se for a ponta atual da `master`. Os dois testes passam. Guarde link do PR, SHA do merge e links dos runs para praticar auditoria.
**Se der errado.** Se houver outro commit na ponta, use o SHA do merge exibido no PR no lugar de `HEAD` em `git rev-list`. Se escolheu squash, o resultado terá um pai e a ancestralidade dos commits originais muda.
