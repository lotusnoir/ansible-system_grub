# ansible-system_grub

[![Galaxy Role](https://img.shields.io/badge/galaxy-system_grub-purple?style=flat)](https://galaxy.ansible.com/lotusnoir/system_grub)
[![Version](https://img.shields.io/github/release/lotusnoir/ansible-system_grub.svg)](https://github.com/lotusnoir/ansible-system_grub/releases/latest)
[![GitHub repo size](https://img.shields.io/github/repo-size/lotusnoir/ansible-system_grub?color=orange&style=flat)](https://galaxy.ansible.com/lotusnoir/system_grub)
[![downloads](https://img.shields.io/ansible/role/d/lotusnoir/system_grub)](https://galaxy.ansible.com/lotusnoir/system_grub)
[![License](https://img.shields.io/badge/license-Apache--2.0-brightgreen?style=flat)](https://opensource.org/licenses/Apache-2.0)

<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

## Description

Hardens the GRUB2 bootloader configuration: manages kernel command-line parameters (`/etc/default/grub`), sets a boot loader password to restrict menu editing/recovery mode, patches `/etc/grub.d/*` scripts, and secures the permissions of the generated `grub.cfg`. Supports both BIOS and UEFI boot modes, auto-detected at runtime.

The same role is used for every host regardless of boot mode — BIOS vs UEFI is auto-detected (`/boot/efi` + `grub-efi-*` package presence), with automatic fallback to the BIOS `grub.cfg` path when no EFI setup is found (e.g. inside containers or minimal VMs).

## Requirements

none

## Supported platforms

| OS | Versions |
|----|----------|
| Ubuntu | jammy, noble, resolute |
| Debian | bullseye, bookworm, trixie |
| Rocky | 8, 9, 10 |
| OracleLinux | 8, 9, 10 |
| RedHat | 8, 9, 10 |

## Benchmark

Mean time spent in the role during its CI tests, in a container. The second run has nothing to change.

| Distribution | First run | Second run | Tests |
|--------------|----------:|-----------:|------:|
| debian11 | 47.5 s | 22.4 s | 1 |
| debian12 | 43.6 s | 23.8 s | 1 |
| debian13 | 48.3 s | 24.9 s | 1 |
| oraclelinux10 | 11.8 s | 3.9 s | 1 |
| oraclelinux8 | 62.6 s | 20.3 s | 1 |
| oraclelinux9 | 51.1 s | 18.9 s | 1 |
| redhat10 | 34.9 s | 4.4 s | 1 |
| redhat8 | 49.8 s | 19.6 s | 1 |
| redhat9 | 42.2 s | 19.0 s | 1 |
| rocky10 | 50.9 s | 3.9 s | 1 |
| rocky8 | 57.5 s | 14.7 s | 1 |
| rocky9 | 84.8 s | 17.3 s | 1 |
| ubuntu22 | 64.8 s | 22.9 s | 1 |
| ubuntu24 | 16.7 s | 6.1 s | 1 |
| ubuntu26 | 15.1 s | 5.5 s | 1 |
| **Mean** | **45.4 s** | **15.2 s** | 15 |

## Role variables

See [variables](/defaults/main.yml) for the full list with raw defaults.

### Install

| Variable | Default | Description |
|----------|---------|--------------|
| `grub_packages` | `[grub2]` / OS-specific package list | Packages providing `grub-mkconfig`/`update-grub` and the `grub.d` scripts. |
| `grub_default_path` | `/etc/default/grub` | Path to the main GRUB environment file managed via template. |

### Kernel command line

| Variable | Default | Description |
|----------|---------|--------------|
| `grub_default` | `0`, `saved` on the RedHat family | Index or title of the default menu entry (`GRUB_DEFAULT`). `saved`: the kernel chosen by the system or with `grubby --set-default`. |
| `grub_timeout` | `2` | Seconds the menu is displayed before booting the default entry (`GRUB_TIMEOUT`). |
| `grub_distributor` | `` `( . /etc/os-release; echo ${NAME:-Ubuntu} ) 2>/dev/null \|\| echo Ubuntu` `` | Shell expression evaluated by `grub-mkconfig` to build menu titles (`GRUB_DISTRIBUTOR`). |
| `grub_cmdline_linux_default` | `[]` | Parameters applied to normal boot entries only (`GRUB_CMDLINE_LINUX_DEFAULT`). They replace the existing ones. Empty: the existing ones are kept (`[""]` removes them). |
| `grub_cmdline_linux` | `[]` | Parameters applied to all entries including recovery mode (`GRUB_CMDLINE_LINUX`). They replace the existing ones. Empty: the existing ones are kept. Kept minimal on purpose so `fsck.mode=force`/`mce=0` don't interfere with manual recovery. |
| `grub_cmdline_remove` | `[]` | Names of the options not to keep, neither from the running kernel nor from the existing file (`crashkernel`, `ip`, ...). The options written in the two lists above are not concerned. |

### Boot loader password

| Variable | Default | Description |
|----------|---------|--------------|
| `grub_superuser_name` | undefined | Superuser account name required to edit menu entries or access the GRUB console. |
| `grub_superuser_password_hash` | undefined (must be set via Vault) | PBKDF2 hash generated with `grub-mkpasswd-pbkdf2`, injected into `/etc/grub.d/01_password`. Normal boot stays unrestricted; only editing/console access requires this password (ANSSI/CIS "Set Boot Loader Password"). |

### grub.d customization

| Variable | Default | Description |
|----------|---------|--------------|
| `grub_add_filed` | `[]` | List of `{file, value}` (block append/create, no `regex`) or `{file, regex, value}` (in-place replace, `regex` required and file must pre-exist) entries applied to `/etc/grub.d/*`. |

### Bootloader security

| Variable | Default | Description |
|----------|---------|--------------|
| `grub_sec_bootloader` | `false` | Restrict `grub.cfg` permissions to `0600` (root-only read). Applied before the pending `Update grub` handler runs, so a regeneration may reset it until the next run. |
| `grub_reboot` | `false` | Reboot the host after GRUB has been updated. |
| `grub_boot_mode` | auto-detected (`bios`/`uefi`) | Internal fact, not meant to be overridden — detected from `/boot/efi` + `grub-efi-*` package presence, with BIOS fallback if the expected `grub.cfg` is not found. |
| `grub_boot_path` | auto-detected (`/boot/grub/grub.cfg`, `/boot/grub2/grub.cfg`, or the target of `/etc/grub2-efi.cfg` on RedHat 8 in UEFI) | Internal fact, resolved from `_grub_cfg_path[grub_boot_mode][distribution]`. |

`_grub_validation`, `_grub_cfg_path` and `_grub_update_cmd` are internal, OS-specific lookup tables loaded from `vars/main.yml` (validation command for `grub.cfg`/`grub.d` scripts, `grub.cfg` path per boot mode and distribution, and the `update-grub`/`grub2-mkconfig` command to run) — they are not meant to be overridden directly. Note: `/etc/default/grub` itself is validated with `/bin/sh -n` (plain shell syntax), not `grub-script-check`, since it is sourced as a shell file, not written in GRUB's own scripting language.

### Notes

> The lines of `/etc/default/grub` which do not match a variable of the role (`GRUB_ENABLE_BLSCFG`, `GRUB_TERMINAL`, ...) are kept.
>
> Some options of the running kernel are always kept in `GRUB_CMDLINE_LINUX`, a host may not boot or lose its network without them: `net.ifnames=`, `biosdevname=`, `console=`, `ip=`, `ifname=`, `nameserver=`, `netroot=`, `rootflags=`, `boot=`, `fips=`, and on the RedHat family `rd.*`, `resume=`, `crashkernel=` (except `crashkernel=auto` from RedHat 9, no longer supported by the kernel). To change one of them (except `rd.*`), put it in `grub_cmdline_linux`; to remove one, put its name in `grub_cmdline_remove`. On the Debian family, only when one of the two lists is set.
>
> Debian family: the files of `/etc/default/grub.d` win over `/etc/default/grub`. When one of them sets a variable of the role (cloud images), the role writes `/etc/default/grub.d/99-ansible.cfg`.
>
> The files of `/etc/grub.d` are shell scripts and their output goes to `grub.cfg`: GRUB commands must be printed (`cat <<'EOF'`), otherwise `update-grub` fails.
>
> RedHat 9 and later: `grub2-mkconfig` runs with `--update-bls-cmdline`, so that the options also apply to the kernels already installed. Test on one host before a large deployment.
>
> `grub_cmdline_linux` is intentionally kept separate from `grub_cmdline_linux_default` so hardening parameters (`fsck.mode=force`, `mce=0`, ...) don't get applied to recovery mode, where they could trigger unwanted filesystem repairs or hide hardware diagnostics.
>
> `grub_superuser_password_hash` must always be stored via Ansible Vault, never committed in clear text.
>
> On fully virtualized estates (vSphere/Proxmox guests), `mce=0` is considered acceptable since real hardware error detection (ECC, bus, CPU) is handled at the hypervisor/host level, not inside the guest.
>
> Secure Boot with custom MOK keys can require re-signing after `/etc/grub.d/*` changes; this role only emits a warning (`grub_secure_boot_enabled` fact) and does not attempt to manage signing.
>

## Generated files layout

```text
/etc/default/grub
/etc/default/grub.d/99-ansible.cfg (Debian family, if another file of this folder sets the same variables)
/etc/grub.d/01_password        (if grub_add_filed defines it)
/etc/grub.d/<custom files>      (as defined in grub_add_filed)
/boot/grub/grub.cfg             (BIOS, Debian family) or /boot/grub2/grub.cfg (RedHat family)
/boot/efi/EFI/<distro>/grub.cfg (UEFI, RedHat 8 only)

```

## Tags

| Tag | Scope |
|-----|-------|
| `always` | Entire role (boot mode detection, package install, configuration, password, grub.d patches, permissions) — no granular tags exposed yet. |

## Handlers

| Handler | Description |
|---------|--------------|
| `Update grub` | Runs `update-grub` (Debian family) or `grub2-mkconfig -o <grub_boot_path>` (RedHat family) whenever `/etc/default/grub` or `/etc/grub.d/*` change. Skipped in containers. Notifies `Reboot`. |
| `Reboot` | Reboots the host after a GRUB update, only if `grub_reboot` is true. |

## Examples

Restricts menu editing, recovery mode and the GRUB console to authenticated users, without requiring a password for normal boot — satisfies the ANSSI/CIS "Set Boot Loader Password" recommendation. Generate the hash once, out of band, with `grub-mkpasswd-pbkdf2`.

```yaml
---
- hosts: system_grub
  become: true
  become_method: sudo
  gather_facts: true
  roles:
    - role: ansible-system_grub # or lotusnoir.base.system_grub
  vars:
    grub_superuser_name: root
    grub_superuser_password_hash: "{{ vault_grub_superuser_password_hash }}"
    grub_add_filed:
      - file: 01_password
        value: |
          cat <<'EOF'
          set superusers="{{ grub_superuser_name }}"
          password_pbkdf2 {{ grub_superuser_name }} {{ grub_superuser_password_hash }}
          EOF
      - file: 10_linux
        regex: '(CLASS="--class gnu-linux --class gnu --class os)(")'
        value: '\1 --unrestricted\2'
```

Default kernel command-line hardening, recovery mode left untouched.

```yaml
---
- hosts: system_grub
  become: true
  become_method: sudo
  gather_facts: true
  roles:
    - role: ansible-system_grub # or lotusnoir.base.system_grub
```

Add or override a single kernel parameter without redefining the whole list.

```yaml
---
- hosts: system_grub
  become: true
  become_method: sudo
  gather_facts: true
  roles:
    - role: ansible-system_grub # or lotusnoir.base.system_grub
  vars:
    grub_cmdline_linux_default:
      - "ipv6.disable=1"
      - "apparmor=1"
      - "security=apparmor"
      - "mds=full,nosmt"
```

## License

This project is licensed under Apache License. See [LICENSE](/LICENSE) for more details.

## Author Information

- [Philippe LEAL](https://github.com/lotusnoir)
