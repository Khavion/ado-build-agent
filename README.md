# ado-build-agent

Runs a temporary Azure Pipelines self-hosted agent on a GitHub-hosted Ubuntu runner.

New Azure DevOps organizations start without hosted parallelism, so this workflow registers an agent in a self-hosted pool for a fixed window and removes it when the window ends.

## Use

1. Add two repository secrets: `ADO_ORG_URL` (for example `https://dev.azure.com/your-org`) and `ADO_PAT` (a personal access token with Agent Pools: Read & manage).
2. Create the agent pool in Azure DevOps (Organization settings > Agent pools).
3. Run the **ADO self-hosted agent** workflow from the Actions tab, choosing the pool and how many minutes it stays online.
4. Queue the Azure pipeline while the agent is online.
