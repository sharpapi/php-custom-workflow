# Changelog

## 1.1.0 - 2026-12-23

- Allow Guzzle 8 (`guzzlehttp/guzzle` `^7.8.2|^8.0`), so the package installs in a new Laravel 13 app without downgrading Guzzle.
- Docs: added a Links section with the product page, related APIs and the company behind SharpAPI.

## 1.0.0 - 2026-02-20

- Initial release
- `listWorkflows()` — list user's workflows, paginated
- `describeWorkflow()` — get workflow metadata and parameter schema
- `executeWorkflow()` — execute JSON or form-data workflows
- `validateAndExecute()` — client-side validation before execution
- `PayloadValidator` — mirrors server-side validation for JSON and form-data modes
- DTOs: `WorkflowDefinition`, `WorkflowParam`, `WorkflowListResult`
- Enums: `InputMode`, `ParamType`
