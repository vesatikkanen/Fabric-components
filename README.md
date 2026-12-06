# Fabric Components

A collection of Microsoft Fabric helpers — notebooks, scripts and small tools — that add
functionality Fabric does not ship out of the box, or that make an existing feature easier to use.

Each component is self-contained: it documents what it does, what it needs, and how to run it. Copy
the one you need into your workspace, or import it from this repository.

## Contents

| Component | Type | What it does |
|---|---|---|
| [SQL endpoint metadata sync upgrade](#sql-endpoint-metadata-sync-upgrade) | Notebook | Audits the SQL analytics endpoints of one or more workspaces and upgrades the legacy ones to the v2 external-table metadata sync architecture. |

---

## SQL endpoint metadata sync upgrade

[`Notebooks/SQL endpoint metadata sync upgrade.ipynb`](./Notebooks/SQL%20endpoint%20metadata%20sync%20upgrade.ipynb)

Fabric is migrating SQL analytics endpoints from the **v1 regular-table** architecture to the **v2
external-table** architecture. The migration is exposed as a preview REST API, which means there is
no portal button to see which endpoints are still on v1, whether they are ready, or to convert them.

This notebook does all three, one cell at a time, so every step can be inspected before the next one
runs.

### What it does

| Cell | Step | API |
|---|---|---|
| 2 | Set the workspace names | — |
| 3 | Normalize the parameter into a list | — |
| 4 | Acquire a token and define the REST helpers | — |
| 5 | Resolve the workspace names to ids | `GET /v1/workspaces` |
| 6 | List the SQL analytics endpoints | `GET /v1/workspaces/{workspaceId}/sqlEndpoints` |
| 7 | Read the sync architecture version of each endpoint | `GET .../sqlEndpoints/{itemId}/metadataSyncMigrationStatus` |
| 8 | Keep only the legacy (`V1`) endpoints | — |
| 9 | Readiness assessment (blockers, eligible tables) | `POST .../preflightMetadataSyncUpgrade` |
| 10 | Split into ready and blocked | — |
| 11 | Upgrade the endpoints that are ready | `POST .../upgradeMetadataSync` |
| 12 | Verify the new version | `GET .../metadataSyncMigrationStatus` |

Cells 1–10 are read-only. **Cell 11 is the only one that changes anything**, and it is guarded by
`DRY_RUN`.

### Parameters

Cell 2 holds the only input:

```python
workspace_names = [
    "Fabric CICD - dev",
]
```

- A list of workspace **display names**.
- A single string, or a comma-separated string, also works — it is normalized in cell 3.
- A name that does not resolve (missing, or ambiguous) is reported and skipped; it does not abort
  the run. An empty list raises immediately.

### Running it

1. Open the notebook in a Fabric workspace with a Spark-capable capacity.
2. Edit `workspace_names` in cell 2.
3. Run cells in order, top to bottom.
4. Read the frames each cell returns:
   - `status_df` — every endpoint and its current sync version.
   - `preflight_df` — readiness per legacy endpoint, with the corrective action for each blocker.
   - `READY` / `BLOCKED` — the split.
   - `upgrade_df` — the outcome of the upgrade.
   - `verify_df` — the version of every endpoint after the run.
5. When the preflight looks right, set `DRY_RUN = False` in cell 11 and run it again.

### Permissions

| Call | Needs |
|---|---|
| List endpoints, read the version | read on the endpoint item |
| Preflight, upgrade | **write** on the endpoint item |

The notebook authenticates with `notebookutils.credentials.getToken` for the Fabric audience, so it
runs as the identity that executes the notebook. A service principal is supported by the preflight
and upgrade APIs.

### How the version is read

`syncArchitectureVersion` is `V1` (regular tables) or `V2` (external tables). While a migration is
running the field stays at the **source** version and only flips when the migration reaches a
terminal state. An endpoint that reports `V1` **and** a non-empty `itemMigrationDirection` is
therefore *in progress*, not *waiting* — the notebook skips those instead of queueing a second
migration.

### Long running operations

Preflight and upgrade are LROs. The service answers `202` with `x-ms-operation-id` (and `Location`);
the notebook polls `/v1/operations/{id}` until the state is `Succeeded` or `Failed`, then reads
`/v1/operations/{id}/result`. A synchronous `200` carrying the result inline is handled too.

### Notes and limitations

- **Preview.** Metadata sync migration is a preview feature; the API surface may change.
- An endpoint with blockers is left untouched. The blocker's `correctiveAction` is surfaced in the
  `Note` column so it can be fixed and the preflight re-run.
- `LockConflict` is the expected error when another lock-holding operation is running on the
  endpoint.
- The upgrade converts tables from the v1 regular-table architecture to v2 external tables. Run it
  against a non-production workspace first.

### Reference

- [Upgrade existing SQL analytics endpoints with the new metadata sync upgrade APIs (Preview)](https://community.fabric.microsoft.com/blog/fbc_fabricupdatesblogs/upgrade-existing-sql-analytics-endpoints-with-the-new-metadata-sync-upgrade-apis/5446936)
- [Fabric REST API specification — `sqlEndpoint`](https://github.com/microsoft/fabric-rest-api-specs/tree/main/sqlEndpoint)

---

## Contributing

Each component lives in its own folder under the matching type (`Notebooks/`, `Scripts/`, …) and is
listed in the table at the top of this file. A component is expected to document:

- what it does and which Fabric feature or API it uses,
- its parameters and permissions,
- how to run it, and what it changes,
- anything destructive, behind an explicit opt-in.

## License

Source-available, not open source. See [LICENSE.md](./LICENSE.md) for the full terms.

In short: you may read, build, run and modify the code for your own use. You may not redistribute
it, bundle it into another product, or sell or sublicense it. Consulting companies and system
integrators may deploy it on behalf of their customers, but that does not permit redistributing the
code itself.
