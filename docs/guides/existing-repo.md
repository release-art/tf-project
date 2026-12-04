# Adopting tfp in an existing repository

This guide is for a repository whose Terraform already manages real
infrastructure. The one thing to get right is the **state key**: each slot
must point at the remote state you already have. If a key is wrong, Terraform
reads an empty state and the first plan wants to create everything again.

Nothing below changes your infrastructure until you run `tfp apply`, and the
checks in step 4 catch a wrong key before then.

## 1. Lay out the files

tfp expects one directory per Terraform configuration (a *project*) and the
tfvars files somewhere else:

```text
terraform/
  api/            main.tf, backend.tf, variables.tf, …
tfvars/
  dev.tfvars
  prod.tfvars
```

The directory names are only defaults: if yours differ, set `terraform_dir`
and `tfvars_dir` in the config instead of moving anything.

Keep the `backend` block in your `.tf` files. tfp doesn't replace it; it only
adds `-backend-config` values, such as the key, when it runs `terraform init`.

## 2. Create the config

At the repository root:

```sh
tfp self init
```

This writes `tf_project.toml` (or adds `[tool.tf_project]` to an existing
`pyproject.toml`). Add `tmp_dir` (`tmp` by default) to `.gitignore`: saved
plans and state snapshots in there hold secret values.

## 3. Point each slot at its existing state

Find where each environment's state lives today. That's the `key` you pass to
`terraform init -backend-config=key=…`, or in your backend block. Then pick
the option that matches.

**The keys follow the file names.** For example `terraform/azure/dev.tfstate`
for `dev.tfvars` and `terraform/azure/prod.tfstate` for `prod.tfvars`. Set a
prefix once, in `tf_project.toml`:

```toml
[tf_project]
state_key_prefix = "terraform/azure/"
```

tfp then uses `<prefix><file name>.tfstate` as each slot's key.

**The keys don't follow a pattern.** Give each banner its own `state_key`. It
must start with `/`, which tfp removes before passing it on:

```hcl
# {"header": "terraform", "project": "api", "state_key": "/legacy/api-production.tfstate"}
```

**Other backend settings differ by environment** (another storage account or
bucket, say). Put them in the banner's `backend_config`, or in
`tf_project.toml`'s `backend_config` if they're shared:

```hcl
# {"header": "terraform", "project": "api",
#  "backend_config": {"storage_account_name": "tfstateprod"}}
```

The order in which these combine is in
[Configuration](../configuration.md#backend-settings).

**You use Terraform workspaces today.** tfp doesn't switch workspaces: every
slot uses the default one. Find where each workspace's state is stored in the
backend, and point that slot's `state_key` at it.

## 4. Check before you plan

First, check what tfp will use:

```sh
tfp self doctor                          # setup, banners, clashing slots, .gitignore
tfp ls                                   # every slot with its backend key
tfp self banner check tfvars/prod.tfvars # one banner, fully resolved
```

Compare each key with where your state really is. Then set up one slot and
read its state before planning:

```sh
tfp use dev          # runs terraform init against dev's backend
tfp state list       # should list the resources you already have
```

**If `tfp state list` prints nothing, stop.** The key is wrong, and a plan
would try to create everything. Fix the banner or the prefix, then run
`tfp init` to bind the slot to the corrected backend, and check again.

When the list looks right:

```sh
tfp plan             # expect "No changes", or only the changes you know about
```

Repeat for each environment. Then check them all at once:
`tfp drift` plans every slot without saving anything, and lists which ones
differ from their code.

## 5. Protect production

Add `"protected": true` to production banners:

```hcl
# {"header": "terraform", "project": "api", "state_key": "/legacy/api-production.tfstate", "protected": true}
```

From then on, `apply`, `destroy` and other commands that change that slot ask
you to type its name first, after showing what the plan destroys or replaces.

## 6. Commit

Commit `tf_project.toml`, the banners and `.gitignore`. After each
`terraform init`, tfp also refreshes `.terraform.lock.hcl` with checksums for
Linux and your own platform, so CI and colleagues get matching providers.
Commit that too.

## Next

- [Concepts](../concepts.md), if a term above was new.
- [Secrets](../secrets.md), to move passwords out of your tfvars.
- [Running tfp in CI](ci.md).
