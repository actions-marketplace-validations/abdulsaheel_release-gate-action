# Release Gate GitHub Action

A GitHub Action that blocks workflow execution until a deployment approval is granted via the **Release Gate API**.

The action creates an approval request, continuously polls its status, and only allows the workflow to continue once the approval has been explicitly approved.

---

## Overview

This action enables manual release gating for CI/CD pipelines by introducing an external approval step that integrates cleanly with GitHub Actions.

---

## Capabilities

* Creates an approval request in Release Gate
* Associates approvals with:

  * Repository
  * Commit SHA
  * GitHub Actions run
* Polls the approval endpoint
* Blocks workflow execution while the approval is in a `PENDING` state
* Continues execution only when the approval is `APPROVED`
* Fails the workflow when the approval is:

  * `REJECTED`
  * `EXPIRED`

> **Note**
> This action does not implement any timeout logic.
> Approval expiration and state transitions are fully managed by the backend service.

---

## Approval Lifecycle

```
PENDING   →   APPROVED   →   Workflow continues
PENDING   →   REJECTED   →   Workflow fails
PENDING   →   EXPIRED    →   Workflow fails
```

---

## Inputs

| Name       | Required | Description                                                     |
| ---------- | -------- | --------------------------------------------------------------- |
| `base_url` | Yes      | Release Gate base URL (e.g. `https://release-gate.example.com`) |
| `token`    | Yes      | Release Gate API bearer token                                   |

---

## Required Secrets

Configure the following secrets in your repository:

* `RELEASE_GATE_URL`
* `RELEASE_GATE_TOKEN`

---

## Usage Example

```yaml
name: Deploy with Release Gate

on:
  workflow_dispatch:

jobs:
  deploy:
    runs-on: ubuntu-latest

    steps:
      - uses: abdulsaheel/release-gate-action@v1
        with:
          base_url: ${{ secrets.RELEASE_GATE_URL }}
          token: ${{ secrets.RELEASE_GATE_TOKEN }}

      - name: Deploy to production
        run: |
          echo "Deploying to production..."
```

The deployment step executes only if the approval is granted.

---

## Internal Flow

1. Sends a `POST /approvals` request containing:

   * Repository name
   * Commit SHA
   * Commit message
   * GitHub Actions run ID
   * Link to the workflow run
2. Extracts the approval identifier from the response
3. Polls `GET /approvals/{id}` at a fixed interval
4. Reacts to the approval status:

   * `PENDING`: continue polling
   * `APPROVED`: exit successfully
   * `REJECTED` or `EXPIRED`: fail the workflow

---

## Workflow Cancellation

If the GitHub workflow is cancelled:

* Polling stops immediately
* The approval remains unchanged
* Backend expiration rules continue to apply

---

## Versioning

This action follows semantic versioning.

Recommended usage:

```yaml
uses: abdulsaheel/release-gate-action@v1
```
