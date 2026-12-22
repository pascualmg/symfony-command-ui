# Roadmap

Pending work. Nothing here is implemented yet.

## Planned refactor

- **Functional improvements** across discovery, execution and the web component.
- **Annotations compatibility**: work the same in hosts that configure routing with annotations as in hosts that use
  PHP attributes.

## Security out of the box

Today the bundle leaves all protection to the host (see [Security](README.md#security)). The goal is that a host gets a
secure panel just by installing it: the features below come with the bundle, so each host stops rebuilding them on its
own.

These requirements came up when a host exposed a command that changes a user's password.

### 1. Authorization per command

- A role required to use the panel at all, checked by the bundle, not only by the host's `access_control`.
- A stronger role for commands that change state. Mark them by name, by namespace or with an override
  (`mutating: true`). Read-only commands keep the basic role.
- The check runs before the subprocess starts, and a denied run returns 403.
- Host `access_control` cannot do this on its own: the command name travels in the request body, not in the path.

### 2. Audit log

- Every execution is logged through a PSR-3 logger, on a dedicated channel: who ran it (the security user), the command,
  its arguments with sensitive values masked, the exit code and the duration.
- Who ran a command must be traceable. That needs one user per person, not a shared login.

### 3. Sensitive options

- An override such as `--new-password: {sensitive: true}`:
  - renders the field as `type="password"`;
  - masks its value in the `$ bin/console …` line shown in the UI;
  - masks it in the audit log;
  - never echoes it in streamed or buffered output.

### 4. Secrets kept out of argv

- Pass sensitive values to the subprocess through stdin or the environment, not as arguments, so they do not show up in
  `ps` while the command runs.
- Symfony's console `ErrorListener` logs the whole command line when a command fails. Ship a log processor that masks
  sensitive options, or make sure they are never in the command line in the first place.

### 5. Safer defaults

- An explicit confirmation step in the UI before a command that changes state runs.
- A warning, or a refusal to run in production, when no firewall protects the route prefix.
