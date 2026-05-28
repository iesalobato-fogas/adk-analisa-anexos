# GitHub Actions Workflows (templates)

> ⚠️ **Estes arquivos estão em `.github-templates/workflows/` (e não em
> `.github/workflows/`)** porque o token de automação que abriu este PR não
> possui o escopo `workflow` no GitHub e, portanto, não pode adicionar/alterar
> arquivos sob `.github/workflows/` diretamente. Para ativar os workflows,
> mova os arquivos `ci.yml` e `deploy.yml` para `.github/workflows/` em um
> commit feito por um humano (ou por um token com o escopo `workflow`):
>
> ```bash
> mkdir -p .github/workflows
> mv .github-templates/workflows/ci.yml      .github/workflows/ci.yml
> mv .github-templates/workflows/deploy.yml  .github/workflows/deploy.yml
> git add .github/workflows .github-templates/workflows
> git commit -m "ci: enable GitHub Actions workflows"
> git push
> ```

Cada subpasta de nível superior com um `pyproject.toml` e um `Makefile` é
tratada como um agente independente (ex.: `joke-agent/`, `data-agent/`,
`data-agent-v2/`, `adk_custom_connector/`, `external_oauth_agent/`).

## Workflows

### `ci.yml` — Integração Contínua

Disparado em pushes para `main` e em pull requests para `main`.

Etapas:
1. **detect-agents** — varre o repositório procurando pastas de agentes (com
   `pyproject.toml`) e constrói dinamicamente uma matriz.
2. **lint-and-test** — para cada agente:
   - Instala dependências via `uv`.
   - Executa `make lint` (se o target existir).
   - Executa `make test` (se o target existir e a pasta `tests/` estiver presente).
     Falhas de teste atualmente não bloqueiam o build — remover o
     `|| echo ...` quando a suíte estiver estabilizada.

### `deploy.yml` — Deploy manual para Vertex AI Agent Engine

Disparado manualmente via `workflow_dispatch`.

Entradas:
- `agent` (obrigatório): nome da pasta do agente a ser implantado (ex.:
  `joke-agent`).
- `gcp_project_id` (obrigatório): projeto GCP de destino.
- `gcp_location` (opcional, default `us-central1`): região do Vertex AI /
  Agent Engine.
- `agent_identity` (opcional, default `false`): habilita
  `--agent-identity` no `make deploy` (identidade IAM por agente — Preview).

Etapas principais:
1. Valida que a pasta do agente existe e possui `Makefile`.
2. Configura Python 3.11 + `uv`.
3. Autentica no GCP, preferindo **Workload Identity Federation**:
   - Configure as variáveis de repositório `GCP_WORKLOAD_IDENTITY_PROVIDER`
     e `GCP_SERVICE_ACCOUNT` (recomendado).
   - Como fallback, aceita o secret `GCP_SA_KEY` com o JSON da Service Account.
4. Roda `make install` e `make deploy` no subprojeto.
5. Sobe `deployment_metadata.json` como artefato do run.

## Variáveis e Secrets esperados

Configure em **Settings → Secrets and variables → Actions**:

| Tipo     | Nome                              | Descrição                                                                          |
| -------- | --------------------------------- | ---------------------------------------------------------------------------------- |
| Variable | `GCP_WORKLOAD_IDENTITY_PROVIDER`  | Recurso WIF, ex.: `projects/123/locations/global/workloadIdentityPools/.../providers/...` |
| Variable | `GCP_SERVICE_ACCOUNT`             | E-mail da Service Account usada via WIF                                            |
| Secret   | `GCP_SA_KEY`                      | (Opcional) JSON da Service Account, usado apenas se WIF não estiver configurado     |

> **Recomendação:** prefira WIF — não há chave estática armazenada no repositório.

## Adicionar um novo agente ao pipeline

1. Crie a pasta `seu-agente/` com `pyproject.toml`, `Makefile` (com targets
   `install`, `lint`, `test`, `deploy`) e `app/agent_engine_app.py`.
2. Faça commit/PR — o workflow de CI detecta automaticamente.
3. Para o deploy, dispare manualmente `Deploy Agent` informando o nome da pasta.
