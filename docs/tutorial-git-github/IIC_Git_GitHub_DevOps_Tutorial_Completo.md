# Git, GitHub e DevOps do zero com o caso do IIC

O PR #31 do Integration Incident Copilot (IIC) tinha testes aprovados e ainda assim ficou bloqueado. Para entender o motivo, vamos acompanhar o caminho de um arquivo editado no computador até sua integração à branch principal. Depois, você poderá repetir o fluxo num repositório de treinamento e aplicar a mesma leitura aos repositórios do IIC, Copilot Platform e FISC.

**Confirmado** identifica registros consultados no GitHub. **Relatado** identifica observações fornecidas na solicitação. **Exemplo fictício** identifica o laboratório. **Recomendação** indica política proposta. **Alternativa** indica uma escolha disponível. ⚠ marca operações que podem descartar trabalho, reescrever histórico ou alterar o acesso.

## Sumário

1. [Fundamentos](#1-fundamentos)
2. [O ciclo de desenvolvimento](#2-o-ciclo-de-desenvolvimento)
3. [Os bloqueios do PR 31](#3-os-bloqueios-do-pr-31)
4. [Protegendo a branch principal](#4-protegendo-a-branch-principal)
5. [Laboratório 01](#5-laboratório-01)
6. [Git no terminal](#6-git-no-terminal)
7. [GitHub Actions e CI/CD](#7-github-actions-e-cicd)
8. [Governança dos três repositórios](#8-governança-dos-três-repositórios)
9. [Diagnóstico de erros](#9-diagnóstico-de-erros)
10. [Diagramas e draw.io](#10-diagramas-e-drawio)
11. [Perguntas frequentes e avaliação](#11-perguntas-frequentes-e-avaliação)

Materiais independentes: [Estudo de caso do PR #31](IIC_GitHub_PR31_Case_Study.md) · [Laboratório completo](IIC_GitHub_Lab.md) · [Guia rápido](IIC_GitHub_Cheat_Sheet.md).

## 1. Fundamentos

Imagine que você acabou de editar um arquivo. O Git permite guardar uma versão dessa edição no seu computador, comparar com versões anteriores e seguir em uma linha de trabalho própria. O GitHub hospeda uma cópia que outras pessoas podem acessar conforme as permissões. É no GitHub que uma proposta pode receber revisão, passar por automação e ser integrada pela interface.

| Conceito | Definição simples | Analogia | Exemplo no IIC | Aplicação e erro comum |
| --- | --- | --- | --- | --- |
| Git | Sistema distribuído de controle de versões. | Arquivo de versões que cada pessoa pode levar consigo. | Registra `7e6eb16` e `a488425` e seus vínculos. | Consulte o histórico com `git log`. Um commit local ainda precisa de push para aparecer no site. |
| GitHub | Serviço que hospeda repositórios Git e colaboração. | Mesa compartilhada para propostas e aprovações. | Hospeda PR #31, runs e regras. | Abra **Pull requests** no navegador. Um comando Git puro não cria um PR. |
| Repositório | Histórico, objetos e referências de um projeto Git. | Arquivo com versões e etiquetas. | Código e histórico do IIC. | Use `git status` na raiz. Uma pasta com arquivos copiados pode não conter histórico Git. |
| Repositório local | Cópia Git sob controle do usuário, normalmente com diretório editável. | Cópia de trabalho na sua mesa. | Um clone do IIC pode estar num commit anterior ao merge. | Use `git log -1`. O estado do clone pode divergir do GitHub. |
| Repositório remoto | Outro repositório acessível por URL ou caminho. | Arquivo compartilhado da equipe. | `marcos-slima/integration-incident-copilot` no GitHub. | Confira `git remote -v`. Um remoto também pode apontar para um fork. |
| `origin` | Nome comum dado ao remoto inicial pelo clone. | Apelido de um endereço. | Pode apontar para o GitHub do IIC. | Use `git remote get-url origin`. `origin/master` é uma referência local atualizada pelo Git, não uma consulta ao vivo. |
| `HEAD` | Referência à posição atual, normalmente por meio da branch selecionada. | Marcador da página aberta. | Em `master` atualizada após o merge, podia apontar para `a488425`. | Confira `git log -1 HEAD` e `git branch --show-current`. Ao abrir diretamente um SHA, HEAD pode ficar destacado da branch. |
| `master` / `main` | Nomes de branches usados para a linha principal. | Rótulos alternativos para a pasta principal. | IIC usa `master`; Platform e FISC usam `main`. | Confirme a branch padrão no site. O nome por si só não dá proteção. |
| Tracked | Arquivo que o Git acompanha via índice. | Folha já catalogada. | `uv.lock` aparece como modificado no PR. | Veja `git ls-files -- uv.lock`. Alterações posteriores ao `add` precisam ser preparadas novamente. |
| Untracked | Arquivo presente que ainda não está no índice e não foi ignorado. | Folha nova sobre a mesa. | Um novo módulo do IIC pode começar assim antes do primeiro `add`. | Veja `??` em `git status --short`. Um commit não inclui esses arquivos automaticamente. |
| Ignored | Arquivo que corresponde a um padrão de exclusão para arquivos não rastreados. | Rascunho que o catálogo deve pular. | Uma cache local como `__pycache__/` pode ser excluída do versionamento. | Diagnostique com `git check-ignore -v CAMINHO`. Ignorar um caminho não retira arquivo já rastreado nem apaga histórico. |
| Staging area | Índice que prepara a fotografia do próximo commit. | Bandeja dos documentos que vão para um envelope. | O PR inclui código, manifesto e lock no mesmo commit. O índice utilizado na preparação não é visível pelo PR. | Use `git add` e `git diff --cached`. `git diff` sem opção mostra as edições fora do índice. |
| Commit | Registro de um snapshot com metadados e referências a pais. | Envelope datado com versão e referência à anterior. | `7e6eb16` registra uma mudança arquitetural. | Crie com `git commit -m "mensagem"` após o staging e confira `git show`. Salvar no editor não cria commit. |
| Hash SHA | Identificador calculado por hash para um objeto Git. | Impressão digital de um registro. | `7e6eb16` abrevia o identificador de 40 caracteres deste commit. | Use `git rev-parse HEAD`. Um SHA-256 de wheel verifica bytes do pacote e tem outro propósito. |
| Branch | Referência móvel que avança à medida que são feitos commits nela. | Marcador de uma linha independente de trabalho. | `codex/activate-composed-agent-interfaces`. | Use `git switch -c NOME` a partir da base correta. Criar branch local não a publica. |
| Merge | Integração de históricos ou alterações. Git pode apenas avançar a ref se houver fast-forward. | Reunir duas listas de mudanças num documento comum. | O merge integrou a feature à `master`. | Use a interface para a base protegida. Em terminal, `git merge X` integra X à branch atual. |
| Conflito de merge | Situação em que Git não consegue decidir automaticamente o resultado. | Duas edições incompatíveis na mesma frase. | Se duas mudanças alterassem a mesma entrada do lock, poderia haver conflito. | Veja `git status`, resolva, valide e conclua. Remover os marcadores sem decidir o conteúdo pode deixar a mudança incorreta. |
| Clone | Cria uma cópia Git e configura seu acesso ao remoto. | Trazer o arquivo compartilhado para a sua mesa. | Um clone do IIC normalmente começa na `master`. | Rode `git clone URL` na pasta de projetos. Baixar ZIP não cria o repositório Git local. |
| Fetch | Busca objetos e atualiza refs locais de acompanhamento. | Atualizar o catálogo sem mexer no documento aberto. | Após o merge, um fetch pode atualizar `origin/master` para `a488425`. | Compare `master` com `origin/master`. O fetch sozinho deixa os arquivos atuais como estão. |
| Pull | Faz fetch e integra à branch atual segundo a estratégia escolhida. | Atualizar o catálogo e trazer a revisão para a mesa. | Depois do PR, atualizar a `master` local com `--ff-only`. | Confira branch primeiro. Executar na feature integra à feature. |
| Push | Envia objetos e solicita atualização de referências remotas. | Depositar uma versão no arquivo compartilhado. | A feature estava no GitHub para que houvesse run manual e PR. | Publique a feature e confira SHA no site. Push não integra automaticamente à base. |
| Pull Request | Proposta de integrar uma branch de origem em uma base. | Pedido para incorporar mudanças com revisão registrada. | PR #31 para `master`. | Confira base, origem e diff. **Closed** pode significar fechado sem merge. |
| Pull Request Review | Parecer no PR, com comentário, aprovação ou solicitação de mudanças. | Leitura comentada por outra pessoa. | O PR #31 não retornou reviews pela API. | Use **Files changed → Review changes**. Um comentário comum não satisfaz aprovação obrigatória. |
| Merge Commit | Commit com dois ou mais pais. | Registro de união que indica de onde vieram as linhas. | `a488425` liga base anterior e feature. | Use `git rev-list --parents -n 1 SHA`. Squash e rebase do GitHub têm outra forma de histórico. |
| Branch protection | Regra tradicional que restringe mudanças em branches correspondentes ao padrão. | Porta de entrada com condições. | A configuração de aprovação foi encontrada em **Branches**, segundo o relato. | Confira a regra efetiva da base. Uma regra tradicional aplicável por branch pode prevalecer sobre outra tradicional. |
| Ruleset | Conjunto nomeado de regras que pode coexistir com outros e com proteção tradicional. | Várias políticas aplicáveis ao mesmo acesso. | A API retornou `partners` desativado na consulta. | Confira alvo, nível e enforcement. Uma busca vazia não descarta proteção tradicional. |
| GitHub Actions | Serviço que executa automações em resposta a eventos. | Esteira acionada ao chegar trabalho. | **IIC CI** executou antes, durante e após o PR. | Veja **Actions** e **Checks**. A esteira só verifica o que foi programado. |
| Workflow | Automação definida em YAML. | Receita completa. | `.github/workflows/ci.yml` em `7e6eb16`. | Confira gatilhos e permissões. Um YAML em outro diretório não é descoberto como workflow. |
| Job | Conjunto de steps executado em um runner. | Estação de trabalho. | `IIC — installed consumer and image`. | Abra o job nos logs. Jobs diferentes podem executar em ambientes separados. |
| Step | Comando ou action dentro de um job. | Uma instrução da receita. | `npm run typecheck --prefix frontend`. | Localize a primeira etapa que falhou. Um step verde sozinho não aprova o job. |
| Check | Resultado publicado para uma revisão que o GitHub pode exigir. | Carimbo associado a uma versão. | O PR teve um job concluído com sucesso. | Compare contexto, fonte e revisão na caixa de merge. Um check verde em outra revisão pode ser irrelevante. |
| Artifact | Arquivo armazenado por uma execução. | Caixa etiquetada com o material produzido. | O workflow envia o wheel e o XML de testes em `dist/`. | Procure **Artifacts** no run. O upload do CI tem retenção própria e não equivale a uma Release. |

### Diagrama 1 — Git local e GitHub remoto

```mermaid
%%{init: {"theme":"base","themeVariables":{"background":"#ffffff","lineColor":"#475569"}}}%%
flowchart LR
  subgraph Local["Git local"]
    direction TB
    A["Arquivos"] -->|add| B["Staging"]
    B -->|commit| C["Branch local"]
  end
  subgraph Remoto["GitHub remoto"]
    direction TB
    D["Branch remota"] --> E["PR e checks"]
  end
  C -->|push| D
  D -->|fetch| F["Ref local<br/>origin/master"]
  classDef loc fill:#e0f2fe,stroke:#0369a1
  classDef rem fill:#dcfce7,stroke:#15803d
  class A,B,C,F loc
  class D,E rem
```

[Git Book](https://git-scm.com/book/pt-br/v2) · [Sobre Pull Requests](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/about-pull-requests)

## 2. O ciclo de desenvolvimento

Leia o ciclo na ordem. O [laboratório](IIC_GitHub_Lab.md) contém os comandos completos e os cliques para repetir cada operação. Aqui, os nomes da feature e dos arquivos são os do laboratório.

| Etapa | O que, por quê, quando e quem | Como executar e o que muda internamente | Como verificar e corrigir |
| --- | --- | --- | --- |
| Repositório | Dono cria uma origem para o projeto; desenvolvedor clona antes de editar. | **+ → New repository**, inicialize com README; `git clone URL_DO_LAB` cria cópia e configura remoto. | `git remote -v` e `git log -1`. Para repositório vazio, crie o primeiro commit antes de derivar branches. |
| Branch | Desenvolvedor isola uma tarefa a partir da base atualizada. | Seletor **Code** permite criar no site. Localmente, em `master` atualizada, `git switch -c fix/improve-diagnosis-message` cria ref e muda HEAD. | `git branch --show-current`. Se partiu da base errada, preserve trabalho e corrija a origem antes do PR. |
| Modificação | Desenvolvedor muda a função e testa o efeito antes de registrar. | Edite localmente ou use o lápis no site e selecione a feature ao salvar. Localmente, muda o worktree; no site, salvar cria commit. | `git diff -- diagnosis.py` ou diff da revisão web. Se editou a base, leve a edição ainda não publicada para a feature. |
| Commit | Desenvolvedor grava uma unidade de mudança depois de revisar e testar. | `git add diagnosis.py test_diagnosis.py`, `git diff --cached`, `git commit -m "fix: melhora mensagem"`. A ref atual avança. No site, **Commit changes** conclui a edição. | `git show --stat HEAD`. Se faltou arquivo, faça novo commit ou ajuste localmente antes da primeira publicação, conforme a política. |
| Push | Desenvolvedor disponibiliza commits para colaboração ao terminar uma revisão coerente. | `git push -u origin fix/improve-diagnosis-message`. O remoto recebe objetos e valida a alteração de ref. Um commit feito na edição web já está no remoto. | Veja o SHA em **Code → Branches**. Se houver `non-fast-forward`, busque e examine as mudanças remotas. |
| PR | Autor propõe a integração assim que há diff explicável e base definida. | **Pull requests → New pull request**, base `master`, compare feature. GitHub registra proposta e diff. Git puro não oferece esse comando. | **Files changed** e **Commits** mostram a proposta correta. Corrija base/compare se o conjunto de mudanças surpreender. |
| CI | Serviço testa a revisão ao abrir ou atualizar o PR, conforme o YAML. | Abra **Checks** ou **Actions**. Localmente, rode a mesma suíte para antecipar falhas; o run do GitHub é outro registro. | Compare evento, SHA e logs. Corrija falha real em novo commit; repita run só se fizer sentido para aquela mesma revisão. |
| Code Review | Revisor examina a proposta antes de integrar. Em fluxo individual, o autor pode inspecionar seu diff. | **Files changed → Review changes**. Pode comentar, sugerir ou pedir mudanças. Git local permite ler diffs, enquanto o parecer é registrado no GitHub. | Leia a timeline. Responda às observações, publique ajustes e solicite nova revisão quando necessário. |
| Approval | Revisor elegível dá o aceite humano quando a política exige. | Selecione **Approve → Submit review**. GitHub conta pareceres conforme acesso, arquivos e validade da revisão. | A caixa de merge mostra exigências atendidas. Para aprovação vencida após push, peça que revisem a nova revisão. |
| Merge | Mantenedor autorizado integra após atendimento de todos os gates. | **Merge pull request → Confirm merge**, escolhendo o método permitido. Na modalidade merge commit, GitHub cria um commit que une históricos. `git merge` local segue as regras de push se você tentar publicar. | Veja **Merged** e o SHA final. Se bloqueado, leia cada gate antes de alterar qualquer configuração. |
| Atualização da master | GitHub atualiza a ref no merge; cada desenvolvedor sincroniza seu clone depois. | Veja **Code** na base; localmente, `git switch master` e `git pull --ff-only origin master`. | Compare `git log -1` ao SHA remoto esperado. Se divergir, use fetch e inspecione ambos os lados. |
| Exclusão da feature | Mantenedor retira a ref temporária depois de confirmar a integração. | **Delete branch** ou `git push origin --delete fix/improve-diagnosis-message`, depois `git fetch --prune origin`. | Verifique PR e **Branches**. Para exclusão negada, confira alvo e política. Para recuperar, veja o [guia rápido](IIC_GitHub_Cheat_Sheet.md#recuperação-por-pr). |

Um check comprova a execução de uma automação para uma revisão. O GitHub avalia também revisões exigidas, conflitos, conversas, atualização da base, método ou fila de merge e autorização do ator. Um check aprovado resolve somente a exigência correspondente.

### Diagrama 2 — Branches e commits

```mermaid
%%{init: {"theme":"base","themeVariables":{"background":"#ffffff"}}}%%
flowchart LR
  A["master inicial"] --> B["Commit de preparação"]
  B --> C["Commit na feature"]
  C --> D["Teste e push"]
  B --> E["Merge em master"]
  D --> E
  classDef base fill:#dcfce7,stroke:#15803d
  classDef feature fill:#e0f2fe,stroke:#0369a1
  class A,B,E base
  class C,D feature
```

### Diagrama 3 — Ciclo do Pull Request

```mermaid
%%{init: {"theme":"base","themeVariables":{"background":"#ffffff"}}}%%
flowchart LR
  A["PR aberto"] --> B["CI e revisão"]
  B --> C{"Gates atendidos?"}
  C -->|Ajustar| D["Novo commit"]
  D --> B
  C -->|Sim| E["Merge e limpeza"]
  classDef process fill:#e0f2fe,stroke:#0369a1
  classDef gate fill:#fef3c7,stroke:#b45309
  class A,B,D,E process
  class C gate
```

## 3. Os bloqueios do PR 31

**Confirmado.** Em 21/11/2026, a revisão `7e6eb16` passou no CI manual e no CI do PR, entrou na `master` pelo merge commit `a488425` e teve CI pós-merge aprovado. A timeline registrou a exclusão da branch de origem. Horários, evidências e limitações constam no [estudo de caso](IIC_GitHub_PR31_Case_Study.md).

### Approval required

A caixa de merge indica falta de parecer elegível. O job automatizado avalia o código conforme o workflow. A aprovação humana registra a decisão de uma pessoa com acesso suficiente. Nas regras tradicionais com aprovação obrigatória, conte reviews elegíveis de pessoas com escrita; o autor do PR não pode aprová-lo para atingir a exigência. Outras regras podem exigir um Code Owner ou aprovação após o último push.

**Procedimento.** Confira base e caixa de merge. Em **Settings → Branches**, identifique a regra tradicional para a base. Em **Settings → Rules → Rulesets** (o agrupamento pode variar), confira regras ativas locais ou herdadas, o alvo e as exceções. Em equipe, peça review a um colega elegível, trate comentários e aguarde o aceite. Em projeto individual sem obrigação formal, configure PR com nenhuma aprovação externa e mantenha controles de CI, conforme a seção 4. Valide voltando ao PR. Se persistir, procure outra regra aplicável ou requisito de Code Owners. [Proteção de branches](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches/about-protected-branches) · [Reviews](https://docs.github.com/en/pull-requests/reference/pull-request-reviews)

### No reviewers available

O seletor não ofereceu revisores naquele contexto. Entre as hipóteses estão ausência de outro colaborador elegível, convite pendente, equipe sem acesso, filtro, permissões de quem solicita e exclusão do próprio autor. Poder comentar com acesso de leitura e contar como aprovação obrigatória são capacidades distintas.

| Termo | Significado operacional |
| --- | --- |
| Collaborator | Pessoa com acesso concedido ao repositório, com permissões conforme propriedade e papel. |
| Contributor | Pessoa que contribuiu, inclusive via fork e PR. A contribuição por si só não concede escrita. |
| Maintainer | Pessoa responsável pela manutenção; em organizações existe também o papel **Maintain** com permissões específicas. |
| Reviewer | Pessoa ou equipe convidada a inspecionar um PR. O convite não concede permissões adicionais. |
| Code owner | Pessoa ou equipe identificada em `CODEOWNERS` para determinados caminhos. Precisa cumprir requisitos de acesso; a regra pode exigir seu aceite. |

**Procedimento.** Abra **Reviewers** no PR e selecione a pessoa ou equipe autorizada. Se houver necessidade real de colaboração, use **Settings → Collaborators** ou **Collaborators and teams → Add people**, escolha o mínimo acesso compatível e aguarde a aceitação. Confira se o review enviado satisfaz a regra. Adicionar alguém só para aprovar passa a conceder acesso e enfraquece a finalidade da revisão independente. [Solicitar review](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/reviewing-changes-in-pull-requests/requesting-a-pull-request-review) · [CODEOWNERS](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/about-code-owners)

### No rulesets matched your search

Proteção tradicional e Rulesets têm superfícies de administração distintas. Em proteção tradicional, apenas uma regra clássica se aplica à branch; o padrão exato tem prioridade sobre padrões genéricos, com desempates definidos pelo GitHub. Rulesets ativos que coincidirem podem ser cumulativos, inclusive sobre a proteção tradicional. Podem atingir branches, tags ou pushes, conforme o tipo. `Disabled` não aplica as regras e `Evaluate`, quando disponível, avalia sem bloquear. `Active` aplica o controle.

**Procedimento.** Confirme repositório e branch base, limpe o filtro, confira tipos, estado e regras herdadas. Abra a vista de regras da branch em **Code → Branches**, quando disponível, e examine **Settings → Branches** e **Rulesets** com acesso apropriado. Ajuste apenas a regra que explica a mensagem. No IIC, a busca vazia foi relatada e a API retornou depois um ruleset desativado. [About rulesets](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-rulesets/about-rulesets) · [Branch protection rule](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches/managing-a-branch-protection-rule)

### HTTP 403 — Resource not accessible by integration

Autenticação identifica a conta ou integração. Autorização avalia se o ator pode executar a ação naquele recurso. Em HTTP, 403 significa que a operação foi recusada. Para a mensagem específica da API do GitHub, a documentação aponta permissões insuficientes da credencial usada. Uma sessão no navegador e um token de integração têm autoridades distintas. Uma GitHub App tem permissões granulares e acesso condicionado à instalação e ao token. Um OAuth App atua em nome de um usuário com os escopos concedidos e sujeito às permissões daquele usuário. GitHub Apps também podem usar tokens de usuário.

**Procedimento.** Identifique repositório, conta ou App e endpoint. Consulte as permissões exigidas e, se disponível, o cabeçalho `X-Accepted-GitHub-Permissions`. Confira se o repo faz parte da instalação, a autorização concedida e as políticas da organização. No endpoint REST de merge, tokens granulares precisam de `Contents: write`. Uma integração que lê PRs pode ter apenas acesso de leitura ou outra limitação efetiva. No caso do IIC, o detalhe exato da concessão ausente não foi verificado. Para concluir manualmente, use uma conta autorizada no navegador, abra o PR, confirme a base, leia os checks e execute o merge somente quando as condições forem cumpridas. Corrigir o requisito de aprovação do PR e ampliar permissões da integração são ações independentes. [Diagnóstico REST](https://docs.github.com/en/rest/using-the-rest-api/troubleshooting-the-rest-api) · [Endpoint de merge](https://docs.github.com/en/rest/pulls/pulls#merge-a-pull-request) · [GitHub Apps e OAuth](https://docs.github.com/en/apps/oauth-apps/building-oauth-apps/differences-between-github-apps-and-oauth-apps)

### Diagrama 5 — Aprovação e bloqueio

```mermaid
%%{init: {"theme":"base","themeVariables":{"background":"#ffffff"}}}%%
flowchart LR
  A["PR"] --> B["CI obrigatório"]
  A --> C["Review exigido"]
  B --> D{"Gates satisfeitos?"}
  C --> D
  D -->|Sim| E["Merge permitido"]
  D -->|Não| F["Corrigir requisito"]
  classDef task fill:#e0f2fe,stroke:#0369a1
  classDef gate fill:#fef3c7,stroke:#b45309
  classDef done fill:#dcfce7,stroke:#15803d
  class A,B,C task
  class D,F gate
  class E done
```

### Diagrama 6 — Identidade, permissão e política

```mermaid
%%{init: {"theme":"base","themeVariables":{"background":"#ffffff"}}}%%
flowchart LR
  A["Conta ou App"] --> B{"Identidade válida?"}
  B -->|Sim| C{"Permissão de merge?"}
  C -->|Sim| D{"Regras da base atendidas?"}
  C -->|Não| E["Acesso recusado"]
  D -->|Não| F["Gate de merge pendente"]
  D -->|Sim| G["Merge"]
  classDef gate fill:#fef3c7,stroke:#b45309
  classDef block fill:#fee2e2,stroke:#b91c1c
  classDef ok fill:#dcfce7,stroke:#15803d
  class B,C,D gate
  class E,F block
  class G ok
```

## 4. Protegendo a branch principal

**Recomendação para o IIC individual.** Em **Settings → Branches → Add branch protection rule**, ou **Edit** na regra existente, selecione o padrão exato `master`. Exija PR, checks e aplicação também a administradores. Bloqueie force push e remoção da base. Configure aprovações conforme a existência de revisores independentes e exigências formais. Faça uma alteração por vez e reabra a regra salva. Valide em um PR de treinamento antes de adotar uma política nova no repositório de trabalho. Se aparecer outro gate, primeiro identifique a sua origem.

| Opção | O que controla, motivo e benefício | Risco ou dependência | Quando usar e recomendação para o IIC |
| --- | --- | --- | --- |
| Require a pull request before merging | Exige passagem por PR, com diff, discussão e histórico. | Com bypass disponível, atores excepcionados podem ter outro caminho. | Sempre na base do IIC. |
| Require approvals | Ativa a exigência de review humano no PR. | Pode impedir o fluxo individual. | Ative com revisores independentes ou obrigação formal. Desmarque no cenário individual sem essa obrigação. |
| Required number of approvals | Define o mínimo de aprovações válidas. | Cada aprovação extra demanda disponibilidade, e novos pushes podem invalidar reviews. | Comece com uma quando houver equipe disponível. Ajuste por risco e exigência formal. |
| Require review from Code Owners | Exige aceite de responsável pelos caminhos alterados. | Depende de `CODEOWNERS` válido na base, com donos elegíveis. Cobertura ou acesso incorretos podem bloquear o PR. | Use com donos e substitutos para áreas críticas quando houver equipe. Deixe desmarcado no fluxo individual. |
| Dismiss stale pull request approvals | Descarta aprovações quando muda o diff revisado, conforme regras do GitHub. | Pode gerar nova rodada após alterações ou atualização da base que mude a revisão. | Ative com equipe para preservar validade do aceite em mudanças relevantes. Sem reviews obrigatórios, fica fora do perfil individual. |
| Require approval of the most recent reviewable push | Exige aprovação do último push revisável por outra pessoa que não o fez. | Exige disponibilidade depois de cada push relevante; verifique se a combinação atende à política. | Alternativa de equipe quando se quer confirmar o push final. No IIC individual, deixe desmarcada. |
| Require status checks to pass before merging | Exige resultados aceitos dos contextos configurados. | Nome duplicado, fonte divergente ou evento ausente pode deixar checks pendentes. | Ative no IIC e escolha o contexto efetivo emitido por **IIC CI**. Confirme na regra e no PR. |
| Require branches to be up to date before merging | Exige que a origem esteja atualizada com a base nas regras estritas de checks. | Depende dos checks obrigatórios e pode gerar nova rodada a cada mudança na base. | Use quando for importante validar contra a base atual. Para muitos PRs concorrentes avalie merge queue, se disponível. |
| Require conversation resolution before merging | Exige resolver threads de review antes da integração. | Resolver torna a discussão apta no GitHub, mas o responsável ainda precisa conferir o conteúdo. | Habilite quando comentários acionáveis são parte do fluxo. Aplicável também com revisão ocasional. |
| Require signed commits | Exige assinaturas verificadas conforme a política aplicável. | Depende de chaves e método compatível, incluindo automações e merges. Pode bloquear commits antigos em novas propostas. | Adote quando houver política de assinatura e teste os fluxos web e terminal antes. |
| Require linear history | Impede merge commits na branch protegida. | Exige squash ou rebase habilitado e altera a estratégia de recuperação e ancestralidade. | Desmarque para preservar merges de dois pais como o PR #31. **Alternativa:** squash com uma política de histórico linear. |
| Restrict who can push | Restringe atores que podem atualizar a branch, sujeitos aos demais gates. | Na proteção tradicional, disponível em repos públicos de organização Free e em repos de organizações Team ou Enterprise Cloud. Pode impedir automações necessárias. | Use em organização se houver responsáveis definidos. No IIC pessoal, baseie o controle em PR obrigatório e acesso mínimo. |
| Do not allow bypassing | Aplica a proteção clássica a administradores e papéis com capacidade de bypass. Rulesets têm lista própria de bypass. | Pode bloquear operações urgentes até regularizar o gate; editar a regra continua sendo uma ação administrativa. | Ative na base. Registre alterações administrativas e seu motivo. |
| Allow force pushes | Permite reescrita da referência protegida para os atores configurados. | ⚠ Pode remover commits do histórico visível da base e romper clones e PRs. Outras regras continuam aplicáveis. | Mantenha desmarcado na base. |
| Allow deletions | Permite exclusão da branch abrangida, sujeita a outras restrições. | ⚠ Remove a referência e pode interromper automações e PRs dependentes. | Mantenha desmarcado na base. Políticas para features podem ser distintas. |

**Planos e alcance.** No GitHub.com, proteção clássica e rulesets de branch estão disponíveis em repositórios públicos no Free, inclusive Free para organizações, e em públicos e privados nos planos Pro (pessoal), Team e Enterprise Cloud conforme o tipo de conta. GitHub Enterprise Server possui documentação por versão. Organizações em planos compatíveis podem impor rulesets em vários repos; recursos avançados como fila, avaliação de regras e push rulesets têm requisitos específicos de plano, visibilidade e propriedade. Confirme o que aparece para o repositório efetivo antes de depender de um recurso. [Protected branches](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches/about-protected-branches) · [Rulesets](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-rulesets/about-rulesets) · [Regras disponíveis](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-rulesets/available-rules-for-rulesets)

A **merge queue** é oferecida em repositórios públicos de organização e em repositórios privados de organização Enterprise Cloud. O IIC é um repositório pessoal no caso consultado. [Disponibilidade de merge queue](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/configuring-pull-request-merges/managing-a-merge-queue)

### Alternativa com Rulesets

1. No repositório de treinamento, abra **Settings → Rules → Rulesets → New branch ruleset**. Dê um nome que identifique a finalidade e selecione a branch padrão ou o padrão exato `master` em **Target branches**.
2. Habilite bloqueio de force push, restrição de exclusão, PR e checks obrigatórios. No bloco de PR, configure zero aprovações no perfil individual. Deixe a lista de bypass vazia se a política deve alcançar todos os atores. Selecione o contexto do job pelo procedimento abaixo.
3. Salve com enforcement **Active** para aplicar. Se estiver migrando uma proteção existente, compare os controles e valide a regra nova antes de retirar uma clássica equivalente. Regras ativas podem se acumular durante a transição.
4. Volte ao PR de teste e confira as condições exibidas. Se algo faltar, revise **Target branches**, enforcement, bypass e regras herdadas antes de editar. [Configuração de rulesets](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-rulesets/creating-rulesets-for-a-repository)

### Tornar obrigatório o check certo

1. Em **Checks**, confirme a revisão atual do PR, a fonte emissora e o nome exato exibido. O nome visível de `jobs.<id>.name` pode ser diferente do nome do workflow.
2. Abra **Details** e compare evento e SHA de origem do run ao PR. Em eventos `pull_request`, o runner geralmente testa um merge temporário do GitHub. Se a caixa indicar que os checks são para esse merge de teste, verifique o resultado dele. Uma execução manual antiga ou um push posterior em `master` não substitui essa evidência por si só.
3. Abra a regra da base, habilite os checks obrigatórios e selecione o **contexto estável emitido**, com a fonte esperada **GitHub Actions** quando disponível. A seleção requer que o check tenha sido bem-sucedido recentemente (a documentação indica os últimos sete dias). Você seleciona um contexto futuro da regra, não o ID de um run.
4. Teste em PR do laboratório com um novo commit. Confira o estado pendente enquanto roda e o sucesso após o resultado. Se o check sumir, verifique filtros de evento, branch, caminho, nomes duplicados e fonte. Um workflow pulado por filtro pode deixar o check esperado pendente; um job pulado por condição pode reportar sucesso para proteção. Use um gate final que avalie explicitamente os pré-requisitos se houver jobs dependentes. Se usar merge queue, o workflow exigido precisa também atender ao evento `merge_group`.

[Diagnóstico de checks obrigatórios](https://docs.github.com/en/pull-requests/how-tos/merge-and-close-pull-requests/troubleshooting-required-status-checks)

## 5. Laboratório 01

**Exemplo fictício.** Corrija uma mensagem genérica para uma orientação clara quando faltarem dados. Você vai criar o repositório `iic-github-lab`, usar uma feature, executar dois testes, abrir um PR, ver o CI e simular a aprovação bloqueante. Em seguida, ajuste a regra individual, integre com merge commit, apague a branch remota e valide o histórico. O [roteiro integral com 20 etapas](IIC_GitHub_Lab.md) contém arquivos Python, YAML e comandos para Bash.

## 6. Git no terminal

Na pasta de projetos, `git clone` cria o clone. Depois de entrar nele, comece pelas consultas abaixo. `status` mostra onde você está e o que mudou; `diff` mostra edições ainda não preparadas; `log` mostra os commits registrados.

```bash
git status --short --branch
git diff
git diff --cached
git log --graph --oneline --decorate --all -12
```

Em uma feature do laboratório, prepare somente os arquivos desejados, revise a staging area e publique a branch:

```bash
git add diagnosis.py test_diagnosis.py
git diff --cached
git commit -m "fix: melhora mensagem de diagnóstico"
git push -u origin fix/improve-diagnosis-message
```

Para consultar sintaxe completa, diretório, efeito local/remoto, validação e recuperação, use a [tabela de comandos](IIC_GitHub_Cheat_Sheet.md#comandos). ⚠ `git restore` pode descartar uma edição sem commit. `git reset --hard` pode descartar alterações e mover a branch. `git rebase` reescreve commits reaplicados. `git push --force` pode sobrescrever uma branch compartilhada. Para corrigir a base já publicada, crie um PR de reversão com `git revert`.

## 7. GitHub Actions e CI/CD

**CI**, integração contínua, valida mudanças com rotinas repetíveis à medida que são integradas. **CD** pode significar entrega contínua, com software pronto para publicação e possível aprovação manual, ou implantação contínua, com deploy automático após os gates. **Build** constrói um pacote, frontend ou imagem. **Teste** verifica um comportamento. **Deploy** coloca uma versão em um ambiente.

Um **workflow** é um arquivo YAML em `.github/workflows/`. O YAML descreve eventos, jobs e steps. A indentação define o agrupamento. **Runner** é a máquina que executa um job. O job pode combinar **actions** reutilizáveis (`uses`) e comandos de shell (`run`). `push` responde a atualizações de referências permitidas pelos filtros. `pull_request` inclui abertura, reabertura e atualização da ponta por padrão; filtros de branch nesse evento miram a base. `workflow_dispatch` permite disparo manual de um workflow disponível na branch padrão, escolhendo outra ref quando a interface e a configuração permitirem.

| Conclusão | O que verificar |
| --- | --- |
| `success` | A rotina terminou dentro das condições programadas. Confirme quais etapas e cenários executaram. |
| `failure` | Alguma condição ou step falhou. Abra a primeira falha relevante e leia a mensagem e o contexto anterior. |
| `cancelled` | Execução interrompida. Uma revisão mais nova pode ter substituído a antiga; confirme evento e SHA da nova. |
| `skipped` | Job ou step não executou por condição ou dependência. Se nem o workflow rodou devido a filtros, o check obrigatório pode ficar pendente. |

Em **Actions → workflow → run → job**, expanda os steps. No PR, **Checks → Details** leva ao registro relacionado. Com a permissão apropriada, **Re-run failed jobs** repete jobs falhos e dependentes pertinentes, e **Re-run all jobs** repete o run. Reexecutar conserva o SHA e a referência do evento original. Para testar a correção em novo SHA, publique o commit e acompanhe a nova execução. [GitHub Actions](https://docs.github.com/en/actions/about-github-actions/understanding-github-actions) · [Reexecutar workflows](https://docs.github.com/en/actions/managing-workflow-runs-and-deployments/managing-workflow-runs/re-running-workflows-and-jobs)

### Diagrama 4 — Processo de Actions

```mermaid
%%{init: {"theme":"base","themeVariables":{"background":"#ffffff"}}}%%
flowchart LR
  A["Push, PR ou manual"] --> B["Workflow YAML"]
  B --> C["Job no runner"]
  C --> D["Steps e logs"]
  D --> E["Check do commit"]
  D --> F["Artefatos do run"]
  classDef exec fill:#e0f2fe,stroke:#0369a1
  classDef out fill:#dcfce7,stroke:#15803d
  class A,B,C,D exec
  class E,F out
```

### O workflow real do IIC em `7e6eb16`

**Confirmado.** **IIC CI** reage a push em `master`, a `pull_request` e a disparo manual. Concede `contents: read`. A concorrência agrupa por ref e permite cancelar uma execução anterior daquela ref. O job `product`, **IIC — installed consumer and image**, usa `ubuntu-latest` com limite de 30 minutos. Segue a ordem do arquivo real. [ci.yml no commit](https://github.com/marcos-slima/integration-incident-copilot/blob/7e6eb16/.github/workflows/ci.yml) · [Run manual](https://github.com/marcos-slima/integration-incident-copilot/actions/runs/44866553570) · [Run do PR](https://github.com/marcos-slima/integration-incident-copilot/actions/runs/44871333614)

| Etapa | O que verifica ou prepara |
| --- | --- |
| `actions/checkout@v4` | Obtém o código da revisão do evento. No PR, o checkout padrão pode usar a ref do merge de teste. |
| Secret scanning | Baixa Gitleaks 8.21.2 e verifica a árvore presente usando a configuração do projeto, sem percorrer o histórico Git. Achados são redigidos no log; a etapa pode falhar. |
| `astral-sh/setup-uv@v5` | Prepara `uv` 0.13.4 e cache. |
| `actions/setup-node@v4` | Prepara Node 22 e cache npm associado ao lock do frontend. |
| Pacotes do sistema | Instala ferramentas de compilação e bibliotecas de sistema, incluindo SSL, FFI e SASL. |
| `uv sync --locked --python 3.12 --no-install-project` | Sincroniza dependências Python travadas sem instalar o produto a partir da árvore. Lock incompatível falha em vez de ser atualizado silenciosamente. |
| `npm ci --prefix frontend --ignore-scripts` | Instala a partir de `package-lock.json` sem scripts de instalação e falha na incompatibilidade com o manifesto. |
| `npm run lint` | Aplica regras de análise estática ao frontend. |
| `npm run typecheck` | Verifica tipos do frontend. |
| `npm run build` | Compila os assets da interface a incluir no pacote. |
| `uv run --no-sync ruff check ...` | Aplica lint aos módulos do IIC, testes e scripts listados. |
| `IIC_BUILD_REQUIRE_UI=1 uv build --wheel --no-sources --out-dir dist` | Gera o wheel exigindo a interface, sem usar as declarações de source do uv para o build. |
| `uv pip install --python .venv/bin/python --no-deps dist/integration_incident_copilot-*.whl` | Instala o artefato gerado na venv já resolvida sem recalcular dependências. O comando pertence ao uv. |
| `uv run --no-sync python -I scripts/quality_gate.py` | Executa o gate do produto em modo isolado de Python. O script verifica a fronteira com o core, incluindo imports via `app.sdk` e o canal de distribuição do frontend. |
| `uv run --no-sync python -I -m pytest ... -o pythonpath= ...` | Executa testes de consumidor e gera `dist/pytest.xml`. O modo isolado e o override de `pythonpath` ajudam a testar o produto instalado. |
| Compose configuration | Gera valores descartáveis no runner para validar expansão e sintaxe do Compose via `docker compose config --quiet`. |
| `docker build --build-arg PRELOAD_MODELS=0 -t iic-copilot:ci .` | Constrói a imagem de CI sem pré-carregar os modelos. |
| `uv run --no-sync python -I scripts/smoke_image.py iic-copilot:ci` | Sobe um contêiner local e verifica `/health`, assets da UI, respostas 401/422, pacote instalado, execução sem root e presença de migrations. Usa configuração descartável e desativa serviços externos. |
| `actions/upload-artifact@v4` | Envia `dist/` com nome `iic-wheels-${{ github.sha }}` e retenção de 30 dias. |
| Steps automáticos do runner | O GitHub prepara o job e executa ações de encerramento e limpeza após steps como checkout e setup. |

[Gate de consumidor](https://github.com/marcos-slima/integration-incident-copilot/blob/7e6eb16/scripts/quality_gate.py) · [Smoke test da imagem](https://github.com/marcos-slima/integration-incident-copilot/blob/7e6eb16/scripts/smoke_image.py)

A Plataforma é dona dos testes internos do `copilot-core`, `app.sdk` e dos componentes compartilhados. O CI do IIC valida o IIC como consumidor da versão instalada: importação e uso dos contratos, UI empacotada, gate, testes de produto e imagem. O CI aprovado do merge na `master` comprova aquela execução, com artefatos e cenários definidos pelo workflow. Para comprovar produção, use o registro do deploy e a identidade da imagem ou do pacote efetivamente em execução. [CI da Plataforma](https://github.com/marcos-slima/copilot-platform/blob/eef5b61/.github/workflows/ci.yml)

## 8. Governança dos três repositórios

**Recomendação.** Trate a branch padrão como linha de integração: `master` no IIC, `main` na Plataforma e no FISC. Trabalhe em branches pequenas, com commits descritivos e PR obrigatório. Exija CI de cada repositório. Em fluxo individual, revise o diff e documente em PR os testes e impactos. Exija terceiro quando houver equipe com cobertura ou obrigação formal. Bloqueie exclusão e force push da base, mantenha acesso mínimo e registre mudanças em regras.

| Responsável | Evidência esperada |
| --- | --- |
| Copilot Platform | Testes internos, contratos do `copilot-core`, `app.sdk`, `@copilot/core-ui` e bundle operacional; origem, versão e hash dos artefatos. |
| IIC | Configuração e composição próprias, testes como consumidor da dependência instalada, frontend, wheel, imagem e gates do produto. |
| FISC | Adoção explícita no próprio repositório, testes de consumidor e domínio fiscal, compatibilidade do pacote operacional e validação independente. |

Preserve a direção das dependências. O core não importa os produtos. Preserve os contratos HTTP/SDK 1.0 e de plugin 1.1 e as decisões da Plataforma. Na revisão, confira reranker mmarco, rule engine ativo, classificação determinística, MCP e correlação fail-closed e evidência independente de autoavaliação LLM. Prompts que mudaram exigem re-baseline real. Preserve IDs e hashes das regras e migrations. Rode o gate junto à suíte. O perfil DA-96 escopa a documentação operacional e delega o dropdown aos testes de contrato do produto.

### Adoção de dependência compartilhada

1. **Commit do core e CI da Plataforma.** Revise compatibilidade do contrato, gere artefato candidato em CI e registre o run e o SHA fonte. Na Plataforma, **Publish component** promove o artefato verificado de um run bem-sucedido na `main`, a partir do componente e do `run_id`.
2. **Release do componente.** Publique artefato versionado, URL, tag e digest de distribuição. Mantenha tags e assets publicados imutáveis. Core, UI, operações e produtos têm versões próprias.
3. **Atualização por produto.** Abra branch em cada consumidor afetado, confira pin, extras, URL, SHA-256 e source commit. Atualize `pyproject.toml`, `uv.lock` com uv e `shared-libraries.json` quando aplicável. Para UI, mantenha alinhado o lock npm. Confira o digest com os bytes vindos da release aprovada e investigue divergências antes de aceitar. Testes de contrato devem cobrir o que cada produto realmente consome.
4. **CI e PR do produto.** Rode suíte e gate localmente, publique a branch, abra PR e revise evidências do run associado. O GitHub pode executar CI remoto já na abertura do PR. Registre versões anteriores e novas, compatibilidade e plano de reversão. Integre quando os gates passarem.
5. **Release e deploy do produto.** Quando aprovados, publique versão própria e vincule tag, SHA, run e artefato. Um deploy posterior registra o ambiente e o digest que entrou em execução. Na recuperação, avalie também compatibilidade de configurações, migrações e dados.

**Confirmado.** IIC adotou core 1.5.0 e operações 1.0.2 no PR #31, mantendo UI 0.1.1 e o manifesto do IIC em 1.4.0. O PR #5 do FISC adotou os mesmos componentes em um fluxo próprio. A mudança compartilhada tem como referência o merge `eef5b61` da Plataforma. [Platform PR #3](https://github.com/marcos-slima/copilot-platform/pull/3) · [Core 1.5.0](https://github.com/marcos-slima/copilot-platform/releases/tag/core%2Fv1.5.0) · [Publicação da Plataforma](https://github.com/marcos-slima/copilot-platform/blob/eef5b61/.github/workflows/publish.yml) · [FISC PR #5](https://github.com/marcos-slima/fiscal-incident-support-copilot/pull/5)

**Segredos e hotfix.** Use dados fictícios no desenvolvimento e segredos com escopo mínimo para o ambiente que necessita deles. Exclua credenciais do histórico e logs; se uma credencial entrar no histórico, revogue ou rotacione e siga o processo de resposta do repositório. Para hotfix, derive da base ou da linha de release afetada, faça PR com teste focado e gates, publique versão de correção e vincule a evidência de deploy. Registre o motivo e a autoridade quando houver exceção formal. Preserve o histórico e use revert por PR para mudanças já integradas.

### Diagrama 7 — Do core ao IIC

```mermaid
%%{init: {"theme":"base","themeVariables":{"background":"#ffffff"}}}%%
flowchart TB
  subgraph P["Copilot Platform"]
    direction LR
    A["Commit do core"] --> B["CI da Plataforma"]
    B --> C["Release do componente"]
  end
  subgraph I["IIC consumidor"]
    direction LR
    D["Atualiza versão, lock e hash"] --> E["PR e CI do produto"]
    E --> F["Merge em master"]
    F --> G["Release do IIC"]
  end
  C --> D
  G --> H["Deploy registrado"]
  classDef plat fill:#e0f2fe,stroke:#0369a1
  classDef prod fill:#dcfce7,stroke:#15803d
  classDef env fill:#f3e8ff,stroke:#7e22ce
  class A,B,C plat
  class D,E,F,G prod
  class H env
```

## 9. Diagnóstico de erros

Comece pela operação que falhou e registre o ator, a base, o SHA atual e a mensagem completa. Textos parecidos podem vir de regras diferentes. A interface, as permissões e os estados dos checks variam com o repositório e a revisão.

| Mensagem | Causa provável | Como confirmar | Como corrigir | Como evitar |
| --- | --- | --- | --- | --- |
| Approval required | Falta review elegível ou válido. | Veja Reviews e regras efetivas. | Peça aprovação atual ou ajuste a política com autorização se o fluxo for individual. | Configure quantidade compatível com revisores disponíveis. |
| No reviewers available | A busca não encontrou pessoa ou equipe selecionável. | Confira filtro, convites, acesso e autor. | Solicite a um elegível ou ajuste política individual. | Mantenha papéis e cobertura atualizados. |
| No rulesets matched your search | Filtro, conjunto vazio ou nível errado. | Limpe filtro e veja Rulesets e Branches. | Encontre a política efetiva antes de editar. | Registre onde cada controle está configurado. |
| Resource not accessible by integration | Permissão efetiva insuficiente para o endpoint. | Verifique instalação, ator, endpoint e permissões aceitas. | Use conta autorizada com gates atendidos ou ajuste o acesso mínimo aprovado. | Revise permissões por operação ao integrar Apps. |
| Required status check is expected | Contexto obrigatório não foi reportado para a revisão avaliada. | Confira nomes, evento, fonte, SHA e filtros. | Faça emitir o check correto ou atualize a regra se o contexto mudou intencionalmente. | Mantenha nomes únicos e gatilhos adequados. |
| Checks have failed | Um ou mais resultados requeridos falharam. | Abra Details e leia logs da revisão. | Corrija a causa e publique novo commit; repita somente falhas transitórias adequadas. | Rode os testes locais relevantes e use lock. |
| Merge conflicts | Mudanças incompatíveis entre branches. | Leia a caixa do PR e `git status` durante o merge local. | Integre a base na feature, resolva, teste e publique. | Mantenha PRs pequenos e sincronize com a base. |
| Branch is out of date | A base avançou e o modo estrito exige atualização. | Compare SHAs e veja **Update branch**. | Atualize a feature e aguarde CI. | Atualize perto do merge; considere fila em alta concorrência. |
| Changes requested | Revisor pediu mudanças, possivelmente com poder de bloqueio. | Confira review e regras efetivas. | Responda, ajuste e solicite nova revisão. | Explique escopo e evidência no PR. |
| Review required from Code Owners | Caminhos alterados exigem aceite de dono. | Veja `CODEOWNERS` na base e o status do PR. | Peça review de pessoa ou equipe elegível. | Mantenha cobertura, acesso e substitutos. |
| Permission denied (publickey) | SSH não autenticou com uma chave aceita. | Confira `git remote -v` e `ssh -T git@github.com`. | Configure chave e agente SSH para a conta correta, ou use HTTPS com gerenciador. | Valide a autenticação antes de iniciar. |
| Authentication failed | HTTPS usou credencial ausente, expirada ou incorreta. | Confira conta, URL e gerenciador de credenciais. | Renove a autenticação suportada pelo GitHub. | Use integração de credenciais e evite colocar token na URL. |
| Non-fast-forward | A ref remota tem commits que o push sobrescreveria. | `git fetch origin` e `git log --left-right --oneline HEAD...@{upstream}` se houver upstream. | Integre a mudança remota pelo método acordado. | Sincronize antes de publicar trabalho compartilhado. |
| Protected branch update failed | Push direto ou outra atualização violou a política. | Leia a resposta do servidor e a proteção da ref. | Use feature e PR, satisfaça os gates indicados. | Desenvolva fora da base protegida. |
| Unable to merge pull request | Mensagem genérica para política, conflito, método, permissões ou revisão desatualizada. | Recarregue o PR, leia detalhes e confira o ator e o SHA. | Corrija a causa específica. | Confira condições e método antes de confirmar merge. |
| Workflow failed | YAML, ambiente, dependência ou step falhou. | Abra run e primeira etapa com erro. | Ajuste configuração ou código e teste o novo commit. | Trave dependências e confira o evento de disparo. |
| Merge queue required | A política exige fila de integração. | Veja regra efetiva e botão **Merge when ready** ou equivalente. | Adicione à fila e confira os checks do `merge_group`. | Configure os workflows obrigatórios para o evento de fila. |

### Diagrama 8 — Merge bloqueado

```mermaid
%%{init: {"theme":"base","themeVariables":{"background":"#ffffff"}}}%%
flowchart LR
  A["Leia a caixa de merge<br/>e confirme base e SHA"] --> B{"Tipo de bloqueio"}
  B -->|Review| C["Confira proteção e elegibilidade"]
  B -->|CI| D["Compare contexto, fonte e revisão"]
  B -->|Conflito ou base| E["Atualize a feature"]
  B -->|403| F["Confirme ator e permissões"]
  C --> G["Valide de novo no PR"]
  D --> G
  E --> G
  F --> G
  classDef task fill:#e0f2fe,stroke:#0369a1
  classDef gate fill:#fef3c7,stroke:#b45309
  class A,C,D,E,F,G task
  class B gate
```

## 10. Diagramas e draw.io

Os oito diagramas estão junto aos conceitos. Os blocos Mermaid são a origem versionável. Renderize no GitHub ou em um preview de Markdown com suporte a Mermaid. Para usar no draw.io, copie o conteúdo interno do bloco, abra **Arrange → Insert → Mermaid** e cole. Selecione **Diagram** para converter em formas editáveis ou **Image** para inserir o SVG gerado e preservar a edição via texto Mermaid no objeto. Salve o arquivo `.drawio` e confira as quebras de linha e legibilidade. Para compartilhar uma imagem, exporte em SVG ou PNG e preserve o Markdown como fonte. [Importação Mermaid no draw.io](https://www.drawio.com/docs/manual/mermaid/)

## 11. Perguntas frequentes e avaliação

| Pergunta | Resposta |
| --- | --- |
| Por que evitar desenvolver diretamente na master? | A branch principal deve representar integração deliberada. A feature permite testar o trabalho incompleto antes de atualizar a base. |
| Qual a vantagem da branch? | O ponteiro da sua linha de trabalho avança sem mover a base. Colegas e automações podem avaliar a proposta em paralelo. |
| Por que criar PR quando trabalho sozinho? | Para comparar o diff, executar checks associados à revisão, registrar decisões e manter evidência da integração. |
| Por que o CI passou e o merge continuou bloqueado? | O check e a aprovação humana são requisitos distintos, além de outros gates possíveis. |
| Por que o GitHub exigiu revisor? | A interface aplicou a política de aprovação da base, encontrada na proteção tradicional segundo o relato. |
| Por que não havia revisores disponíveis? | O seletor não exibiu candidatos. O contexto individual e a impossibilidade de autoaprovação explicam o bloqueio; a lista histórica de colaboradores não foi confirmada. |
| Por que olhar Branch protection além de Rulesets? | São mecanismos diferentes e podem coexistir. A proteção tradicional fica em **Settings → Branches**. |
| Por que a integração recebeu HTTP 403? | A mensagem indica permissão insuficiente para a operação da API. A concessão exata ausente não está documentada no caso. |
| Qual a diferença entre merge commit e commit comum? | Um merge commit registra múltiplos pais; um commit comum geralmente tem um pai. O commit inicial tem zero. |
| Por que excluir a feature após o merge? | Para retirar uma referência de trabalho encerrada. No merge do IIC, os commits continuam alcançáveis pela base. |
| Posso recuperar uma branch excluída? | Sim, se o commit ainda estiver acessível e você tiver permissão. Use **Restore branch** quando oferecido ou recrie a ref a partir do SHA. |
| E se alguém atualizar master durante meu trabalho? | Faça fetch e compare. Integre a base à feature quando preciso, resolva conflitos e valide o novo estado. |
| Como desfazer alteração incorreta? | Para edição local, compare e escolha se quer restaurar o arquivo. Para commit publicado, faça revert em uma branch e abra PR. |
| Como recuperar um merge problemático? | Confirme os pais e reverta com o pai da base como linha principal. Teste e integre a reversão por PR. Avalie separadamente o ambiente implantado. |
| Como sei em qual branch estou? | `git branch --show-current` e `git status -sb`. Se o nome vier vazio, examine se está em detached HEAD. |
| Como sei qual commit está em produção? | Cruze inventário ou manifesto do deploy, SHA ou tag da release e digest da imagem ou pacote em execução. A ponta da base pode avançar sem um deploy. |

### Exercício de revisão

1. Você fez commit e o GitHub não mostra a mudança. Qual estado deve conferir antes de agir?
2. Qual comando mostra o que será incluído no próximo commit?
3. Em um PR da feature para `master`, qual é a base? O que acontece ao dar push para a feature?
4. Qual a diferença entre o run manual `44866553570` e o run `44871333614`?
5. Um check obrigatório está verde para um SHA anterior. O que você verifica?
6. Há um autor, nenhum outro revisor e uma aprovação obrigatória. Qual ajuste preserva PR e CI em um projeto individual sem obrigação formal?
7. Onde pesquisar uma proteção se a lista de Rulesets não mostrar uma regra ativa?
8. A integração consegue ler o PR e o merge dá 403. Qual diagnóstico vem primeiro?
9. Um merge incorreto chegou à `master`. Como preservar a trilha de auditoria?
10. A Plataforma publicou nova versão do core. Quais eventos precisam ocorrer para comprovar que essa versão roda no IIC?

### Gabarito comentado

1. Confira `git log -1`, `git branch --show-current` e `git remote -v`. Se o commit está na feature local correta, publique-a e compare o SHA no GitHub.
2. `git diff --cached`. Ele compara o índice com HEAD. Mudanças ainda fora do staging aparecem com `git diff`.
3. `master` é a base. O push atualiza a referência remota da feature e pode atualizar o PR. A base só muda com uma operação própria de integração.
4. O primeiro foi manual, antes do PR. O segundo foi disparado pelo PR. Ambos registram `7e6eb16` como SHA de origem.
5. Abra o check do PR atual, confirme revisão avaliada, contexto, fonte e evento. Se houver um merge temporário de teste, confira o resultado associado.
6. Mantenha PR e checks obrigatórios e retire a exigência de aprovação externa na regra efetiva, com autorização administrativa. Revise o diff no próprio PR.
7. Em **Settings → Branches**, procure o padrão que atinge a base. Confira filtros e escopo de Rulesets, inclusive regras herdadas.
8. Identifique a credencial e o endpoint. Compare as permissões concedidas à instalação/token com as exigidas pela API. Depois avalie gates para o ator autorizado.
9. Crie uma branch de correção, confira os pais, reverta o merge com o pai da base como linha principal e integre a reversão por PR após CI.
10. Adote a versão no manifesto e locks do IIC, valide no CI do produto, integre por PR e vincule release ao deploy realizado. Confira o digest em execução para ter evidência do ambiente.
