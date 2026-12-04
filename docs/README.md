# tf-project documentation

New here? Read these in order:

1. The [README](../README.md): what tfp is, how to install it, and a
   five-minute tour.
2. [Concepts](concepts.md): projects, slots, banners and the active slot.
3. [Adopting tfp in an existing repository](guides/existing-repo.md), if your
   Terraform state already exists. Do this one carefully.

## Guides

- [Adopting tfp in an existing repository](guides/existing-repo.md): point
  tfp at the state you already have, and check it before your first plan.
- [Working with several environments](guides/environments.md): run a command
  in a list of slots, or in all of them.
- [Running tfp in CI](guides/ci.md): picking the slot, protected slots without
  a terminal, secrets, drift checks and exit codes.
- [Troubleshooting](troubleshooting.md): common errors and how to fix them.

## Reference

- [Commands](commands.md): every command and flag.
- [Configuration](configuration.md): `tf_project.toml`, the banner, slot names
  and backend settings.
- [Secrets](secrets.md): 1Password and Azure Key Vault references in tfvars.
- [Safety and recovery](safety.md): stale-plan checks, protected slots, state
  snapshots, the Azure sign-in check and stuck locks.

## Working on tfp itself

- [Development](development.md): building, testing and releasing.
- [Changelog](../CHANGELOG.md)
