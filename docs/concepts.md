# Concepts

tfp has five ideas. Once you know them, the rest of the docs read easily.

```text
tf_project.toml               one per repository: where things live
terraform/
  api/                        a project: one Terraform configuration
tfvars/
  dev.tfvars    ─┐            each tfvars file, through its banner,
  prod.tfvars   ─┘            is one slot of a project
tmp/slots/dev/.terraform/     each slot's own working directory
```

## Project

A **project** is one Terraform configuration: a subdirectory of
`terraform_dir`, such as `terraform/api/`. It's what you'd `cd` into and run
`terraform` in without tfp. A repository can hold several.

## Slot

A **slot** is one environment of a project: one tfvars file, plus its own
`.terraform/` directory that tfp keeps under `tmp_dir`. `tfvars/dev.tfvars`
and `tfvars/prod.tfvars` are two slots, `dev` and `prod`, usually of the same
project.

Because every slot keeps its own `.terraform/`, switching between slots needs
no `terraform init` once each has been set up.

A slot's name is its file name without `.tfvars`, unless its banner says
otherwise. Names must be unique.

## Banner

The **banner** is a one-line JSON comment at the top of a tfvars file. It
tells tfp which project the file belongs to, and anything else specific to
that environment:

```hcl
# {"header": "terraform", "project": "api"}
instance_count = 2
```

A tfvars file without a banner isn't a slot. Besides `project`, a banner can
set the state key, backend settings, environment variables for Terraform, and
`protected`. [Configuration](configuration.md#the-banner) lists every field.

## Active slot

Most commands act on the **active slot**. `tfp use prod` makes `prod` active
for every shell. To pick a slot for one command or one shell instead:

```sh
tfp -s dev plan          # this command only
TFP_SLOT=dev tfp plan    # this shell only
```

`tfp status` tells you which slot is active and why. `-s` can also name
several slots, or `--all-slots` all of them; see
[Working with several environments](guides/environments.md).

## Protected slot

A slot whose banner says `"protected": true` asks you to type its name before
any command that changes it, such as `apply` or `destroy`. Use it for
production. See [Safety and recovery](safety.md#protected-slots).

## The usual cycle

```sh
tfp use dev       # pick the environment (the first time, this runs terraform init)
tfp plan          # plan it, and save the plan
tfp apply         # apply exactly the saved plan
```

`tfp apply` applies only the plan you reviewed, and refuses it if the tfvars,
the Terraform files or the banner changed since.

## Next

- New to tfp in an existing repository? [Adopting tfp](guides/existing-repo.md).
- Something went wrong? [Troubleshooting](troubleshooting.md).
