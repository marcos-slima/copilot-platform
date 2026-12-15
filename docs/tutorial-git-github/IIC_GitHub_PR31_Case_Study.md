# Estudo de caso do PR #31 do Integration Incident Copilot

[Voltar ao tutorial](IIC_Git_GitHub_DevOps_Tutorial_Completo.md) · [Reproduzir no laboratório](IIC_GitHub_Lab.md)

**Confirmado** indica que há metadados, diff ou eventos do GitHub. **Relatado** indica observações da sessão reproduzidas na solicitação. **Inferência** indica uma explicação compatível com os registros disponíveis.

## Cronologia de 21 de novembro de 2026

Horários de São Paulo (UTC−03:00). Para execuções, o último horário é a atualização registrada do run.

| Horário | Evidência | Acontecimento |
| --- | --- | --- |
| 01:30:41 | Confirmado | O commit `7e6eb16` registra a composição explícita MCP/A2A e a adoção dos componentes compartilhados. [Commit](https://github.com/marcos-slima/integration-incident-copilot/commit/7e6eb167a400f8b2bc916eb7ee53ec73984b8661) |
| 01:31:50–01:35:14 | Confirmado | Execução manual (`workflow_dispatch`) para o SHA `7e6eb16` na branch `codex/activate-composed-agent-interfaces`. O job terminou com sucesso antes da abertura do PR. [Run 44866553570](https://github.com/marcos-slima/integration-incident-copilot/actions/runs/44866553570) |
| 02:32:06 | Confirmado | Abertura do PR #31, da branch de desenvolvimento para `master`. A API registra um commit e seis arquivos alterados. [PR #31](https://github.com/marcos-slima/integration-incident-copilot/pull/31) |
| 02:32:12–02:35:43 | Confirmado | Nova execução bem-sucedida, agora disparada por `pull_request`. O SHA de origem do run continuava `7e6eb16`. [Run 44871333614](https://github.com/marcos-slima/integration-incident-copilot/actions/runs/44871333614) |
| Antes do merge | Relatado | A tentativa de merge pela integração conectada ao ChatGPT recebeu HTTP 403, `Resource not accessible by integration`. O horário, a credencial e o detalhe da concessão ausente não foram verificados. |
| Antes do merge | Relatado | A interface exibiu `Approval required`. Ao procurar quem revisar, exibiu `No reviewers available`. A consulta inicial de Rulesets exibiu `No rulesets matched your search`. A exigência foi localizada em **Settings → Branches**, na proteção tradicional. |
| Antes do merge | Relatado | A exigência de aprovação foi ajustada para o fluxo individual, com preservação da proteção e dos controles de CI segundo o relato. A interface liberou **Merge pull request**. |
| 02:57:40 | Confirmado | A timeline registra `merged` por `marcos-slima`. O merge commit `a488425` tem dois pais, `a26c889` (base anterior) e `7e6eb16` (alteração). A API de reviews retornou lista vazia na consulta. [Timeline da API](https://api.github.com/repos/marcos-slima/integration-incident-copilot/issues/31/timeline) · [Merge commit](https://github.com/marcos-slima/integration-incident-copilot/commit/a48842553f1737992285b0d509603157851d35f0) |
| 02:57:42–03:01:46 | Confirmado | O push do merge na `master` disparou CI bem-sucedido para `a488425`. [Run 44873268210](https://github.com/marcos-slima/integration-incident-copilot/actions/runs/44873268210) |
| 03:00:04 | Confirmado | Evento `head_ref_deleted`; a busca atual também não retornou a branch. O evento registra uma conta, mas não identifica se houve clique manual ou exclusão automática. [Timeline da API](https://api.github.com/repos/marcos-slima/integration-incident-copilot/issues/31/timeline) |

## O que entrou na master

O produto passou a compor explicitamente suas interfaces MCP (ferramentas expostas a clientes) e A2A (interface para comunicação entre agentes) usando `app.sdk`. O PR atualizou o `copilot-core` de 1.4.1 para 1.5.0 em `pyproject.toml`, `uv.lock` e no manifesto `shared-libraries.json`. O pacote operacional passou de 1.0.1 para 1.0.2 no manifesto. O `@copilot/core-ui` permaneceu em 0.1.1. URL, versão e SHA-256 do artefato precisam concordar. O manifesto do **produto** continuou em 1.4.0. [Arquivos do PR](https://github.com/marcos-slima/integration-incident-copilot/pull/31/files)

## Bloqueios e decisão

- **Aprovação pendente.** O ajuste relatado e o merge sem reviews retornados são compatíveis com a retirada da exigência no fluxo individual. O número exato de aprovações antes da edição, os demais controles antes e depois e os nomes dos checks obrigatórios não puderam ser confirmados. A consulta à branch mostrou `protected: true`; a leitura dos detalhes administrativos devolveu 403. CI executado com sucesso e CI configurado como obrigatório são fatos diferentes. [Branch](https://api.github.com/repos/marcos-slima/integration-incident-copilot/branches/master)
- **Sem revisores oferecidos.** A mensagem indica que o seletor não ofereceu uma opção elegível naquela consulta. O contexto individual e a impossibilidade de autoaprovação explicam o bloqueio descrito. O quadro histórico de colaboradores, permissões e filtros permanece sem confirmação. A lista vazia de reviews é evidência sobre o PR, não sobre todos os usuários do repositório.
- **Busca de Rulesets.** O resultado relatado vale para aquela busca. A API retornou posteriormente o ruleset `partners` com enforcement `disabled`. O resultado atual é compatível com a descoberta de uma proteção tradicional, mas não reconstitui os filtros ou estados naquele instante. [Rulesets do repositório](https://api.github.com/repos/marcos-slima/integration-incident-copilot/rulesets)
- **403 da integração.** A tentativa de escrita relatada é compatível com permissão efetiva insuficiente para o endpoint. O conector consegue ler PRs e runs; isso demonstra acesso aos recursos consultados. O 403 obtido agora ao ler a proteção é de **outro endpoint**. A liberação do botão no navegador diz respeito às regras avaliadas para aquela conta. Nenhuma nova tentativa de merge pelo conector foi feita. [Diagnóstico oficial da API](https://docs.github.com/en/rest/using-the-rest-api/troubleshooting-the-rest-api)

Para reconstruir o próximo caso, registre o SHA da branch, link do PR, evento e SHA de cada run, motivo exibido na caixa de merge, proteção efetiva antes e depois e evento final da timeline. Registre o método de merge e o SHA resultante. Vincule release e deploy somente quando houver registros próprios desses eventos.
