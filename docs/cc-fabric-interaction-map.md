# How Claude Code interacts with the Fabric solution

**Layers:** a **skill** is a playbook that tells CC which tool to use and what rules apply. An
**MCP server** or **CLI** is what CC actually calls; each server exposes individual **MCP tools**,
and each tool wraps one API call. An **endpoint** is the Fabric API that tool reaches over HTTPS.

**Endpoints:** Fabric REST (items, jobs, Git status) · Power BI REST (refresh, DAX queries) ·
XMLA (tabular model; semantic models only) · Livy (Spark sessions) · OneLake (files and Delta
tables) · Git over HTTPS to ADO (item definitions, which Fabric pulls in on Update All).

**Rule:** git is how every definition gets written. MCP tools and CLIs only run, read and validate.

| Fabric item | Write / author (how) | CC skill | MCP server | Run · read · validate (MCP tool / CLI / app) | Endpoint | Notes |
|---|---|---|---|---|---|---|
| Workspace | Pat, Fabric UI | — | `ms-fabric-mcp-server` | `list_workspaces`<br>`list_items`<br>`get_git_status` | Fabric REST | [1] |
| Semantic model (service ops) | Local TMDL files → git → Update All | `dax-smoke-test` (G) | `ms-fabric-mcp-server` | `refresh_semantic_model`<br>`execute_dax_query`<br>`get_semantic_model_details` | Power BI REST | [2] |
| Semantic model (tabular / XMLA) | Local TMDL files → git → Update All | `tmdl-model-edit` (R)<br>`dax-smoke-test` (G) | `powerbi-modeling-mcp` | `connection_operations` (ConnectFabric)<br>`dax_query_operations`<br>read-only `model_operations` | XMLA | [3] |
| Warehouse (tables, procs) | Authoring notebook + item definition in the repo folder `2_dev/`, same commit; promoted by the deployment pipeline | `warehouse-dml` (G)<br>`livy-notebook-ops` (G) | `ms-fabric-mcp-server` | `livy_run_statement`: OneLake Delta path counts<br>`synapsesql` catalog | Livy; OneLake | [4] |
| Lakehouse | Notebooks and pipelines write the data | `livy-notebook-ops` (G) | `ms-fabric-mcp-server` | `list_lakehouse_files` (Files/)<br>`livy_run_statement` `SHOW TABLES` (Tables/)<br>`inspect_onelake` | Livy; OneLake | [5] |
| Notebook | Local notebook files in git | `livy-notebook-ops` (G) | `ms-fabric-mcp-server` | `run_on_demand_job`<br>`get_notebook_driver_logs`<br>`diagnose_notebook_run` | Fabric REST | [6] |
| Data pipeline | Local `pipeline-content.json` in git | `pipeline-authoring` (G) | `ms-fabric-mcp-server` (plus `az rest` CLI) | `run_on_demand_job`<br>`get_pipeline_activity_runs`<br>`az rest` queryactivityruns | Fabric REST | [7] |
| Report | PBIR files in `2_dev/5_Reports/`, via the `powerbi-report-author` CLI and PBID | `powerbi-report-authoring` (P)<br>`powerbi-report-management` (P) | — (CLI only) | `powerbi-report-author validate`<br>PBID check<br>`az rest` for workspace reads | Local; Fabric REST | [8] |
| Git / ADO | CC commits; Pat pushes | `fabric-deploy` (C) | — | `git status` / `log` | Git over HTTPS (ADO) | [9] |
| Deployment pipeline (Dev→Test→Prod) | Pat, Fabric UI | — | `ms-fabric-mcp-server` (checks only) | `livy_run_statement` row counts after deploy | Fabric UI | [10] |

**Skill origin:**

- **(R)** Repo skill: `.claude/skills/` in this repo; tracked and published to the GitHub mirror.
- **(C)** Repo slash command: `.claude/commands/` in this repo; tracked.
- **(G)** Global skill: `~/.claude/skills/` on Pat's machine (the `claude-config` ADO repo); not in
  this repo, available in every project.
- **(P)** Plugin skill: from the `powerbi-authoring` plugin (skills-for-fabric marketplace),
  enabled for this project only via `.claude/settings.json` (2026-11-02).

**Notes:**

1. **Workspace:** Update All is manual and Pat's.
2. **Semantic model (service ops):** Refresh frames Direct Lake after a deploy; DAX queries run against the deployed model. Not confirmed: that `execute_dax_query` calls the Power BI REST `executeQueries` API is inferred.
3. **Semantic model (tabular / XMLA):** Model writes are blocked (`model_operations` and `database_operations` are ask) because they drift from git.
4. **Warehouse (tables, procs):** CC has **no direct SQL connection** (no TDS).
5. **Lakehouse:** SQL analytics endpoint is read-only.
6. **Notebook:** Exit value shows in driver logs; match Fabric's formatting.
7. **Data pipeline:** Only `az rest` shows resolved activity inputs.
8. **Report:** Never edit in the Fabric web UI.
9. **Git / ADO:** `git push` is denied for CC.
10. **Deployment pipeline (Dev→Test→Prod):** A Warehouse deploy can wipe tables.
