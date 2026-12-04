# Ansible role: PHP

![.github/workflows/molecule.yml](https://github.com/AcroMedia/ansible-role-php/workflows/.github/workflows/molecule.yml/badge.svg)

Install and configure PHP, typically for use with Drupal sites in Acro Media NGINX + FPM hosting environments.


## Requirements

* Ubuntu LTS (20.04 or newer)


## PHP package repository

| Ubuntu release | Repository the role configures | State of that repository |
|---|---|---|
| 22.04, 24.04, 26.04 | `https://packages.sury.org/php/` in `/etc/apt/sources.list.d/sury-php.sources` | Receives PHP updates. |
| 20.04 | `ppa:ondrej/php` | Frozen. It serves no packages for this release, so the role cannot install PHP on a new host. |

On the releases that use `packages.sury.org`, the role removes the files of `ppa:ondrej/php`. It matches them with this pattern in `/etc/apt/sources.list.d` and `/etc/apt/keyrings`:

```
*ondrej*php*
```

The role does not upgrade PHP packages that are already installed. Upgrade them with apt after the repository changes.

A host that limits unattended-upgrades by origin must allow the new origin:

```
origin=deb.sury.org,archive=${distro_codename}
```

Run only the repository tasks with this tag:

```
ansible-playbook playbook.yml --tags php-repository
```

## Role Variables

#### `php_default_version`
  * The default CLI version of php to set on the server.
  * Defaults to `8.3`

#### `php_memory_limit`
* The default maximum memory limit
* Applies to all php versions installed
* Defaults to `256M`.

#### `php_max_input_vars`
* The maximum number of input vars that can be accepted in a POST request
* Drupal typically needs this way higher than the default
* Applies to all php versions installed
* Defaults to `3001`.

#### `php_versions`
* A list of versions to install.
* Defaults to `[ {{php_default_version}} ]`.

### For PHP 8.0 and before:

* See [defaults/main.yml](defaults/main.yml) - Up to and including PHP 8.0, the add_modules and default modules list were version-specific variables.

### For PHP 8.1 and later:

PHP 8.5 makes OPcache a required part of PHP rather than a separately
installable extension. The role therefore removes `opcache` from
`php_default_module_name_suffixes` when generating the package list for PHP
8.5 and newer. This prevents it from requesting the nonexistent
`php8.5-opcache` package; OPcache remains available as part of PHP itself.

#### `php_add_modules`
* A list of extra apt packages not already included in the default list. See [defaults/main.yml](defaults/main.yml).
* The modules you specify must be the full name of the apt package to install. (See example playbook below)
* Defaults to an empty list. `[]`

#### `php_modules`
* Not defined by default, so the role can define it and populated it, based on the combination of `php_versions` and `php_default_module_name_suffixes` (see [defaults/main.yml](defaults/main.yml))
* If you define this var in your playbook, your var will **completely override the ENTIRE list of ALL modules, for ANY PHP >= 8.1 version** that the role would normally install. E.g. If you have multiple versions of php installed, you'll need to specify all modules for every version yourself.

#### `php_use_legacy_module_lists`
* Defaults to `true`
* For compatibility with older playbooks that have been using the role, and have custom module specifications.
* Setting this to `false` will let the role the use 8.1-style package name generator for all (older) php versions, as well as 8.1 and beyond.
* If your role doesn't use any version specific lists (see defaults/main.yml), then it's safe to set this to `false`.


## Dependencies

None


## Example Playbook
```yaml
- name: Install + Configure PHP
  hosts: servers
  gather_facts: yes
  become: yes
  vars:
    php_default_version: '8.1'
    php_versions:
      - '7.4'
      - '8.0'
      - '8.1'
    php_add_modules:
      - php7.4-foo
      - php8.0-foo
      - php8.1-foo
      - php8.1-bar
    # php_use_legacy_module_lists: ... See variable documentation.
  roles:
    - role: acromedia.php
      tags:
        - php
```

## Testing

The molecule test needs Docker. The clone directory must be named `ansible-role-php`, because `molecule/default/converge.yml` loads the role by that name.

Install the test tools:

```
python3 -m venv .venv
.venv/bin/pip install -r requirements.txt
source .venv/bin/activate
```

Run one cell of the CI matrix. Run one cell at a time, because every run uses the same container name.

```
ANSIBLE_ROLES_PATH="$(dirname "$PWD")" MOLECULE_DOCKER_IMAGE=geerlingguy/docker-ubuntu2204-ansible:latest MOLECULE_PHP_VERSION=8.2 molecule test
```

## License

GPLv3


## Author Information

Acro Media Inc.
https://www.acromedia.com/
