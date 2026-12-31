---
title: Pinning tool versions with mise, and what not to pin
description: One file pins Terraform for everyone who clones the repository. Which tools are worth pinning, and which can you leave to update on their own?
date: 2024-12-15 10:00:00
categories:
  - devex
  - mise
---

Every contributor and every CI job should run the same version of Terraform.
Put a version file in the repository and let a tool install the versions
listed there. I use [mise](https://mise.jdx.dev). It reads asdf’s
`.tool-versions` as well as its own `mise.toml`, so repositories that pin
versions with asdf keep working. The setup takes three commands. The
interesting question is which tools are worth pinning in the first place.

> [!NOTE] Versions
>
> These examples use mise as of December 2024 and Terraform 1.9.
> The native mise format is `mise.toml`. For compatibility with asdf,
> mise also reads `.tool-versions`. Both formats are shown below.

## The version file

Use one line per tool. Here’s the asdf format.

```text title=".tool-versions"
terraform 1.9.7
```

Here’s the same pin in mise’s native format.

```toml title="mise.toml"
[tools]
terraform = "1.9.7"
```

Run `mise install` to read the file and install the listed tools.
The shell then resolves the pinned binary.

```text
mise install
# mise terraform@1.9.7 ✓ installed

which terraform
# ~/.local/share/mise/installs/terraform/1.9.7/bin/terraform

terraform version
# Terraform v1.9.7
```

That’s the entire setup for a contributor. Clone the repository, run
`mise install`, and you’re done. CI does the same, so the pipeline and
your laptop agree on tool versions as long as they use the same file.

## One directory, another version

In a monorepo, one stack may still need an older version of Terraform.

```hcl
terraform {
  required_version = "1.9.4"
}
```

Run `mise use terraform@1.9.4` in that stack’s directory to record the
version in its local configuration. The pin applies whenever you work in
that directory. For a one-off run that leaves no configuration behind,
use this command.

```bash
mise x terraform@1.9.4 -- terraform plan
```

`mise x` installs the version if needed, runs the command with it on the
path, and changes nothing else.

## What not to pin

Pinning is not free. Every pinned tool brings a stream of update pull
requests from Renovate or Dependabot. Each time you merge one, everyone
has to run `mise install` again. So a pin has to buy something. Here are
two tools I leave out.

I let the AWS CLI float. Its minor releases almost never break anything a
pipeline depends on. Pinning it would mean daily update noise for a
guarantee nobody needs.

I also leave Python out unless the repository is a Python project. The
system version is enough for a helper script. For a Python project,
a tool like uv can manage interpreters and dependencies together. A
second manager for the same interpreter helps nobody.

I pin tools when an upgrade can change behavior in ways a reviewer can’t
see in the diff. Terraform earns a pin because its state format and plan
output depend on the version. Linters and formatters qualify because their
rules can change. I also pin anything that generates code we commit.

## Limitations

`mise use` changes what `terraform` resolves to only in a shell where mise is
activated (`mise activate` in the shell’s startup file). Without activation,
`mise x` is the reliable form, and a script that assumes activation fails
quietly on a machine without it.

Tools outside mise’s core set are installed through asdf plugins, so the
installation is only as reliable as the plugin. If a plugin builds from
source, `mise install` has to compile the tool.

Keeping both `.tool-versions` for asdf users and `mise.toml` for mise
creates a problem. The files drift apart the moment someone edits only
one. I use `mise.toml` for new setups. If your repository already has
`.tool-versions`, mise can read it while the team transitions. You only
need one file at a time.
