# Commands

## Which slot a command uses

Most commands act on the *active slot*. tfp takes the first of:

1. `-s <slot>` / `--slot <slot>` on the command line, for that one command;
2. the `TFP_SLOT` environment variable, for the current shell;
3. the slot `tfp use` last chose, which every shell shares.

```sh
tfp use prod             # prod for every shell from now on
TFP_SLOT=dev tfp plan    # dev in this shell only
tfp -s staging plan      # staging for this one command
```

### Several slots at once

`-s` takes several slots, comma-separated or repeated, and `--all-slots` takes
every slot except protected ones; add `--include-protected` for those too.
`--project api` keeps only that project's slots and `--exclude qa` leaves a
slot out (both comma-separated or repeated). The command then runs in each slot in turn, in the order given (by name for
`--all-slots`). A slot listed twice runs once. A slot, project or excluded
slot that doesn't exist stops the run before any slot starts:

```sh
tfp -s dev,qa plan                       # dev, then qa
tfp --all-slots plan                     # every unprotected slot
tfp --all-slots --include-protected apply
tfp --all-slots --project api --exclude api-sandbox plan
```

Each slot's run starts with a `==== slot "dev" ====` line on stderr. A failure
in one slot doesn't stop the rest unless you pass `--fail-fast`, which leaves
the remaining slots `not run`. Ctrl-C does the same: Terraform stops cleanly
in the slot it is in, and no further slot starts:

```sh
tfp --fail-fast -s dev,qa,prod apply     # stop at the first slot that fails
```

At the end a summary goes to stderr. After `plan` it counts what each saved
plan does, as Terraform marks it: `+` add, `~` change, `-` destroy, `-/+`
replace.

```text
SLOT  RESULT
dev   ok  +3 ~1 -0 -/+0
qa    exit 1
```

The exit code is the first failing slot's code, or 0. Protected slots still
ask for their name before a change, one by one; with no terminal,
`TFP_CONFIRM=prod,prod-eu` allows several. Commands that don't act on a
slot (`use`, `ls`, `rm`, `fmt`, `drift`, `self init`, `self config`,
`self doctor`, `self banner`) refuse more than one slot.

## Switching and inspecting slots

| Command | What it does |
| --- | --- |
| `tfp use <slot>` | Make `<slot>` active. A tfvars path works too. Runs `terraform init` only when the slot has never been initialised or its backend settings changed. |
| `tfp init` | Re-read the active slot's banner and re-initialise its backend (`terraform init -reconfigure`). Run it after editing `state_key` or `backend_config`. |
| `tfp ls` | List slots, their tfvars file and backend key, and when each was last initialised; protected slots are marked. `--json` for scripts. |
| `tfp status` | The active slot, its files, backend key, environment variables, whether a plan is waiting and whether the slot is protected. |
| `tfp last` | The last Terraform command run in the active slot, and its exit code. |
| `tfp rm <slot>` | Delete a slot's working directory (not its tfvars file). The active slot needs `--force`. |

## Running Terraform

| Command | What it does |
| --- | --- |
| `tfp plan` | Plan, and save the plan for `tfp apply`. `-t <address>` targets and `-r <address>` forces replacement; both repeat. |
| `tfp apply` | Apply the saved plan, if nothing has changed since; `--force` skips that check. See [Safety and recovery](safety.md). |
| `tfp refresh` | Apply without a saved plan, optionally with `-t`. |
| `tfp destroy` | Destroy, optionally with `-t`. |
| `tfp output` | `terraform output -json`. |
| `tfp import <address> <id>` | Import a resource, after snapshotting the remote state. |
| `tfp state list \| show \| mv \| rm \| pull \| push \| replace-provider \| identities` | Terraform's state commands. `mv`, `rm` and `replace-provider` snapshot the remote state first. |
| `tfp drift` | Check every slot for drift; see [below](#checking-every-slot-for-drift). `--json` for scripts. |
| `tfp fmt` | `terraform fmt -recursive` over the Terraform and tfvars directories. |
| `tfp tf <args>` | Any other Terraform command, run in the active slot: `tfp tf validate`, `tfp tf providers`, `tfp tf force-unlock <id>`. Without an active slot, it runs Terraform as is. |

Commands that need the tfvars (`plan`, `apply`, `refresh`, `destroy`,
`import`) get them with secret references filled in; see
[Secrets](secrets.md).

Terraform's own flags can follow the command in any order, or after `--`:

```sh
tfp plan -t module.db -lock=false
tfp apply -- -parallelism=20
```

Only the commands above are wrapped. A Terraform command tfp doesn't know,
like `tfp validate`, is an error rather than a guess: use `tfp tf validate`.

## Checking every slot for drift

`tfp drift` plans each slot in turn (`-detailed-exitcode -lock=false`) and
prints a summary:

```text
SLOT  RESULT
dev   clean
prod  clean
qa    drift
```

It saves no plan and doesn't change the active slot. Protected slots are
checked too; slots never initialised are skipped. It exits 0 when all checked slots are
clean, 2 when any drifted, 1 when any failed. `--json` prints the summary as
`{"slot", "result", "reason"}` objects, with Terraform's output on stderr.

## Flags for any command

| Flag | What it does |
| --- | --- |
| `--dry-run` | Print the Terraform command lines and run nothing. Secret references are still resolved. |
| `--verbose` | Print each Terraform command line before running it. |
| `-s <slot>[,<slot>...]` | Use another slot, or run in several slots in turn; see [above](#several-slots-at-once). Goes before the command name. |
| `--all-slots` | Run in every unprotected slot in turn. Goes before the command name. |
| `--include-protected` | With `--all-slots`, protected slots too. |
| `--project <name>` | With `--all-slots`, only that project's slots. |
| `--exclude <slot>` | With `--all-slots`, leave that slot out. |
| `--fail-fast` | With several slots, stop at the first slot that fails. |
| `--version` | Print the version. |

`--dry-run` and `--verbose` can go anywhere before a `--`.

## Managing tf-project itself: `tfp self`

| Command | What it does |
| --- | --- |
| `tfp self init` | Write a starter `tf_project.toml`, or a `[tool.tf_project]` table in `pyproject.toml`. |
| `tfp self config print` | The settings in effect (`--json` for scripts). |
| `tfp self config path` | Which file the settings come from. |
| `tfp self doctor` | Check your setup: tools, directories, banners, slots and shared state, the Azure sign-in, and that git ignores `tmp_dir`. |
| `tfp self banner check <tfvars>` | Validate a banner and show what it resolves to. |
| `tfp self trace <command>` | The Terraform command line `tfp <command>` would run, without running it. |
| `tfp self state show` / `clear` | Show or delete what `tfp use` saved about the active slot (`--all` for every slot). |
| `tfp self snapshot create \| list \| restore` | Remote state snapshots; see [Safety and recovery](safety.md). |
| `tfp self lock status \| break` | Inspect or clear a stuck remote state lock; see [Safety and recovery](safety.md). |
| `tfp self providers lock` | Refresh the provider lock file for every platform your team uses. |

## Exit codes

tfp exits with Terraform's exit code when Terraform fails. Its own errors exit
with 1, and a usage mistake with 2. `tfp self lock status` exits with 2 while
the lock is held, so scripts can wait on it.
