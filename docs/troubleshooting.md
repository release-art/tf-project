# Troubleshooting

Start with `tfp self doctor`. It checks your tools, config, banners and slots,
the Azure sign-in, and that git ignores `tmp_dir`. `tfp status` shows which
slot you're on and why, and `tfp last` shows the last Terraform command tfp ran
in it.

The sections below are headed by the message tfp prints, so you can search
for the text you see.

## Setup

### `config error: No tf_project.toml … in <dir> or above`

tfp looks for `tf_project.toml` in the current directory and its parents,
then for a `[tool.tf_project]` table in `pyproject.toml`. Run `tfp self init`
at the repository root, or `cd` into the repository.

### `No banner in tfvars/<file>.tfvars`

The tfvars file has no banner, so it isn't a slot. Add one as its first line:

```hcl
# {"header": "terraform", "project": "api"}
```

`project` is the directory under `terraform_dir` that the file belongs to.
`tfp self banner check <file>` shows what a banner resolves to.

### `no tfvars defines slot "qa". Available: dev, prod`

No banner gives that slot name. Check the spelling against `tfp ls`. A slot
is named after its file (`qa.tfvars` is `qa`) unless its banner sets `slot`.

### `slot "dev" is defined by 2 tfvars files`

Two files give the same slot name, often `dev.tfvars` in two directories. Set
`"slot": "eu-dev"` in one banner, or rename a file.

### `slots "a" and "b" share one remote state`

Both slots would read and write the same state, usually because their files
have the same name and so the same default key. If that's a mistake, give one
banner its own `state_key`. If they should share, set the same `state_key` in
both banners. See
[Configuration](configuration.md#backend-settings).

### `` `op` could not run `` / `` `az` could not run ``

A secret reference needs that CLI, and tfp can't find it. Install it, or set
its path under `[tf_project.programs]` in `tf_project.toml`. See
[Secrets](secrets.md#tools-that-arent-on-path).

### `tfp self doctor` fails on "tmp_dir git-ignored"

Add `tmp_dir` (`tmp/` by default) to `.gitignore`. Saved plans and state
snapshots in it hold secret values.

## Choosing a slot

### `No active slot. Run tfp use <slot> first`

Nothing chose a slot yet. Run `tfp use <slot>`, or pass `-s <slot>`, or set
`TFP_SLOT`.

### `Slot "dev" isn't initialised. Run tfp use dev first.`

The slot was never set up on this machine, as on a fresh clone or in CI.
`tfp use dev` runs `terraform init` for it.

### `Slot "dev" has lost its .terraform directory`

Something deleted the slot's working directory under `tmp_dir`.
`tfp use dev` sets it up again.

### A command ran in the wrong environment

The active slot is shared by every shell, so another terminal's `tfp use`
changes it for you too. Check with `tfp status`, and use `-s` for one-off
commands. Mark production `"protected": true` so a slip asks before it
changes anything ([Safety and recovery](safety.md#protected-slots)).

## Planning and applying

### The first plan wants to create everything

Terraform is reading an empty state, so the slot's backend key is wrong. Don't
apply. Check the key with `tfp ls` and fix it. See
[Adopting tfp](guides/existing-repo.md#3-point-each-slot-at-its-existing-state).

### `Slot "dev" has no saved plan. Run tfp plan first.`

`tfp apply` applies only a plan saved by `tfp plan`, and a successful apply
uses it up. Run `tfp plan` again. To apply without a saved plan, use
`tfp refresh`.

### `The saved plan for slot "dev" is out of date`

The tfvars, a `.tf` file (in any project, so shared modules count) or a
secret's value changed after `tfp plan`. Plan again, and review the new plan.
`tfp apply --force` applies the old plan anyway.

### `The saved plan for slot "dev" was made with a different banner`

The banner's project, `state_key`, `backend_config` or `env` changed after the
plan. If you changed the backend, run `tfp init` first, then plan again.

### `error: unrecognized subcommand 'validate'`

tfp wraps only the commands in [Commands](commands.md). Run any other
Terraform command through `tfp tf`: `tfp tf validate`.

## Protected slots

### `Aborted: that is not "prod".`

A protected slot asks you to type its exact name. `y` or `yes` isn't enough.

### `slot "prod" is protected and there is no terminal to confirm at`

In CI or a script, set `TFP_CONFIRM=prod`, or several slots comma-separated.
See [Running tfp in CI](guides/ci.md#protected-slots).

## Locks and sign-in

### `Error acquiring the state lock`

Terraform was killed while holding the backend's lock. Check that nobody is
still running Terraform on that state, then:

```sh
tfp self lock status     # who holds it, and since when
tfp self lock break      # release it (asks first)
```

See [Safety and recovery](safety.md#a-stuck-state-lock).

### `Another tfp apply, refresh or destroy is already running in this slot`

tfp runs one changing command per slot at a time, and another one is running,
maybe in another terminal. Wait for it to finish.

### `slot "prod" expects tenant … but az is signed in to tenant …`

The banner's `ARM_TENANT_ID` names a different Azure tenant from the one `az`
is signed in to. Run the `az login --tenant …` command the message gives. tfp
never switches accounts for you.

### `` `az account show` failed (…). Run `az login`. ``

`az` isn't signed in. Run `az login`.

## Undoing a state change

`tfp state rm`, `state mv`, `state replace-provider` and `tfp import` save a
snapshot of the remote state first. To undo one:

```sh
tfp self snapshot list       # newest first
tfp self snapshot restore    # put the newest back (asks first)
```

See [Safety and recovery](safety.md#state-snapshots).
