# Working with several environments

Usually you work in one slot at a time: `tfp use dev`, then `tfp plan`. When a
change touches every environment, tfp can run one command in several slots,
one after the other. Your active slot stays the same throughout.

## Choosing the slots

Name them with `-s`, comma-separated or repeated:

```sh
tfp -s dev,qa plan           # dev, then qa
tfp -s dev -s qa plan        # the same
```

Or take them all with `--all-slots`. Protected slots are left out unless you
add `--include-protected`:

```sh
tfp --all-slots plan                        # every unprotected slot
tfp --all-slots --include-protected plan    # every slot
```

Narrow `--all-slots` down with `--project` (only that project's slots) and
`--exclude` (leave a slot out). Both take several values, like `-s`:

```sh
tfp --all-slots --project api --exclude api-sandbox plan
```

All of these flags go before the command name.

Slots run in the order you list them, or by name with `--all-slots`. A slot
listed twice runs once. If a name, project or excluded slot doesn't exist, tfp
says so and runs nothing. So a typo in `--exclude` can't run the slot you
meant to skip.

## What you see

Each slot's output starts with a header on stderr:

```text
==== slot "dev" ====
```

At the end, a summary goes to stderr. After `plan`, it counts what each saved
plan does, using Terraform's symbols: `+` add, `~` change, `-` destroy, `-/+`
replace.

```text
SLOT  RESULT
dev   ok  +3 ~1 -0 -/+0
qa    ok  +0 ~0 -0 -/+0
prod  exit 1
```

The exit code is that of the first slot that failed, or 0 if all succeeded.

## When a slot fails

By default tfp carries on with the next slot and reports the failure in the
summary. To stop at the first failure instead, add `--fail-fast`. The slots it
didn't reach show as `not run`:

```sh
tfp --fail-fast -s dev,qa,prod apply
```

Ctrl-C also stops the run. Terraform finishes cleanly in the slot it's in, and
no further slot starts.

## Plan everywhere, then apply everywhere

```sh
tfp --all-slots plan          # review each plan's output and the summary
tfp --all-slots apply         # apply each slot's saved plan
```

Each slot keeps its own saved plan, so `apply` applies exactly what `plan`
showed for that slot. If a slot's inputs changed in between, `apply` refuses
that slot's plan and carries on with the others.

## Protected slots

Protected slots still ask for their name, one at a time, before each change.
That's what you want at a terminal. A run without a terminal, such as CI,
needs `TFP_CONFIRM` to name every protected slot it may change:

```sh
TFP_CONFIRM=prod,prod-eu tfp --all-slots --include-protected apply
```

See [Running tfp in CI](ci.md).

## Checking for drift instead

To find out which environments no longer match their code, without saving
any plans, use `tfp drift`. It always checks every slot, protected ones too,
and takes no `-s` list:

```sh
tfp drift
```

## Commands that run in one slot only

`use`, `ls`, `rm`, `fmt`, `drift`, `self init`, `self config`, `self doctor`
and `self banner` don't act on a single slot. With more than one slot they
refuse:

```text
This command doesn't run per slot: drop `--all-slots` or the extra `-s` slots.
```
