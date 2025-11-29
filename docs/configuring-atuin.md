<!--
SPDX-FileCopyrightText: 2020 - 2024 MDAD project contributors
SPDX-FileCopyrightText: 2020 - 2024 Slavi Pantaleev
SPDX-FileCopyrightText: 2020 Aaron Raimist
SPDX-FileCopyrightText: 2020 Chris van Dijk
SPDX-FileCopyrightText: 2020 Dominik Zajac
SPDX-FileCopyrightText: 2020 Mickaël Cornière
SPDX-FileCopyrightText: 2022 François Darveau
SPDX-FileCopyrightText: 2022 Julian Foad
SPDX-FileCopyrightText: 2022 Warren Bailey
SPDX-FileCopyrightText: 2023 Antonis Christofides
SPDX-FileCopyrightText: 2023 Felix Stupp
SPDX-FileCopyrightText: 2023 Julian-Samuel Gebühr
SPDX-FileCopyrightText: 2023 Pierre 'McFly' Marty
SPDX-FileCopyrightText: 2024 Thomas Miceli
SPDX-FileCopyrightText: 2024 - 2025 Suguru Hirahara

SPDX-License-Identifier: AGPL-3.0-or-later
-->

# Setting up Atuin server

This is an [Ansible](https://www.ansible.com/) role which installs an [Atuin](https://atuin.sh/) server to run as a [Docker](https://www.docker.com/) container wrapped in a systemd service.

Atuin server is an optional data synchronization server for Atuin, which replaces your existing shell history with a SQLite database to enable faster history search. The server can synchronize the shell history among your computers in the end-to-end encrypted form.

See the project's [documentation](https://docs.atuin.sh/) to learn what Atuin does and why it might be useful to you.

## Prerequisites

To run an Atuin server it is necessary to prepare a database. You can use [Postgres](https://www.postgresql.org/) or [SQLite](https://www.sqlite.org/). The SQLite database file will be automatically created by the service if it is enabled.

If you are looking for an Ansible role for Postgres, you can check out [this role (ansible-role-postgres)](https://github.com/mother-of-all-self-hosting/ansible-role-postgres) maintained by the [Mother-of-All-Self-Hosting (MASH)](https://github.com/mother-of-all-self-hosting) team.

## Adjusting the playbook configuration

To enable the Atuin server with this role, add the following configuration to your `vars.yml` file.

**Note**: the path should be something like `inventory/host_vars/mash.example.com/vars.yml` if you use the [MASH Ansible playbook](https://github.com/mother-of-all-self-hosting/mash-playbook).

```yaml
########################################################################
#                                                                      #
# atuin                                                                #
#                                                                      #
########################################################################

atuin_enabled: true

########################################################################
#                                                                      #
# /atuin                                                               #
#                                                                      #
########################################################################
```

### Set the hostname

To enable the Atuin server you need to set the hostname as well. To do so, add the following configuration to your `vars.yml` file. Make sure to replace `example.com` with your own value.

```yaml
atuin_hostname: "example.com"
```

After adjusting the hostname, make sure to adjust your DNS records to point the domain to your server.

**Note**: hosting the Atuin server under a subpath (by configuring the `atuin_path_prefix` variable) does not seem to be possible due to Atuin's technical limitations.

### Specify database

It is necessary to select database used by Atuin from Postgres and SQLite.

To use Postgres, add the following configuration to your `vars.yml` file:

```yaml
atuin_database_type: postgres
```

Set `sqlite` to use SQLite. The SQLite database is stored in the directory specified with `atuin_config_path`.

For other settings, check variables such as `atuin_database_*` on [`defaults/main.yml`](../defaults/main.yml).

### Extending the configuration

There are some additional things you may wish to configure about the component.

Take a look at:

- [`defaults/main.yml`](../defaults/main.yml) for some variables that you can customize via your `vars.yml` file. You can override settings (even those that don't have dedicated playbook variables) using the `atuin_environment_variables_additional_variables` variable

See [the official documentation](https://docs.atuin.sh/self-hosting/server-setup/#configuration) for a complete list of Atuin's config options that you could put in `atuin_environment_variables_additional_variables`.

## Installing

After configuring the playbook, run the installation command of your playbook as below:

```sh
ansible-playbook -i inventory/hosts setup.yml --tags=setup-all,start
```

If you use the MASH playbook, the shortcut commands with the [`just` program](https://github.com/mother-of-all-self-hosting/mash-playbook/blob/main/docs/just.md) are also available: `just install-all` or `just setup-all`

## Usage

After running the command for installation, Atuin server becomes available at the specified hostname like `https://example.com`.

To get started, [install Atuin](https://docs.atuin.sh/guide/installation/) on your local computer if it is not yet available there, and proceed to configure synchronization.

### Installing Atuin

To install Atuin on your local computer, have a look at [this guide](https://docs.atuin.sh/guide/installation/).

You also probably wish to import the existing shell history, which requires running a command for it. See [this page](https://docs.atuin.sh/guide/import/) for details about how to do so.

>[!NOTE]
> In some cases, you might get the error that `$ATUIN_SESSION` cannot be found in the environment even if the installation script was used. The error can be fixed by [installing the shell plugin](https://docs.atuin.sh/guide/installation/#installing-the-shell-plugin).

### Configuring synchronization

You can consult [this page](https://docs.atuin.sh/guide/sync/) on the documentation about how to configure synchronization.

Before registering a user, **make sure to edit `sync_address` on the configuration file** , so that the local Atuin instance is pointed to the synchronization server. See [this page](https://docs.atuin.sh/self-hosting/usage/) on the official documentation for details.

Note that the role is configured to disable user registration by default. To enable it, add the following configuration to your `vars.yml` file:

```yaml
atuin_environment_variables_open_registration: true
```

## Troubleshooting

The FAQ page is available at <https://docs.atuin.sh/faq/>.

### Check the service's logs

You can find the logs in [systemd-journald](https://www.freedesktop.org/software/systemd/man/systemd-journald.service.html) by logging in to the server with SSH and running `journalctl -fu atuin` (or how you/your playbook named the service, e.g. `mash-atuin`).
