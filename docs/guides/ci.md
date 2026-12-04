# Running tfp in CI

tfp works in CI the same way it does at your desk. A few things differ when
there's no terminal and no one to answer questions.

## Install

```sh
pip install tf-project       # or: uv tool install tf-project
```

You also need Terraform (or OpenTofu) on `PATH`, plus the CLIs your secrets
and backends use: `op`, `az` or `aws`.

## Pick the slot explicitly

Don't rely on `tfp use` in CI. Name the slot on each command, or once for the
whole job:

```sh
tfp -s prod plan
```

```sh
export TFP_SLOT=prod
tfp plan
```

A fresh checkout has no slots set up yet, so start the job with `tfp use` (or
`tfp -s <slot> init`). That runs `terraform init` for the slot. Since CI starts
empty each time, every job initialises from scratch.

## Plan and apply in the same job

`tfp plan` saves the plan under `tmp_dir`, and `tfp apply` applies only that
saved plan. So run both in the same job:

```sh
tfp -s dev plan
tfp -s dev apply
```

Don't upload `tmp_dir` as a build artifact to pass the plan between jobs. Saved
plans hold secret values in plain text.

## Protected slots

With no terminal, nobody can type a protected slot's name, so tfp refuses to
change it:

```text
slot "prod" is protected and there is no terminal to confirm at. Set TFP_CONFIRM=prod to allow `tfp apply`.
```

Set `TFP_CONFIRM` to the slot, or to several, comma-separated:

```sh
TFP_CONFIRM=prod tfp -s prod apply
TFP_CONFIRM=prod,prod-eu tfp --all-slots --include-protected apply
```

`TFP_CONFIRM` is ignored at a terminal, so one left in someone's shell doesn't
unprotect anything. `-y` and `--force` don't stand in for it.

## Secrets

- **1Password:** set `OP_SERVICE_ACCOUNT_TOKEN` to a service account token.
  tfp reads all of a file's `op://` references in one `op inject` call.
- **Azure Key Vault:** sign `az` in before running tfp, for example with a
  service principal (`az login --service-principal …`).

See [Secrets](../secrets.md).

## Azure sign-in check

Before a command that changes an Azure slot, tfp runs `az account show`. If
the banner's `ARM_TENANT_ID` names another tenant, tfp stops:

```text
slot "prod" expects tenant <id> but az is signed in to tenant <id> (<user>) - run `az login --tenant <id>`
```

Sign the CI identity in to the tenant the banner names. See
[Safety and recovery](../safety.md#azure-sign-in).

## Scheduled drift checks

`tfp drift` plans every slot without saving anything, and doesn't need
`TFP_CONFIRM` since it changes nothing. Its exit code says what it found:

| Exit code | Meaning |
| --- | --- |
| 0 | Every slot that was checked matches its code. |
| 2 | At least one slot drifted. |
| 1 | At least one slot's plan failed. |

`--json` prints the summary as JSON on stdout, with Terraform's own output on
stderr:

```sh
tfp drift --json > drift.json
```

```json
[
  {"slot": "dev", "result": "clean"},
  {"slot": "qa", "result": "drift"},
  {"slot": "sandbox", "result": "skipped", "reason": "not initialised - run `tfp use sandbox`"}
]
```

On a fresh CI checkout no slot is initialised yet, so `tfp drift` would skip
them all. Run `tfp --all-slots --include-protected init` first.

## Several slots in one step

`--all-slots` and `-s a,b` work the same in CI; see
[Working with several environments](environments.md). For applies, add
`--fail-fast` so that one failing environment stops the rest:

```sh
TFP_CONFIRM=prod tfp --fail-fast -s dev,qa,prod apply
```

## Exit codes

| Exit code | Meaning |
| --- | --- |
| 0 | Success. |
| 1 | A tfp error, such as a refused stale plan or a missing slot. |
| 2 | A usage mistake (bad flag or command), or `tfp drift` found drift. |
| other | Terraform's own exit code, when Terraform failed. |

With several slots, the exit code is the first failing slot's code.

## Example: GitHub Actions

```yaml
jobs:
  plan:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: hashicorp/setup-terraform@v3
        with:
          terraform_wrapper: false   # tfp runs terraform itself
      - run: pip install tf-project
      - run: tfp -s dev init
      - run: tfp -s dev plan
```
